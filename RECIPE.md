# Recipe — add daemon lifecycle to a CLI

The how-to companion to [PROTOCOL.md](PROTOCOL.md). Four pieces; ~30-45 minutes;
language-neutral except for one honest caveat below if you're building in machin.

If your tool has **no embedded HTTP server**, skip straight to
[the PID-file variant](#pid-file-variant-no-http-server) — it's a smaller
surface than §1-§4.

---

## Step 1 — `serve --host --port`

**Go** (trivial — `net.Listen` already takes an address):

```go
func cmdServe(host string, port int) error {
	if host == "" { host = "127.0.0.1" } // §1: loopback default, never 0.0.0.0
	addr := fmt.Sprintf("%s:%d", host, port)
	ln, err := net.Listen("tcp", addr)
	if err != nil { return err }
	fmt.Fprintf(os.Stderr, "[serve] listening on http://%s\n", addr) // stderr, not stdout
	os.Stderr.Sync()
	mux := http.NewServeMux()
	mux.HandleFunc("/_health", handleHealth)
	mux.HandleFunc("/_shutdown", handleShutdown)
	// ... your routes ...
	return http.Serve(ln, mux)
}
```

**machin — the honest gap.** `listen(port)` (machweb's `serve(port, handler)` is
built on it) has **no host parameter**: it always binds `INADDR_ANY` (`0.0.0.0`),
with no way to restrict it today. This means a machin tool cannot yet satisfy §1's
"loopback by default" MUST at the `serve`/`listen` layer itself. Two honest paths:

1. **Document the gap and mitigate at the process level** — accept `--host`/`--port`
   flags for interface parity with the CLI contract, but note in `guide`/`--help`
   that `--host` currently has no effect (machin always binds all interfaces), and
   tell operators to bind loopback via a firewall rule or a reverse proxy in front
   if they need it restricted. This is honest-but-incomplete conformance — say so.
2. **Upstream the fix** — add a `listen_on(host, port)` builtin (or overload
   `listen(port, host)`) to machin itself, following the same "a real app drove a
   real builtin" pattern documented in machin's own `AGENTS.md` (the healthcheck
   tool drove `dial`; the SSG drove file I/O). This is the correct long-term fix;
   until it lands, path 1 is what a conforming tool does.

```go
func cmd_serve(a) {
	host := "127.0.0.1"  // the intent, even though listen() can't honor it yet
	port := 8080
	i := 2
	for i < len(a) { if a[i] == "--host" { i = i + 1 ; if i < len(a) { host = a[i] } } ; if a[i] == "--port" { i = i + 1 ; if i < len(a) { port = parse_int(a[i]) } } ; i = i + 1 }
	if host != "127.0.0.1" && host != "localhost" {
		write(2, "[serve] warning: --host is not yet enforced by machin's listen() -- binding all interfaces regardless\n")
	}
	write(2, "[serve] listening on http://" + host + ":" + str(port) + "\n")
	flush()
	serve(port, func(req) { return handler(req) })
}
```

## Step 2 — `/_health` and `/_shutdown`

```go
func handler(req) (res) {
	if req.path == "/_health" { res = ok_json("{\"ok\":true,\"service\":\"myapp\",\"pid\":" + str(getpid()) + "}")  return }
	if req.path == "/_shutdown" {
		if shutdown_token != "" {
			auth := header(req, "Authorization")
			if auth != "Bearer " + shutdown_token { res = response("403 Forbidden", "application/json", "{\"ok\":false,\"error\":\"forbidden\"}")  return }
		}
		res = ok_json("{\"ok\":true,\"stopping\":true}")
		go func() { sleep(50)  exit(0) }() // respond first, exit after the write flushes
		return
	}
	// ... your routes ...
}
```

`shutdown_token` (§3): generate once per `serve` start when `host` isn't
loopback, write it `0600` next to your other local state, empty string (no
gating) when loopback:

```go
func maybe_write_shutdown_token(host) (token) {
	token = ""
	if host != "127.0.0.1" && host != "localhost" {
		token = to_hex(rand_bytes(16))
		mkdir(env("HOME") + "/.myapp")
		write_file(env("HOME") + "/.myapp/shutdown.token", token)
		system("chmod 600 " + env("HOME") + "/.myapp/shutdown.token")
	}
}
```

## Step 3 — `daemon start|stop|status`

```go
func daemon_base(host, port) (b) { b = "http://" + host + ":" + str(port) }

func wait_for(url, want_up, timeout_ms) (ok) {
	ok = 0
	elapsed := 0
	for elapsed < timeout_ms {
		st, _, err := http_get(url)
		up := (err == "" && st == 200)
		if up == want_up { ok = 1 ; return }
		sleep(100)
		elapsed = elapsed + 100
	}
}

func cmd_daemon_start(host, port) {
	base := daemon_base(host, port)
	if wait_for(base + "/_health", true, 200) == 1 {
		out_ok("{\"daemon\":\"already_running\",\"host\":" + json(host) + ",\"port\":" + str(port) + "}")
		return
	}
	log_path := env("HOME") + "/.myapp/serve-" + str(port) + ".log"
	system(args()[0] + " serve --host " + host + " --port " + str(port) + " >" + log_path + " 2>&1 &")
	if wait_for(base + "/_health", true, 5000) == 1 {
		out_ok("{\"daemon\":\"started\",\"host\":" + json(host) + ",\"port\":" + str(port) + ",\"log\":" + json(log_path) + "}")
		return
	}
	fail(100, "daemon_start_failed", "daemon did not become healthy within 5s (see " + log_path + ")", "cat " + log_path)
}

func cmd_daemon_stop(host, port) {
	base := daemon_base(host, port)
	if wait_for(base + "/_health", true, 200) == 0 {
		out_ok("{\"daemon\":\"already_stopped\"}")
		return
	}
	hdrs := []string{}
	token := read_file(env("HOME") + "/.myapp/shutdown.token")
	if token != "" { hdrs = []string{"Authorization: Bearer " + trim(token)} }
	http_request("POST", base + "/_shutdown", hdrs, "")
	if wait_for(base + "/_health", false, 5000) == 1 {
		out_ok("{\"daemon\":\"stopped\"}")
		return
	}
	fail(110, "daemon_stop_failed", "daemon still responding after shutdown grace period", "")
}

func cmd_daemon_status(host, port) {
	base := daemon_base(host, port)
	if wait_for(base + "/_health", true, 200) == 1 {
		out_ok("{\"daemon\":\"running\",\"host\":" + json(host) + ",\"port\":" + str(port) + "}")
		exit(0)
	}
	out_ok("{\"daemon\":\"stopped\"}")
	exit(3)
}
```

