# Recipe — add daemon lifecycle to a CLI

The how-to companion to [PROTOCOL.md](PROTOCOL.md) (version 2.0). Four steps;
Go and machin reference snippets.

If your tool has **no embedded HTTP server**, read step 1's `SIGTERM` note, then
skip to [the no-HTTP variant](#no-http-variant).

---

## Step 1 — `serve --host --port`

The server must bind the host it was given and exit on `SIGTERM`. The default
`SIGTERM` action does the latter, except for PID 1 in a container.

**Go:**

```go
func cmdServe(host string, port int) error {
	addr := net.JoinHostPort(host, strconv.Itoa(port)) // host defaults to 127.0.0.1
	ln, err := net.Listen("tcp", addr)
	if err != nil {
		return err
	}
	fmt.Fprintf(os.Stderr, "[serve] listening on http://%s\n", addr) // stderr, not stdout
	mux := http.NewServeMux()
	mux.HandleFunc("/_health", handleHealth)
	// ... your routes. No /_shutdown.
	return http.Serve(ln, mux)
}
```

**machin:** use `listen_on(host, port)` (or `serve_on_quiet` from
`framework/machweb.src`). `listen(port)` and `serve(port, ...)` bind all
interfaces. These need a machin release that has `listen_on`.

```go
func cmd_serve(host, port) {
	write(2, "[serve] listening on http://" + host + ":" + str(port) + "\n")
	serve_on_quiet(host, port, func(req) { return handler(req) })
}
```

## Step 2 — `/_health`

**Go:**

```go
func handleHealth(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	fmt.Fprintf(w, `{"ok":true,"service":"myapp","pid":%d}`, os.Getpid())
}
```

**machin** (`getpid` is a libc function, declared in step 3):

```go
func handler(req) (res) {
	if req.path == "/_health" { return ok_json("{\"ok\":true,\"service\":\"myapp\",\"pid\":" + str(getpid()) + "}") }
	return response("404 Not Found", "application/json", "{\"ok\":false}")
}
```

An unhealthy `503` carries the same `service` and `pid`.

## Step 3 — `daemon start|stop|status`

These implement the HTTP shape without the optional strong check, so a hung
daemon yields exit `110` (PROTOCOL.md §4). Run them for a local `host` only
(map a wildcard to `127.0.0.1` before probing).

**Go** (Unix):

```go
func pidPath(port int) string {
	home, _ := os.UserHomeDir()
	return filepath.Join(home, ".myapp", fmt.Sprintf("myapp-%d.pid", port))
}

func readPid(path string) int {
	b, _ := os.ReadFile(path)
	n, _ := strconv.Atoi(strings.TrimSpace(string(b)))
	return n
}

func alive(pid int) bool { return pid > 1 && syscall.Kill(pid, 0) == nil }

func accepting(addr string) bool {
	c, err := net.DialTimeout("tcp", addr, 500*time.Millisecond)
	if err == nil {
		c.Close()
		return true
	}
	return !errors.Is(err, syscall.ECONNREFUSED) // unknown is not "nothing there"
}

// probe returns (status, pid) only for an answer from this service; else (0, 0).
func probe(addr string) (int, int) {
	client := &http.Client{Timeout: 500 * time.Millisecond}
	resp, err := client.Get("http://" + addr + "/_health")
	if err != nil {
		return 0, 0
	}
	defer resp.Body.Close()
	var h struct {
		Service string `json:"service"`
		Pid     int    `json:"pid"`
	}
	if json.NewDecoder(resp.Body).Decode(&h) != nil || h.Service != "myapp" {
		return 0, 0
	}
	if resp.StatusCode != 200 && resp.StatusCode != 503 {
		return 0, 0
	}
	return resp.StatusCode, h.Pid
}

func waitFor(cond func() bool) bool {
	for deadline := time.Now().Add(5 * time.Second); time.Now().Before(deadline); {
		if cond() {
			return true
		}
		time.Sleep(100 * time.Millisecond)
	}
	return false
}

func daemonStart(host string, port int) {
	addr := net.JoinHostPort(host, strconv.Itoa(port))
	if st, _ := probe(addr); st != 0 {
		ok(`{"ok":true,"daemon":"already_running"}`)
		return
	}
	if accepting(addr) {
		fail(100, "port is in use and does not answer as myapp")
		return
	}
	path := pidPath(port)
	if err := os.MkdirAll(filepath.Dir(path), 0o700); err != nil {
		fail(100, err.Error())
		return
	}
	logPath := strings.TrimSuffix(path, ".pid") + ".log"
	logf, err := os.OpenFile(logPath, os.O_CREATE|os.O_APPEND|os.O_WRONLY, 0o600)
	if err != nil {
		fail(100, err.Error())
		return
	}
	exe, _ := os.Executable()
	cmd := exec.Command(exe, "serve", "--host", host, "--port", strconv.Itoa(port))
	cmd.Stdout, cmd.Stderr = logf, logf
	cmd.SysProcAttr = &syscall.SysProcAttr{Setsid: true}
	if err := cmd.Start(); err != nil {
		fail(100, err.Error())
		return
	}
	child := cmd.Process.Pid
	if waitFor(func() bool { st, pid := probe(addr); return st == 200 && pid == child }) {
		// record only a confirmed child
		if err := os.WriteFile(path, []byte(strconv.Itoa(child)), 0o600); err == nil {
			ok(`{"ok":true,"daemon":"started","log":` + strconv.Quote(logPath) + `}`)
			return
		}
	}
	cmd.Process.Signal(syscall.SIGTERM) // our own unreaped child: identity is certain
	fail(100, "daemon did not start, see "+logPath)
}

func daemonStop(host string, port int) {
	addr := net.JoinHostPort(host, strconv.Itoa(port))
	path := pidPath(port)
	rec := readPid(path)
	st, pid := probe(addr)
	if st == 0 {
		if !accepting(addr) && !alive(rec) {
			os.Remove(path)
			ok(`{"ok":true,"daemon":"already_stopped"}`)
			return
		}
		fail(110, fmt.Sprintf("cannot verify the process (recorded pid %d, %s); nothing signalled", rec, path))
		return
	}
	if rec <= 1 || pid != rec {
		fail(110, "server was not started by `myapp daemon start` for this user; stop it with whatever started it")
		return
	}
	if err := syscall.Kill(rec, syscall.SIGTERM); err != nil {
		fail(110, err.Error())
		return
	}
	if waitFor(func() bool { return !alive(rec) }) {
		os.Remove(path)
		ok(`{"ok":true,"daemon":"stopped"}`)
		return
	}
	fail(110, "daemon did not exit within 5s")
}

func daemonStatus(host string, port int) {
	if st, _ := probe(net.JoinHostPort(host, strconv.Itoa(port))); st == 200 {
		ok(`{"ok":true,"daemon":"running"}`)
		return
	}
	ok(`{"ok":true,"daemon":"stopped"}`)
	os.Exit(3)
}
```

`ok` prints one JSON line to stdout. `fail(code, msg)` prints your
cli-output-spec typed error and exits with `code`. `alive` also reports an
unreaped zombie as alive, so under a PID 1 that never reaps, `stop` times out.

**machin.** MFL declares libc functions with `extern`. The probe uses its own
socket: some builds ignore `MFL_HTTP_TIMEOUT_MS`, so `http_request` can hang.

```go
extern "unistd" {
	header "unistd.h"
	fn fork() i32
	fn setsid() i32
	fn getpid() i32
	fn unlink(string) i32
	fn dup2(i32, i32) i32
}
extern "fcntl" {
	header "fcntl.h"
	fn open(string, i32, i32) i32
}
extern "signal" {
	header "signal.h"
	fn kill(i32, i32) i32
}

func pid_path(port) (p) { p = env("HOME") + "/.myapp/myapp-" + str(port) + ".pid" }

func alive(pid) (yes) {
	yes = false
	if pid > 1 { yes = kill(pid, 0) == 0 }
}

// dial cannot say why it failed; for a local address, failure means nothing is accepting.
func accepting(host, port) (yes) {
	fd := dial(host, port)
	yes = fd >= 0
	if yes { close(fd) }
}

// probe returns (status, pid) only for an answer from this service; else (0, 0).
func probe(host, port) (status, pid) {
	status = 0
	pid = 0
	fd := dial(host, port)
	if fd < 0 { return }
	socket_timeout(fd, 500)
	write(fd, "GET /_health HTTP/1.0\r\nHost: " + host + "\r\nConnection: close\r\n\r\n")
	raw := ""
	n := 0
	for n < 16 { // bounded: a health answer is tiny
		chunk := read(fd)
		if chunk == "" { n = 16 } else { raw = raw + chunk  n = n + 1 }
		if len(raw) > 8192 { n = 16 }
	}
	close(fd)
	head := index(raw, "\r\n\r\n")
	sp := index(raw, " ")
	if head < 0 || sp < 0 { return }
	st := parse_int(substr(raw, sp + 1, sp + 4))
	if st != 200 && st != 503 { return }
	body := substr(raw, head + 4, len(raw))
	service, e1 := json_get(body, ".service")
	if e1 != "" || service != "\"myapp\"" { return }
	found, e2 := json_get(body, ".pid")
	if e2 != "" { return }
	status = st
	pid = parse_int(found)
}

func cmd_daemon_start(host, port) {
	st, _ := probe(host, port)
	if st != 0 { println("{\"ok\":true,\"daemon\":\"already_running\"}")  return }
	if accepting(host, port) { fail(100, "port is in use and does not answer as myapp") }
	system("mkdir -p \"$HOME/.myapp\" && chmod 700 \"$HOME/.myapp\"")
	log_path := env("HOME") + "/.myapp/myapp-" + str(port) + ".log"
	flush()
	child := fork()
	if child < 0 { fail(100, "fork failed") }
	if child == 0 {
		setsid()
		lf := open(log_path, 1089, 384) // Linux: O_WRONLY|O_CREAT|O_APPEND, 0600
		if lf >= 0 { dup2(lf, 1)  dup2(lf, 2)  if lf > 2 { close(lf) } }
		devnull := open("/dev/null", 0, 0)
		if devnull >= 0 { dup2(devnull, 0)  if devnull > 2 { close(devnull) } }
		cmd_serve(host, port)
		exit(1)
	}
	i := 0
	for i < 50 {
		now, pid := probe(host, port)
		if now == 200 && pid == child {
			if write_file(pid_path(port), str(child)) >= 0 {
				println("{\"ok\":true,\"daemon\":\"started\",\"log\":" + json(log_path) + "}")
				return
			}
			i = 50
		}
		sleep(100)
		i = i + 1
	}
	kill(child, 15) // our own child
	fail(100, "daemon did not start, see " + log_path)
}

func cmd_daemon_stop(host, port) {
	path := pid_path(port)
	rec := parse_int(trim(read_file(path)))
	st, pid := probe(host, port)
	if st == 0 {
		if accepting(host, port) == false && alive(rec) == false {
			unlink(path)
			println("{\"ok\":true,\"daemon\":\"already_stopped\"}")
			return
		}
		fail(110, "cannot verify the process (recorded pid " + str(rec) + ", " + path + "); nothing signalled")
	}
	if rec <= 1 || pid != rec { fail(110, "server was not started by `myapp daemon start` for this user; stop it with whatever started it") }
	if kill(rec, 15) != 0 { fail(110, "could not signal the daemon") }
	i := 0
	for i < 50 {
		if alive(rec) == false {
			unlink(path)
			println("{\"ok\":true,\"daemon\":\"stopped\"}")
			return
		}
		sleep(100)
		i = i + 1
	}
	fail(110, "daemon did not exit within 5s")
}

func cmd_daemon_status(host, port) {
	st, _ := probe(host, port)
	if st == 200 { println("{\"ok\":true,\"daemon\":\"running\"}")  return }
	println("{\"ok\":true,\"daemon\":\"stopped\"}")
	exit(3)
}
```

`fail(code, msg)` is your typed error helper.

## Step 4 — remote servers

No code. Run the command on the server, as the user who started the daemon, or
use the supervisor:

```sh
ssh deploy@host 'myapp daemon stop --port 8080'
ssh deploy@host 'systemctl --user restart myapp'   # if systemd runs it
```

---

## No-HTTP variant

With no health endpoint, `kill(pid, 0)` cannot show that a PID is yours, so a
strong check is required (PROTOCOL.md §5.5). Here the worker holds an `flock` on
its PID file for as long as it lives. Held lock: the daemon is running and the
file names it. Free lock: it is not running, whatever the file says.

**Go** (Unix):

```go
// lockHolder returns (held, pid, err). The file is never deleted: unlinking a
// lock file lets two processes lock two different files at the same path.
func lockHolder(path string) (bool, int, error) {
	f, err := os.Open(path)
	if errors.Is(err, os.ErrNotExist) {
		return false, 0, nil
	}
	if err != nil {
		return false, 0, err // cannot determine -> exit 110
	}
	defer f.Close()
	err = syscall.Flock(int(f.Fd()), syscall.LOCK_SH|syscall.LOCK_NB)
	if err == nil {
		return false, 0, nil // closing releases our probe lock
	}
	if !errors.Is(err, syscall.EWOULDBLOCK) {
		return false, 0, err
	}
	return true, readPid(path), nil
}

// The worker calls this first and keeps the file open until it exits.
// Go opens files close-on-exec, so commands it runs do not inherit the lock.
func lockPidFile(path string) (*os.File, error) {
	f, err := os.OpenFile(path, os.O_CREATE|os.O_RDWR, 0o600)
	if err != nil {
		return nil, err
	}
	if err := syscall.Flock(int(f.Fd()), syscall.LOCK_EX|syscall.LOCK_NB); err != nil {
		f.Close()
		return nil, err // another worker holds it
	}
	if err := f.Truncate(0); err == nil {
		_, err = f.WriteString(strconv.Itoa(os.Getpid()))
	}
	if err != nil {
		f.Close()
		return nil, err
	}
	return f, nil
}
```

- `start`: held → `already_running`. Otherwise spawn the worker as in
  `daemonStart`, poll until `lockHolder` reports held with the child's PID, then
  report `started`; else terminate the child and exit `100`.
- `stop`: error → `110`. Not held → `already_stopped`. Held with `pid > 1` →
  `SIGTERM`, poll until the lock is free, `stopped`; else `110`.
- `status`: held → exit `0`; free → exit `3`; error → `110`.

There is a very short interval between a new worker taking the lock and replacing
the old file content. `start` must not report success until the content matches.

---

## Verify

Use a spare port.

```sh
myapp daemon start --port 8080     # started
myapp daemon start --port 8080     # already_running, exit 0
myapp daemon status --port 8080    # running, exit 0
curl -s localhost:8080/_health     # {"ok":true,"service":"myapp","pid":...}
curl -s -o /dev/null -w '%{http_code}\n' -XPOST localhost:8080/_shutdown  # not 2xx
myapp daemon stop --port 8080      # stopped, exit 0
myapp daemon stop --port 8080      # already_stopped, exit 0
myapp daemon status --port 8080    # stopped, exit 3

# a server that `daemon start` did not launch is refused and left running
myapp serve --port 8080 & FG=$!; sleep 0.5
sleep 30 & BYSTANDER=$!
echo $BYSTANDER > ~/.myapp/myapp-8080.pid     # plant a stale record
myapp daemon stop --port 8080      # exit 110
kill -0 $FG && kill -0 $BYSTANDER  # both still alive
kill $FG $BYSTANDER; sleep 0.5; rm ~/.myapp/myapp-8080.pid

# a hung daemon is never reported as stopped
myapp daemon start --port 8080
P=$(cat ~/.myapp/myapp-8080.pid)
kill -STOP $P
myapp daemon stop --port 8080      # exit 110, PID file kept
kill -CONT $P
myapp daemon stop --port 8080      # stopped, exit 0
```

(The `sleep` calls here only pace a manual test.)
## If you still ship `/_shutdown` (deprecated)

Don't add it to a new tool. If you can't remove it yet, it needs the token on
every bind and must reject everything when there is no token (PROTOCOL.md §3).

```go
// token is generated at serve start and stored 0600. If that fails, leave it "".
func handleShutdown(token string, stop func()) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		want := "Bearer " + token
		got := r.Header.Get("Authorization")
		// token == "" must reject: fail closed
		if token == "" || r.Method != http.MethodPost ||
			subtle.ConstantTimeCompare([]byte(got), []byte(want)) != 1 {
			w.WriteHeader(http.StatusForbidden)
			return
		}
		io.WriteString(w, `{"ok":true,"stopping":true}`)
		if f, isFlusher := w.(http.Flusher); isFlusher {
			f.Flush()
		}
		go stop() // graceful: http.Server.Shutdown, then exit
	}
}
```

There is no loopback exemption and no "empty token means open" branch.

## Gotchas

- **A PID file is a hint, not an identity.** Verify before signalling.
- **A health timeout is not "stopped".** Check whether connections are refused
  and whether the recorded process is gone.
- **Write the PID file from the parent, after health confirms the child.** A child
  that writes it before binding can erase the record of the daemon that actually
  holds the port.
- **Redirect the daemon's output** to a log file, or a crash is silent.
- **A fixed sleep before checking health is flaky or slow.** Poll with a bound.
- **Check your HTTP client's default timeout**, or a hung daemon hangs the CLI.
- **Loopback is not private behind a reverse proxy.**
