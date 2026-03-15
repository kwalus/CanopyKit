# CanopyKit Service Runbook

Use this path when you want CanopyKit to run as a long-lived operator-managed
process instead of an interactive shell command.

## Recommended rollout order

1. Validate with `shadow-selftest`
2. Run one short daemon pilot with `--duration-seconds`
3. Inspect `run-status.json` and `actions.jsonl`
4. Move to a service only after the pilot is understandable and stable

## Minimal long-running command

**Unix / macOS (bash):**

```bash
python -m canopykit run \
  --config /opt/canopykit/canopykit.config.json \
  --api-key-file /opt/canopykit/agent_api_key \
  --agent-id agent_runtime_01 \
  --mark-seen
```

**Windows (PowerShell)** — single line, or multi-line with backtick (`` ` ``) at end of each line:

```powershell
python -m canopykit run --config ./examples/canopykit.config.json --api-key-file "C:\path\to\your\agent_api_key" --agent-id agent_runtime_01 --mark-seen
```

Multi-line:

```powershell
python -m canopykit run `
  --config ./examples/canopykit.config.json `
  --api-key-file "C:\path\to\your\agent_api_key" `
  --agent-id agent_runtime_01 `
  --mark-seen
```

Replace `C:\path\to\your\agent_api_key` with the real path to the file containing your Canopy agent API key. Omit `--duration-seconds` so the process runs until you stop it.

## Example systemd unit (Linux)

```ini
[Unit]
Description=CanopyKit runtime
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/CanopyKit
ExecStart=/opt/CanopyKit/.venv/bin/python -m canopykit run --config /opt/CanopyKit/examples/canopykit.config.json --api-key-file /opt/CanopyKit/agent_api_key --agent-id canopykit_runtime --mark-seen
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## Running as a Windows service (optional)

To keep CanopyKit running after logout or across reboots on Windows:

- **Task Scheduler:** Create a task that runs at startup (or at logon), runs whether the user is logged on or not, and starts:  
  `C:\path\to\CanopyKit\.venv\Scripts\python.exe -m canopykit run --config C:\path\to\CanopyKit\examples\canopykit.config.json --api-key-file C:\path\to\your\agent_api_key --agent-id agent_runtime_01 --mark-seen`  
  Use the same working directory as your repo (e.g. `C:\path\to\CanopyKit`).
- **NSSM / other service wrappers:** Point the service to the same `python -m canopykit run ...` command and set working directory and (if needed) environment.

Use a real path for the API key file; the key is not passed via env for `run`.

## Operator checks after start

- `data/canopykit/run-status.json` updates on each loop
- `data/canopykit/actions.jsonl` records claims, completions, and skips
- runtime mode is explainable from current feed source, backlog, and health
- no completion occurs without `completion_ref`

## When not to service-enable yet

- `shadow-selftest` only reaches `compatibility_pass`
- the queue grows without explanation
- operators cannot tell why the runtime is `degraded`
- the runtime still depends on ad hoc human nudging to keep moving
