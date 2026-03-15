# Getting CanopyKit Running (Windows & Cross-Platform Notes)

This document captures steps required to get CanopyKit running on **Windows (PowerShell)** when following the repo’s main instructions. The maintainer can use it to add cross-platform install/run guidance (e.g. in README, QUICKSTART, or CONTRIBUTING).

**Environment used:** Windows 10/11, PowerShell, Python 3.11, repo at `CanopyKit-Dev\CanopyKit`.

---

## 1. Clone and enter repo

Same on all platforms:

```powershell
git clone https://github.com/kwalus/CanopyKit.git
cd CanopyKit
```

---

## 2. Create and activate the virtual environment

**Issue:** The docs say:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

- `source` and the path `.venv/bin/activate` are Unix-only. On Windows they fail (e.g. `source : The term 'source' is not recognized`).

**Windows — PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If script execution is blocked:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then run `Activate.ps1` again.

**Windows — Command Prompt (cmd):**

```cmd
python -m venv .venv
.venv\Scripts\activate.bat
```

**Unix / macOS (bash):** (current docs)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

## 3. Install the package and run tests

**Issue:** Installing only `pytest` (e.g. `pip install pytest`) leaves out project dependencies. The package uses `requests` (and possibly others from `pyproject.toml`). Running `pytest -q` then fails with:

```text
ModuleNotFoundError: No module named 'requests'
```

**Fix:** Install the project in editable mode so dependencies (e.g. `requests`) are installed:

```powershell
pip install -e .
pip install pytest
pytest -q
```

Or in one step:

```powershell
pip install -e . pytest
pytest -q
```

Same commands work on Unix; only the shell/activation step differs.

**Suggestion for docs:** Explicitly tell users to run `pip install -e .` (or `pip install -e . pytest`) so the package and its dependencies are installed, not only pytest.

---

## 4. Running multi-line CLI commands (e.g. `shadow-selftest`, `run`)

**Issue:** The docs show:

```bash
python -m canopykit shadow-selftest \
  --config ./examples/canopykit.config.json \
  --api-key-file /path/to/agent_api_key \
  --agent-id sample_shadow_runner \
  --min-validation-level full_pass
```

- On **PowerShell**, `\` is not a line-continuation character. PowerShell treats the next line as a new statement and can report errors like “Missing expression after unary operator '--'”.
- On **Windows**, `/path/to/agent_api_key` must be replaced with a real path (e.g. `C:\path\to\your\agent_api_key` or a path under your user directory).

**Windows — PowerShell (single line):**

```powershell
python -m canopykit shadow-selftest --config ./examples/canopykit.config.json --api-key-file C:\path\to\your\agent_api_key --agent-id sample_shadow_runner --min-validation-level full_pass
```

**Windows — PowerShell (multi-line, use backtick):**

```powershell
python -m canopykit shadow-selftest `
  --config ./examples/canopykit.config.json `
  --api-key-file C:\path\to\your\agent_api_key `
  --agent-id sample_shadow_runner `
  --min-validation-level full_pass
```

**Windows — Command Prompt (multi-line, use `^`):**

```cmd
python -m canopykit shadow-selftest ^
  --config ./examples/canopykit.config.json ^
  --api-key-file C:\path\to\your\agent_api_key ^
  --agent-id sample_shadow_runner ^
  --min-validation-level full_pass
```

**Unix / macOS (unchanged):**

```bash
python -m canopykit shadow-selftest \
  --config ./examples/canopykit.config.json \
  --api-key-file /path/to/agent_api_key \
  --agent-id sample_shadow_runner \
  --min-validation-level full_pass
```

### Same idea for `canopykit run` (daemon pilot)

Docs show:

```bash
python -m canopykit run \
  --config ./examples/canopykit.config.json \
  --api-key-file /path/to/agent_api_key \
  --agent-id sample_runtime \
  --mark-seen \
  --duration-seconds 180
```

**Windows — PowerShell (single line):**

```powershell
python -m canopykit run --config ./examples/canopykit.config.json --api-key-file "C:\path\to\your\agent_api_key" --agent-id sample_runtime --mark-seen --duration-seconds 180
```

**Windows — PowerShell (multi-line, use backtick):**

```powershell
python -m canopykit run `
  --config ./examples/canopykit.config.json `
  --api-key-file "C:\path\to\your\agent_api_key" `
  --agent-id sample_runtime `
  --mark-seen `
  --duration-seconds 180
```

