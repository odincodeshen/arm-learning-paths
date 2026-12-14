---
title: Optional exercise - visualize guest reboot recovery
weight: 6
layout: learningpathall
draft: true
hide_from_navpane: true
---

## Run the dashboard on the build host

After the [manual guest recovery exercise](4_verify_speed_exchange.md#verify-a-guest-reboot-manually), reuse the private FVP before cleanup. The Web dashboard reads terminal output on DGX. It uses the existing `speed-ack` executable, heartbeat loop, and Xen commands.

### Save the dashboard source files

On DGX, open a Bash shell as **terminal D**. Create a fresh directory for the two source files.

```sh
dashboard_dir=$(mktemp -d /tmp/zena_dashboard.XXXXXX) && cd "$dashboard_dir"
printf 'Dashboard source directory: %s\n' "$PWD"
```

Copy the contents of each code block into a plain text file with the indicated name. Save both files in the directory printed above. The Python server reads `dashboard.html` from the same directory as `dashboard.py`.

**VERFITY — setup from this page on DGX.** The DGX walkthrough verified the running dashboard and the recovery exchange. Copying and saving both files directly from this page still needs a DGX walkthrough.
<!-- VERIFY: Save both inline source files on DGX and confirm the dashboard starts. -->

#### `dashboard.py`

Save this file as `dashboard.py`. It serves the page and parses the heartbeat, speed, ACK, and reboot events in the log.

```python
#!/usr/bin/env python3
"""Serve a read-only view of the Zena FVP demo's terminal output."""

import argparse
import json
import re
import shlex
import tempfile
import time
from collections import deque
from datetime import datetime, timezone
from http.server import BaseHTTPRequestHandler, HTTPServer
from pathlib import Path


SPEED = re.compile(r"Dashboard: speed = (\d{1,4}) km/h")
ACK = re.compile(r"ACK samples=(\d{1,4})")
HEARTBEAT = re.compile(
    r"HEARTBEAT seq=(\d+) guest=domu1 pid=(\d+) boot_id=([\da-f-]{36}) utc=\S+"
)
EXPECTED_SAMPLES = 3


def utc_now():
    return datetime.now(timezone.utc).strftime("%H:%M:%S")


class Dashboard:
    def __init__(self):
        self.phase = "waiting"
        self.speed = None
        self.speed_at = None
        self.readings = deque(maxlen=EXPECTED_SAMPLES)
        self.ack_samples = None
        self.heartbeat = None
        self.heartbeat_at = None
        self.pre_reboot_heartbeat = None
        self.timeline = deque(maxlen=8)

    def mark(self, label):
        self.timeline.append({"at": utc_now(), "label": label})

    def observe(self, line):
        line = line.strip()
        if match := HEARTBEAT.fullmatch(line):
            seq, pid, boot_id = match.groups()
            self.heartbeat = {"seq": int(seq), "pid": int(pid), "boot_id": boot_id}
            self.heartbeat_at = time.monotonic()
            return
        if line == "DOMU2_REBOOT_REQUESTED":
            self.phase = "rebooting"
            self.readings.clear()
            self.ack_samples = None
            self.pre_reboot_heartbeat = self.heartbeat
            self.mark("domu2 reboot requested")
            return
        if line == "DOMU2_REBOOT_FAILED" and self.phase == "rebooting":
            self.phase = "failed"
            self.mark("domu2 reboot command failed")
            return
        if match := SPEED.fullmatch(line):
            self.speed = int(match[1])
            self.speed_at = utc_now()
            self.readings.append(self.speed)
        elif match := ACK.fullmatch(line):
            self.ack_samples = int(match[1])
        else:
            return
        if len(self.readings) == self.ack_samples == EXPECTED_SAMPLES:
            if self.phase == "rebooting":
                self.phase = "recovered"
                self.mark("Recovered speed samples and ACK")
            elif self.phase == "waiting":
                self.phase = "baseline"
                self.mark("Baseline speed samples and ACK")

    def snapshot(self):
        heartbeat = None
        if self.heartbeat:
            heartbeat = {**self.heartbeat, "age": int(time.monotonic() - self.heartbeat_at)}
            before = self.pre_reboot_heartbeat
            if before:
                same_identity = all(heartbeat[key] == before[key] for key in ("pid", "boot_id"))
                heartbeat["continued"] = same_identity and heartbeat["seq"] > before["seq"]
        return {
            "phase": self.phase,
            "speed": self.speed,
            "speed_at": self.speed_at,
            "readings": list(self.readings),
            "ack_samples": self.ack_samples,
            "heartbeat": heartbeat,
            "timeline": list(self.timeline),
        }


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--port", type=int, default=8765, help="DGX loopback port (default: 8765)")
    args = parser.parse_args()
    if not 1 <= args.port <= 65535:
        parser.error("--port must be between 1 and 65535")

    dashboard = Dashboard()
    page = Path(__file__).with_name("dashboard.html").read_bytes()

    class Handler(BaseHTTPRequestHandler):
        timeout = 2

        def do_GET(self):
            if self.path == "/":
                body, content_type = page, "text/html; charset=utf-8"
            elif self.path == "/api/status":
                body = json.dumps(dashboard.snapshot()).encode()
                content_type = "application/json"
            else:
                self.send_error(404)
                return
            self.send_response(200)
            self.send_header("Content-Type", content_type)
            self.send_header("Content-Length", str(len(body)))
            self.send_header("Cache-Control", "no-store")
            self.end_headers()
            self.wfile.write(body)

        def log_message(self, format, *args):
            pass

    with HTTPServer(("127.0.0.1", args.port), Handler) as server:
        server.timeout = 0.25
        event_log = Path(tempfile.mkdtemp(prefix="zena-dashboard-")) / "events.log"
        event_log.touch()
        print(f"Dashboard: http://127.0.0.1:{args.port}/", flush=True)
        print(f"dashboard_log={shlex.quote(str(event_log))}", flush=True)
        with event_log.open(encoding="utf-8", errors="replace") as stream:
            partial = ""
            try:
                while True:
                    lines = (partial + stream.read()).split("\n")
                    partial = lines.pop()
                    for line in lines:
                        dashboard.observe(line)
                    server.handle_request()
            except KeyboardInterrupt:
                print(f"\nEvent log saved at {event_log}")


if __name__ == "__main__":
    main()
```

#### `dashboard.html`

Save this file as `dashboard.html`. It contains the layout, styles, and JavaScript that reads and displays the latest state.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Zena FVP | Cockpit dashboard</title>
  <style>
    :root {
      color-scheme: dark;
      font: 16px/1.5 system-ui, sans-serif;
      color: #edf3ff;
      background: #10151e;
      --muted: #aebbd1;
      --border: #354156;
      --green: #89e2bf;
      --amber: #ffd18c;
    }
    * { box-sizing: border-box; }
    body { margin: 0; }
    main { max-width: 58rem; margin: auto; padding: clamp(1rem, 4vw, 3rem); }
    h1, h2, p { margin: 0; }
    h1 { font-size: clamp(1.65rem, 5vw, 2.5rem); }
    h2 { font-size: 1rem; font-weight: 600; }
    small, .muted { color: var(--muted); }
    header { margin-bottom: 1.5rem; }
    .status {
      background: #202a3a;
      border-left: 4px solid #98b9ff;
      padding: .85rem 1rem;
      margin-bottom: 1rem;
    }
    .status[data-phase="rebooting"], .status[data-phase="failed"] { border-color: var(--amber); }
    .status[data-phase="recovered"], .status[data-phase="baseline"] { border-color: var(--green); }
    .grid { display: grid; grid-template-columns: 3fr 2fr; gap: 1rem; }
    section { background: #18202d; border: 1px solid var(--border); border-radius: 12px; padding: 1.25rem; min-width: 0; }
    .speed { font-size: clamp(4rem, 11vw, 6.5rem); line-height: 1.1; font-variant-numeric: tabular-nums; }
    .speed-line { display: flex; align-items: baseline; gap: .65rem; margin: .4rem 0 .2rem; }
    #reading-label { color: var(--amber); }
    dl { margin: .85rem 0 0; display: grid; grid-template-columns: auto minmax(0, 1fr); gap: .35rem .8rem; }
    dt { color: var(--muted); }
    dd { margin: 0; overflow-wrap: anywhere; font-variant-numeric: tabular-nums; }
    #continuity { color: var(--green); margin-top: .75rem; }
    .events { margin-top: 1rem; }
    ol { list-style: none; padding: 0; margin: .65rem 0 0; }
    li { padding: .5rem 0; border-bottom: 1px solid var(--border); }
    li:last-child { border-bottom: 0; }
    li time { color: var(--muted); display: inline-block; margin-right: .75rem; }
    @media (max-width: 36rem) {
      .grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <main>
    <header>
      <small>Arm Zena CSS FVP</small>
      <h1>Cockpit dashboard</h1>
    </header>
    <p id="status" class="status" role="status">Connecting to the DGX event feed</p>
    <div class="grid">
      <section aria-labelledby="speed-heading">
        <h2 id="speed-heading">Vehicle speed</h2>
        <div class="speed-line"><span class="speed" id="speed">—</span><span class="muted">km/h</span></div>
        <p id="reading-label" hidden>Last known reading</p>
        <dl>
          <dt>Last update</dt><dd id="speed-at">—</dd>
          <dt>Current batch</dt><dd id="batch">—</dd>
          <dt>ACK samples</dt><dd id="ack">—</dd>
        </dl>
      </section>
      <section aria-labelledby="heartbeat-heading">
        <h2 id="heartbeat-heading">domu1 heartbeat</h2>
        <dl>
          <dt>Sequence</dt><dd id="seq">—</dd>
          <dt>Last seen</dt><dd id="age">—</dd>
          <dt>PID</dt><dd id="pid">—</dd>
          <dt>Boot ID</dt><dd id="boot-id">—</dd>
        </dl>
        <p id="continuity" hidden>Heartbeat continued with the same PID and boot ID.</p>
      </section>
    </div>
    <section class="events" aria-labelledby="events-heading">
      <h2 id="events-heading">domu2 recovery timeline</h2>
      <p id="empty-events" class="muted">Waiting for events</p>
      <ol id="events"></ol>
    </section>
  </main>
  <script>
    const phases = {
      waiting: "Waiting for the baseline exchange",
      baseline: "Baseline exchange verified",
      rebooting: "domu2 reboot requested · waiting for fresh speed samples and ACK",
      recovered: "domu2 recovered · speed samples and ACK received",
      failed: "domu2 reboot command failed"
    };
    const get = (id) => document.getElementById(id);
    function show(id, value) {
      const node = get(id);
      const text = String(value ?? "—");
      if (node.textContent !== text) node.textContent = text;
    }
    async function refresh() {
      try {
        const reply = await fetch("/api/status", { cache: "no-store" });
        if (!reply.ok) throw new Error();
        const data = await reply.json();
        get("status").dataset.phase = data.phase;
        show("status", phases[data.phase]);
        show("speed", data.speed);
        get("reading-label").hidden = !(data.phase === "rebooting" && data.speed !== null && !data.readings.length);
        show("speed-at", data.speed_at ? data.speed_at + " UTC (DGX)" : null);
        show("batch", data.readings.length ? data.readings.join(" → ") + " km/h" : null);
        show("ack", data.ack_samples);
        show("seq", data.heartbeat?.seq);
        show("age", data.heartbeat ? data.heartbeat.age + " s ago" : null);
        show("pid", data.heartbeat?.pid);
        show("boot-id", data.heartbeat?.boot_id);
        get("continuity").hidden = !data.heartbeat?.continued;
        get("empty-events").hidden = data.timeline.length > 0;
        get("events").replaceChildren(...data.timeline.map(({at, label}) => {
          const row = document.createElement("li");
          const time = document.createElement("time");
          time.textContent = at + " UTC";
          row.append(time, label);
          return row;
        }));
      } catch {
        show("status", "DGX event feed unavailable");
      } finally {
        window.setTimeout(refresh, 1000);
      }
    }
    refresh();
  </script>
</body>
</html>
```

### Start the dashboard

In terminal D, stay in the directory containing both files and run this command with Python 3.8 or later. The server uses the Python standard library.

```sh
python3 dashboard.py
```

Keep terminal D running. The server listens on `127.0.0.1:8765` and prints a `dashboard_log=…` assignment for a freshly created event log. Use the assignment from your run. In the DGX walkthrough the dashboard displayed `Waiting for the baseline exchange` when it opened.

![DGX dashboard at startup, waiting for baseline speed and heartbeat events](images/dashboard_waiting.png)

Open `http://127.0.0.1:8765/` in a browser on the FVP host.

**VERFITY — remote browser SSH forwarding.** If the browser is on another machine, use the SSH command below there. Replace `USER` and `DGX_HOST` with the values you use to access your DGX. Keep that SSH connection open and open the same URL in the browser on that machine. The operator supplied the browser view and server output. The SSH tunnel invocation has no operator transcript in this run.
<!-- VERIFY: Record the browser opening through the documented loopback SSH forward. -->

```sh
ssh -N -L 8765:127.0.0.1:8765 USER@DGX_HOST
```

## Capture the baseline

Reuse the host terminals and shell assignments from the manual exercise. In A, B, and C, paste the `dashboard_log` assignment printed in D. Use the same `lab` SSH configuration, `domu1_data_ip`, and `speed_port` as the preceding exercise.

In **terminal A**, run the [heartbeat loop](4_verify_speed_exchange.md#record-the-baseline-and-start-the-heartbeat) using the same SSH command and append `| tee -a "$dashboard_log"` after its closing single quote. The browser shows the latest heartbeat sequence, PID, boot ID, and age. Keep A running through both exchanges and the reboot.

![DGX dashboard receiving the domu1 heartbeat while waiting for the baseline speed exchange](images/dashboard_heartbeat.png)

In **terminal C**, start the receiver and append its output to the event log.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu1 \
    "cd \"\$HOME/zena-speed-ack\" && exec ./speed-ack receive '$domu1_data_ip' '$speed_port'" |
    tee -a "$dashboard_log"
printf 'domu1 receiver exit=%s\n' "${PIPESTATUS[0]}"
```

Wait for `READY` in C. In **terminal B**, start the sender and append its reply to the same event log.

```sh
ssh -F "$lab/ssh_config" zena-lab-domu2 \
    "cd \"\$HOME/zena-speed-ack\" && exec ./speed-ack send '$domu1_data_ip' '$speed_port'" |
    tee -a "$dashboard_log"
printf 'domu2 sender exit=%s\n' "${PIPESTATUS[0]}"
```

In Bash, `PIPESTATUS[0]` captures the SSH exit status in these two pipelines. The dashboard shows `Baseline exchange verified` when it has the three speed lines and `ACK samples=3`.

![DGX dashboard at baseline showing 63 km/h, three speed readings, ACK count 3, and the domu1 heartbeat](images/dashboard_baseline.png)

## Mark the reboot and wait for fresh data

In B, append the reboot marker before sending the request from Dom0. The failed marker gives the dashboard a separate state if the command returns an error.

```sh
(
    set -e
    test -w "$dashboard_log"
    ssh -F "$lab/ssh_config" zena-lab-dom0 'xl list'
    printf 'DOMU2_REBOOT_REQUESTED\n' | tee -a "$dashboard_log"
    reboot_status=0
    ssh -F "$lab/ssh_config" zena-lab-dom0 'xl reboot domu2' || reboot_status=$?
    printf 'xl reboot exit=%s\n' "$reboot_status"
    if [ "$reboot_status" -ne 0 ]; then
        printf 'DOMU2_REBOOT_FAILED\n' | tee -a "$dashboard_log"
        exit "$reboot_status"
    fi
    ssh -F "$lab/ssh_config" zena-lab-dom0 'xl list'
)
```

The screen labels the previous speed as `Last known reading` and waits for a fresh batch and ACK. Check that the heartbeat sequence advances with the same PID and boot ID. The speed program sends one batch per invocation, so the reboot marker defines the dashboard's waiting interval.

![DGX dashboard waiting for fresh samples and ACK, with the previous speed labeled Last known reading and the same domu1 heartbeat](images/dashboard_rebooting.png)

Use the [manual recovery checks](4_verify_speed_exchange.md#reboot-domu2-and-restore-the-sender) to confirm the new Linux boot ID and restore `domu2` data networking and the sender binary if missing. In the DGX run, Xen assigned a new domain ID, the temporary test IP had to be re-added, and the sender had to be copied back from the build host. Restart the receiver from terminal C using the same command and event log. After `READY`, run the sender again in B.

## Verify recovery on the dashboard

In the DGX run, the second exchange again displayed `0 → 42 → 63 km/h`. The sender printed `ACK samples=3`, and both SSH process statuses were `0`. The dashboard updated **Last update**, showed `domu2 recovered`, and kept the same heartbeat PID and boot ID while its sequence advanced.

| DGX dashboard event | Observed UTC time | Evidence |
|---|---|---|
| Baseline speed samples and ACK | `22:02:08` | Latest speed `63 km/h`, heartbeat sequence `338` |
| `domu2` reboot requested | `22:03:59` | Last known reading retained, batch and ACK cleared, heartbeat sequence `440` |
| Recovered speed samples and ACK | `22:10:48` | New three-reading batch and ACK `3`, heartbeat sequence `795` with the same PID `4170` and boot ID |

These are DGX receipt times for the manually operated demo. The interval includes operator checks, network restoration, and redeployment before the second send.

![Recovered DGX dashboard showing a new batch of three speeds and ACK count 3, the unchanged domu1 heartbeat process, and all three timeline events](images/dashboard_recovered.png)

Save the event log and stop A and D with **Ctrl+C** when finished. The dashboard prints the saved log path. Continue with [lab cleanup](4_verify_speed_exchange.md#clean-up-the-lab).