**Go** — the same three functions, `net/http` client instead of `http_get`:

```go
func waitFor(url string, wantUp bool, timeout time.Duration) bool {
	deadline := time.Now().Add(timeout)
	client := &http.Client{Timeout: 300 * time.Millisecond}
	for time.Now().Before(deadline) {
		resp, err := client.Get(url)
		up := err == nil && resp.StatusCode == 200
		if resp != nil { resp.Body.Close() }
		if up == wantUp { return true }
		time.Sleep(100 * time.Millisecond)
	}
	return false
}
```

## Step 4 — PID-file variant (no HTTP server)

```go
func pid_path() (p) { p = "/tmp/myapp.pid" }

func cmd_daemon_start_pidfile() {
	existing := parse_int(read_file(pid_path()))
	if existing > 0 && kill(existing, 0) == 0 {
		out_ok("{\"daemon\":\"already_running\",\"pid\":" + str(existing) + "}")
		return
	}
	pid := fork()
	if pid > 0 { write_file(pid_path(), str(pid)) ; out_ok("{\"daemon\":\"started\",\"pid\":" + str(pid) + "}") ; return }
	setsid()
	run_worker() // never returns
}

func cmd_daemon_stop_pidfile() {
	pid := parse_int(read_file(pid_path()))
	if pid <= 0 || kill(pid, 0) != 0 { out_ok("{\"daemon\":\"already_stopped\"}") ; remove(pid_path()) ; return }
	kill(pid, 15)
	remove(pid_path())
	out_ok("{\"daemon\":\"stopped\"}")
}
```

---

## Verify

```sh
myapp serve --port 8080 &          # foreground process, backgrounded by the shell for this test
sleep 0.2
curl -s localhost:8080/_health     # {"ok":true,"service":"myapp","pid":...}
curl -s -XPOST localhost:8080/_shutdown   # {"ok":true,"stopping":true}
curl -s localhost:8080/_health     # connection refused

myapp daemon start --port 8080     # {"ok":true,"daemon":"started",...}
myapp daemon start --port 8080     # idempotent -> {"ok":true,"daemon":"already_running",...}
myapp daemon status --port 8080    # {"ok":true,"daemon":"running",...} exit 0
myapp daemon stop --port 8080      # {"ok":true,"daemon":"stopped"} exit 0
myapp daemon stop --port 8080      # idempotent -> {"ok":true,"daemon":"already_stopped"} exit 0
myapp daemon status --port 8080    # {"ok":true,"daemon":"stopped"} exit 3

# non-loopback bind requires the token
myapp daemon start --host 0.0.0.0 --port 8080
curl -s -XPOST http://<lan-ip>:8080/_shutdown            # 403 forbidden, no token
curl -s -XPOST http://<lan-ip>:8080/_shutdown \
  -H "Authorization: Bearer $(cat ~/.myapp/shutdown.token)"  # 200, shuts down
```

## Gotchas seen in the field

- **`system(cmd + " &")` output survives the parent's exit, but its stdout/stderr
  don't go anywhere useful unless you redirect them explicitly** (`>log 2>&1`).
  Without redirection, a background process's crash is silent and `daemon start`'s
  own timeout error has nothing useful to show.
- **A fixed `sleep(500)` before checking health is the #1 flaky pattern.** It's
  either too short (a loaded box, a slow migration on first boot) or wastes time
  on every normal start. Poll with a short interval and an overall timeout instead
  — see `wait_for`/`waitFor` above.
- **PID files go stale across a reboot or PID reuse.** `kill(pid, 0)` only tells
  you *some* process has that PID, not that it's *your* daemon — a health check
  that asks the process to identify itself (`service` in `/_health`'s body) is
  strictly stronger. Prefer HTTP when you have it.
- **`/_shutdown` with no token on a `0.0.0.0` bind is a denial-of-service button**,
  not a hypothetical: any client that can reach the port can kill the process.
  This is the one rule in this spec that isn't just about developer convenience.
- **Machin's `listen()` binds `0.0.0.0` unconditionally today** — see Step 1.
  Don't claim `--host 127.0.0.1` restricts anything in a machin tool until
  `listen_on`/`listen(port, host)` exists upstream; say so in `--help`/`guide`
  instead of silently shipping a flag that does nothing.
- **Respond before you exit.** `exit(0)` synchronously in the `/_shutdown` handler
  (before the response is flushed to the socket) races the write — the caller may
  see a connection reset instead of `200`. Delay the exit slightly (a short sleep
  in a goroutine, or your framework's post-response hook) so the response lands
  first.