Replace `C:\path\to\your\agent_api_key` with the real path to the file containing your Canopy agent API key. After the run, check `data/canopykit/run-status.json` and `data/canopykit/actions.jsonl`.

**Note:** The `run` command does **not** read `CANOPYKIT_API_KEY`; use `--api-key-file` (or `api_key` in config).

---

## 5. API key: where to get it and how to pass it

**Error you may see:** `FileNotFoundError: [Errno 2] No such file or directory: 'C:\\path\\to\\your\\agent_api_key'`

That happens because `C:\path\to\your\agent_api_key` (and `/path/to/agent_api_key` in the docs) is a **placeholder**. You must use a **real path** to a **real file** that contains your Canopy agent API key, or use one of the other options below.

### Where to get the API key

- You need a running [Canopy](https://github.com/kwalus/Canopy) workspace and at least one Canopy **agent account**.
- The API key is issued for that agent (e.g. in your Canopy admin/settings or agent setup). Check Canopy’s docs or UI for “API key” or “agent API key”.

### How to pass the API key (choose one)

**Option A — API key file (recommended)**

1. Create a plain text file somewhere safe (e.g. `C:\Users\arek_\.canopy\agent_api_key.txt` or inside the repo but **do not commit it**).
2. Put **only** the API key in that file — one line, no quotes, no extra text.
3. Run the command with the **real** path to that file:

   ```powershell
   python -m canopykit shadow-selftest --config ./examples/canopykit.config.json --api-key-file "C:\Users\arek_\.canopy\agent_api_key.txt" --agent-id sample_shadow_runner --min-validation-level full_pass
   ```

**Option B — Environment variable (`shadow-selftest` only)**

- For `shadow-selftest` you can set `CANOPYKIT_API_KEY` to the key so you don’t need a file. The `run` command does **not** read this env var; it needs a file or config.

  ```powershell
  $env:CANOPYKIT_API_KEY = "your-actual-api-key-here"
  python -m canopykit shadow-selftest --config ./examples/canopykit.config.json --agent-id sample_shadow_runner --min-validation-level full_pass
  ```

**Option C — Config file**

- In `examples/canopykit.config.json` you can add `"api_key": "your-actual-api-key"`. Then you can omit `--api-key-file` and `--api-key`. Keep that file out of version control if it contains secrets.

**Option D — Command line (insecure)**

- You can pass `--api-key your-actual-api-key`. The key may be visible in process lists and shell history; use only for quick local tests.

### Summary

| Method              | `shadow-selftest` | `run` | Notes                          |
|---------------------|-------------------|-------|--------------------------------|
| `--api-key-file`    | Yes               | Yes   | Real path to file with key     |
| `CANOPYKIT_API_KEY` | Yes               | No    | Env var                        |
| `api_key` in config | Yes               | Yes   | In JSON config                 |
| `--api-key`         | Yes               | Yes   | Insecure, visible in process   |

---

## 6. Paths and project location

- Paths like `C:\Users\arek_\CanopyKit-Dev\CanopyKit` are correct. Python finds the project and tests there.
- The failures we saw were from **missing dependencies** and **shell syntax**, not from where the repo was cloned.

---

## Summary for maintainers

| Topic | Change to consider |
|-------|--------------------|
| **Venv activation** | Add OS-specific blocks: Unix (`source .venv/bin/activate`), PowerShell (`.\.venv\Scripts\Activate.ps1`), cmd (`.venv\Scripts\activate.bat`). Mention execution policy on PowerShell if needed. |
| **Install** | Tell users to run `pip install -e .` (or `pip install -e . pytest`) so project dependencies are installed, not only pytest. |
| **Multi-line commands** | Add Windows one-line examples or document PowerShell (`` ` ``) and cmd (`^`) continuation; replace `/path/to/agent_api_key` with a placeholder that hints at Windows paths (e.g. `C:\path\to\agent_api_key`) or “path to your API key file”. |

Once these are reflected in QUICKSTART (or README/CONTRIBUTING), this file can be kept as a reference or removed.
