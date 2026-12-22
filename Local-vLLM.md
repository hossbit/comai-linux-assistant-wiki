# Local vLLM guide

Run local AI models through a Linux server using vLLM for text and, optionally,
vLLM-Omni for supported multimodal models. This guide covers the usual path;
[advanced setup and the full reference](Local-vLLM-Advanced.md) cover special
hardware and configuration.

## Requirements

- Linux on x86-64 or ARM64. Ubuntu/Debian and Fedora/RHEL-style package managers
  are supported by the installer; actual wheel support depends on the upstream
  version, architecture, distribution, GPU, and driver.
- A supported GPU with a working driver and enough VRAM for your model. NVIDIA
  is the simplest tested path; [AMD and CPU](#amd-and-cpu-installation) need
  additional compatibility checks.
- Enough disk space for packages and model weights. An install can download
  several gigabytes. The installer may request `sudo` for system packages.

The installer chooses a Python that the vLLM release supports, so you do not
need to pick one. If none is available, it downloads an isolated Python (3.12
today) using uv inside `~/ai-vllm`; it does not replace your system Python.
Existing environments are preserved unless you explicitly install, repair,
update, or uninstall that backend.

## Install

Run the installer:

```bash
curl -fsSL https://hossbit.github.io/localvllm/install.sh | bash
```

Open a new terminal, then follow the prompts:

```bash
localvllm
```

Running `localvllm` shows the command reference. Run `localvllm menu` to open
the optional interactive interface.

The menu lists your models; choose a number to run one. Quick keys download
(**d**), start (**r**), stop (**s**) and chat (**c**), and four submenus hold
the rest:

| Key | Submenu | What is in it |
| --- | --- | --- |
| **m** | Models | Search, download, add a folder, fit check, suggested settings, benchmark, list, disk usage, remove |
| **v** | Server | Start, stop, restart, apply changes, serving mode, vLLM or Omni, autostart, unload |
| **a** | Chat and API | Terminal chat, API docs or dashboard, API details, API keys |
| **h** | Health and updates | Status, metrics, logs, doctor, versions, update, rollback |

Both engines have the same workflow and separate model lists. If an engine is
missing, the menu offers to install it.

The default installation directory is `~/ai-vllm`. If `localvllm` is not found,
open a new terminal or add `~/.local/bin` to your `PATH`.

### AMD and CPU installation

The manager detects NVIDIA and AMD hardware, but cannot safely choose the
correct ROCm or CPU wheel for every device. A working AMD ROCm stack and a
matching vLLM wheel are required; the installer stops with a guide if no ROCm
wheel is configured rather than downloading a CUDA wheel. CPU inference is experimental in this project;
it may require a CPU-specific wheel or an upstream source build. The installer
will not install GPU drivers. For GGUF models or a simpler CPU option, see
[Local AI Server](https://github.com/hossbit/local-ai-server).

Follow the [AMD and CPU compatibility steps](Local-vLLM-Advanced.md#amd-and-cpu-installation)
when needed. For ARM64 and Fedora/RHEL, wheel and driver availability still
depend on your specific configuration; see [platform notes](#platform-notes).

### Platform notes

- **ARM64:** vLLM publishes some ARM64 builds and vLLM-Omni provides ARM64 CUDA
  container images, but not every combination has a pip wheel. This manager
  does not install the container images. Verify your model, GPU, and build in
  the [vLLM hardware guide](https://docs.vllm.ai/en/latest/getting_started/installation/).
- **Fedora/RHEL:** the installer supports `dnf` and `yum` for system packages.
  The installed Python environment still needs a compatible upstream wheel and
  driver. Support varies by distro release, glibc, architecture and GPU.
- **AMD:** check the [upstream ROCm instructions](https://docs.vllm.ai/en/stable/getting_started/installation/gpu/)
  and the [Omni platform guide](https://docs.vllm.ai/projects/vllm-omni/en/latest/getting_started/installation/gpu/)
  for the version you are installing. This manager cannot guarantee matching
  wheels across all ROCm stacks.

### Platform checks

| Platform | Manager behavior | Requirement outside the manager |
| --- | --- | --- |
| Linux ARM64 | Accepts `aarch64`/`arm64`; automatic routing selects the ARM64 binary | A wheel matching CPU architecture, GPU and glibc |
| Fedora/RHEL | Installs system dependencies using `dnf` or `yum`; isolated Python avoids replacing system Python | Supported OS release, drivers and upstream wheel ABI |
| AMD ROCm | Selects Python 3.12; verifies PyTorch has ROCm support after installation/update | Exact ROCm vLLM version and matching wheel index |
| Several GPUs | Preserves device masks and per-model parallelism settings | Model topology, GPU interconnect and enough memory |

ROCm wheel selection must use an exact version, including its ROCm suffix,
with the matching index from the [official instructions](https://github.com/vllm-project/vllm/blob/main/docs/getting_started/installation/gpu.rocm.inc.md).
Simply adding an extra index to a `latest` installation can still select a
CUDA wheel. The manager rejects a non-ROCm PyTorch build when ROCm is requested.
For Omni, pin the matching vLLM/Omni release pair and follow its
[ROCm deployment instructions](https://github.com/vllm-project/vllm-omni/blob/main/docs/getting_started/installation/gpu/rocm.inc.md).
Older RHEL releases can have an insufficient glibc; installing a newer Python
alone does not resolve that. Use an upstream-supported OS or container workflow.
The manager currently manages native virtual environments, not containers.

Installer regression checks simulate ARM64 and Red Hat paths; this does not
constitute real inference testing on those machines. Real AMD, ARM64, Red Hat
and multi-GPU inference still require access to matching hardware.

## Find a model that fits

```bash
localvllm search qwen3              # Ten popular matches on Hugging Face
localvllm fit Qwen/Qwen3-0.6B       # Compare with your GPU memory and free disk
```

`search` sends your words to huggingface.co and leaves out GGUF repositories.
`fit` reads file sizes without downloading anything and answers *should fit*,
*tight* or *too big*. It is an estimate: a model close to the limit may still
need a smaller context. `add` runs the same check first and asks before
downloading a model that looks too big.

## Chat in the terminal

With the server running:

```bash
localvllm chat                      # Conversation; /reset clears, /exit leaves
localvllm chat -m "What is Linux?"  # One reply, then exit
localvllm chat --think              # Also show <think> reasoning
```

`chat` never starts or reconfigures the server. A long conversation can exceed
the model's context; use `/reset`. `localvllm bench` measures the speed of the
running model.

## Choose your workflow

Engine and serving method are independent: choose vLLM or Omni first, then
direct/manual or automatic switching. The configured default is the backend used
when `--backend` is omitted, not a claim that its service is running.

### Guided configuration

Run `localvllm menu` in a terminal and accept the guided setup. It asks for an engine, serving method and
model source (download, own folder, or registered model). It previews the plan
before applying it; the final successful step saves the selected backend as
your default. Engine installation has a separate prompt when needed. Setup leaves
services stopped and prints the exact start command. It refuses to configure a
running backend; stop it yourself before rerunning setup. A failed step reports
an error; earlier successful downloads/registrations can be reused on retry.
Cancelling before confirmation applies no configuration commands.

### Independent commands

Every command works without setup. Examples below use the vLLM backend; replace
`--backend vllm` with `--backend omni` for Omni. Install Omni first with
`localvllm backend install omni`, and apply its model-specific recipe as needed.

Direct/manual:

```bash
localvllm --backend vllm add ORG/MODEL
localvllm --backend vllm use ORG/MODEL
localvllm --backend vllm mode direct
localvllm --backend vllm start
localvllm --backend vllm status
```

Automatic switching:

```bash
localvllm --backend vllm add ORG/MODEL
localvllm --backend vllm mode swap
localvllm --backend vllm start
localvllm --backend vllm status
```

For your own model folder, replace `add ORG/MODEL` with `add /path/to/model` and
select its registered folder name using `use MODEL` in direct mode. Adding a
model to a running router does not interrupt it; `reload` applies changes when
ready and may restart the service. To persist a default, run
`localvllm backend default vllm` or `localvllm backend default omni`.

`localvllm help paths` summarizes these choices. If a step fails, read the
problem and next command in the output; installation, model selection, service
startup and UI readiness are checked separately. `ui` remains passive: direct
opens API documentation, swap opens the dashboard, and a stopped service gets
an explicit start instruction.

Design references: [CLI guidelines](https://clig.dev/#errors),
[vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart/), and
[Omni quickstart](https://docs.vllm.ai/projects/vllm-omni/en/latest/getting_started/quickstart/).

## Help and troubleshooting

Run `localvllm` or `localvllm help` for the command reference. Focused guides:
`localvllm help models`, `modes`, `keys`, `logs`, `metrics`, or `troubleshoot`.
The optional interactive menu remains available through `localvllm menu`.

### One log directory

All manager log files live in `<install directory>/logs`, normally `~/ai-vllm/logs`.

| File | What it contains |
| --- | --- |
| `vllm.log`, `omni.log` | Runtime output; in automatic mode this includes router, HTTP access and model worker output |
| `install.log`, `update.log` | Installer/updater console output after the installation path is known |
| `install-packages-vllm.log`, `install-packages-omni.log` | Package installation details |
| `update-packages-vllm.log`, `update-packages-omni.log` | Package upgrade details |
| `manager-events.log` | Mutating command names, backend and exit code; no command arguments or key secrets |
| `browser.log` | Desktop browser-launcher diagnostics |
| `service-vllm.log`, `service-omni.log` | Journal output saved when using `logs --service` |

```bash
localvllm logs                       # Follow active backend; Ctrl+C exits
localvllm logs omni                  # Follow Omni
localvllm logs --list                # Discover filenames and categories
localvllm logs --path                # Show the directory
localvllm logs all --no-follow -n 80  # Recent output from every current log file
localvllm logs --file update.log --no-follow
localvllm logs --service --no-follow # Save/display recent systemd startup messages
```

Live file following survives log replacement on restart. Earlier sessions use
timestamped filenames; `LOCALVLLM_LOG_KEEP` defaults to five archived sessions per
file. Runtime logs rotate on service start; operation logs rotate on their next
invocation, journal copies when requested, and the event log rotates on a later
write after exceeding 2 MiB. These are session-based policies, not continuous
size limits for a long-running process. Existing `pip-install-*.log` files remain
available as legacy logs. `logs all` follows files that exist when it starts;
run it again to include newly created files. Raw systemd journals still reside
in the system journal; `--service` brings a copy into the common directory.
Logs are local; review upstream messages for private paths/URLs before sharing.

### Useful metrics

```bash
localvllm status --metrics
localvllm status --metrics --watch
localvllm --backend omni metrics
localvllm status --metrics --raw
```

The readable view shows running/waiting requests, peak KV cache usage across
reported engines, cumulative token/request counters, and cumulative mean
time to first token. Watch mode samples generation counter changes every two
seconds. Counter resets produce `n/a`, not a negative speed. Missing metrics
also show `n/a`. Hardware GPU memory is for visible devices, not per-model usage.

In automatic mode, only ready workers are queried directly over loopback;
monitoring never sends an inference request or wakes an unloaded model.
`--raw` returns the native backend endpoint, which is the router's own metrics
in automatic mode. Omni image/audio/video stage metrics vary by model/version;
text-token fields may be unavailable. See the
[upstream metric definitions](https://github.com/vllm-project/vllm/blob/main/docs/design/metrics.md).

## Serving modes

**Direct is the default.** Your client connects straight to vLLM or Omni,
without a proxy. Select a model in the menu to switch and start it.

**Automatic switching is optional.** llama-swap lists all registered models on
the same API address and starts the requested model on demand. Each backend
loads one model at a time. The menu's mode option handles enabling it, or use:

```bash
localvllm mode swap
localvllm --backend omni mode swap
```

The first enable downloads an official llama-swap release and verifies
its SHA256 checksum. Direct installs do not download it. If a server is running,
changing mode stops the old service and starts the new one on the same port;
a failed change restores the previous mode. Models, tuning and API keys remain
available in both modes. If the server was stopped, start it from the menu.

Return to direct mode:

```bash
localvllm mode direct
localvllm --backend omni mode direct
```

Use `localvllm mode` to see the selected backend's mode. Each backend has its own
mode, port and service. If both use the same GPU, budget memory across both;
independent backends do not coordinate GPU reservations.

### Which model is loaded?

```bash
localvllm models
localvllm --backend omni models
```

In automatic mode, the **STATE** column reports the selected backend's live
router state: `loaded`, `loading`, `unloading`, or `unloaded`. Requests can switch
models, so run the command again to refresh. The saved **Selection for direct
mode** is only the model to use when returning to direct mode. If the router
cannot be queried, the state is `unavailable`; it never substitutes that saved
selection. A stopped service has no loaded models.

In direct mode, **SELECTED** marks the manually chosen model. `version` and
`status --json` distinguish this saved choice from models reported by the running
API. A stopped service has no active models. An unreachable API reports its
runtime state as unavailable. The menu shows live model states in automatic mode.

For scripts, `localvllm models --json` includes `mode`, each model's `state`,
`direct_model`, `active_models`, and `runtime_state_available`. In automatic mode,
`active_model` is populated only when exactly one model is loaded; use
`active_models` for the full list. Direct mode also uses API-reported models for
these fields; `direct_model` always preserves your saved selection.

### Web interface

The selected backend must already be running. `ui --open` never starts a service,
loads a model, or changes mode. If stopped, it prints the backend-specific start
command. In direct mode, choose your model with `use MODEL` before starting.
A running service whose API is still loading or unreachable gets a separate
status/logs diagnostic. Browser launcher errors are recorded in `logs/browser.log`.
Direct mode opens API documentation, not a chat or model-management interface;
automatic mode opens llama-swap's dashboard.


In automatic mode, open llama-swap's model dashboard:

```bash
localvllm ui --open
localvllm --backend omni ui --open
```

In the menu, choose **a**, then **2**, to open the same page. On a headless server, `localvllm ui`
prints the URL. You can explicitly request it with `localvllm ui --dashboard`.
The dashboard provides model load/unload, status and logs. In direct mode,
`localvllm ui --open` opens the engine's API documentation instead.

Automatic mode currently binds to loopback. Default dashboard addresses are
`http://127.0.0.1:8000/ui` for vLLM and `http://127.0.0.1:8091/ui` for Omni.
Use an SSH tunnel from another computer; for example,
`ssh -L 8000:127.0.0.1:8000 user@server`, then open the local URL. Upstream
model APIs that are not supported by the proxy remain available in direct mode.

## Example models and downloads

In the menu, choose **m**, then **3**, to select and download an example model. Weight storage
estimates exclude runtime memory and KV caches. Larger context and concurrent
requests need additional memory. Omni models may require several stages and the
[matching upstream deployment recipe](https://docs.vllm.ai/projects/vllm-omni/en/latest/models/supported_models/).
Examples are starting points; custom Hugging Face IDs remain supported.

Before downloading, Local vLLM shows the cache location and available filesystem
space. For gated models, accept the model's access conditions on Hugging Face
and provide an account read token using `HF_TOKEN` or `LOCALVLLM_HF_TOKEN` in your
environment. Downloads reuse cached files; rerun the same command after a failed
connection to resume. Never put a token in an issue or log you share.

## Apply or remove registrations

`add` preserves the running service. In automatic mode, apply new
registrations with `localvllm reload` (menu: **v**, then **4**) when ready.
Applying a changed launcher may restart the backend and interrupt requests.
A failed application restores the previous launcher and attempts service recovery.

Run `localvllm remove MODEL` (menu: **m**, then **11**) to remove a
registration. Stop the backend and select a different direct-mode model first.
Weight files and the shared download cache are preserved. User-managed folders
or links must be moved outside the model library first; they are never deleted.

To free disk space, `localvllm remove MODEL --delete-files` (menu: **m**, then
**12**) also deletes a downloaded Hugging Face model, all revisions, after you
confirm. This cannot be undone; download it again to get it back. It works for
the selected model too, and refuses when another registration uses the same
files. `localvllm disk` shows what takes the space.

Use `--backend omni` for Omni. Reload before starting after removing registrations.

## Add models

The simplest way is the menu. For direct commands, download without changing
the running model, then select it:

```bash
localvllm add org/model-name
localvllm use org/model-name
localvllm start
```

For Omni, use `localvllm --backend omni` with `use`, or choose Omni in setup.
See [model setup and GGUF notes](Local-vLLM-Advanced.md#add-models).

### Where to put your own models

Use one complete folder per model:

```text
~/ai-vllm/models/vllm/my-text-model/
~/ai-vllm/models/omni/my-omni-model/
```

Keep the original `config.json` (or `model_index.json` for diffusion pipelines),
tokenizer files, all weight shards, and every required model component together.
A lone `.safetensors` file is not a complete model. The model must also be
supported by the selected engine. For GGUF, use [Local AI Server](https://github.com/hossbit/local-ai-server).

You can add a folder from any disk without copying it:

```bash
localvllm add /mnt/models/my-text-model
```

After registering, copying or linking your folder:

```bash
localvllm models --paths
localvllm use my-text-model
localvllm start vllm
```

For Omni, select it explicitly:

```bash
localvllm --backend omni use my-omni-model
localvllm start omni
```

You can keep large model collections on another disk without copying them:

```bash
localvllm use /mnt/models/my-text-model
```

Selecting a different model restarts the backend if it is already running.
For a shared library link instead, use `ln -s /mnt/models/my-text-model ~/ai-vllm/models/vllm/my-text-model`.

### Downloaded models and cache

A Hugging Face ID downloads weights on first start. The shared cache is
`~/ai-vllm/hf-cache/`; successful starts add readable model links under the
selected backend's `models/` folder. Links reuse the same weights, saving disk
space. `localvllm models --paths` shows the library path and cache target.
Your manually added folders are never replaced by these links.

Keep cache files while a model link uses them. Moving a linked model to
another machine requires its actual files, not just the link. Custom
`LOCALVLLM_DIR` and `LOCALVLLM_HF_HOME` settings change these paths; the CLI
prints the configured locations.

## Commands

```bash
localvllm                       # Show commands
localvllm menu                  # Guided setup and model management
localvllm search WORDS         # Find models on Hugging Face
localvllm fit ORG/MODEL        # Check GPU and disk before downloading
localvllm add ORG/MODEL        # Download/register without selecting it
localvllm add /path/to/model    # Register an existing complete folder
localvllm mode                 # Show the serving mode
localvllm status                # Server status
localvllm chat                  # Talk to the running model
localvllm bench                 # Measure its speed
localvllm disk                  # Space used by engines, models and cache
localvllm models                # Available models
localvllm ui --open             # API docs or model dashboard
localvllm doctor all            # Diagnostics
localvllm backend install omni   # Install or repair Omni
localvllm update                # Active backend, llama-swap and helpers
localvllm update --all          # Every installed backend
```

[Full command reference](Local-vLLM-Advanced.md#commands).

## Versions and updates

```bash
localvllm version
localvllm update             # Active backend, llama-swap and helpers
localvllm update --all       # Every installed backend
```

`version` shows the manager, vLLM, Omni, Python, serving mode and installed
llama-swap version/path. In the menu, choose **h**, then **7**, to update all installed components.

A normal update checks the active backend, shared manager/helpers, and an
installed project-managed llama-swap binary. The active backend is selected by
`--backend`, or the configured default when omitted. Use `localvllm update --all`
to update every installed backend. It does not install llama-swap
on direct-only installations. Router downloads are verified and staged before
replacement; failures restore the previous files and serving configuration.
A shared router update restarts affected running routers, including Omni.
An external llama-swap selected by `LOCALVLLM_LLAMA_SWAP_BIN` or PATH is reported
but left for its owner/package manager to update.

If the new vLLM release cannot run on an environment's Python, the update builds
that environment again with a compatible one and keeps the old environment for
`localvllm update --rollback`. Packages you added to it by hand are not carried
over, and the rebuild needs about 20 GB free. This starts with Local vLLM 1.7.0:
if your environment already uses Python 3.10, run `localvllm update` twice, once
to get the new manager and once to rebuild.

`localvllm update --scripts-only` refreshes manager files without changing engine
or router versions. `--vllm-only` updates engine packages only. `--no-start`
leaves affected services stopped, including after a failed update. Models are
kept; updates do not download new model-weight revisions automatically.

## Configuration

The two backends have separate models, ports, keys and environments. See
[configuration and per-model options](Local-vLLM-Advanced.md#configuration).

## Troubleshooting

### Omni says no matching distribution or Python 3.14

Older manager versions may select Python 3.14, which current Omni releases do
not support. Refresh the manager, then retry:

```bash
localvllm update --scripts-only
localvllm backend install omni
```

The new installer finds a compatible interpreter or automatically downloads an
isolated Python 3.12. It also matches the vLLM and Omni release lines.
A running service may be restarted by the update. The download requires internet
and disk space. If it still fails, inspect `~/ai-vllm/logs/pip-install-omni.log`
and run `localvllm doctor all`. Other causes include unsupported wheels,
missing GPU drivers, network errors, or insufficient disk space.

### The model does not start on a small GPU

`localvllm start` stops the service (so it does not keep restarting) and prints
the cause and the lines to add, for example `MAX_MODEL_LEN=3072` and
`MAX_NUM_SEQS=64`. In a terminal it offers to add them and start again. `localvllm suggest` shows settings sized to your GPU. See
[out of memory during startup](Local-vLLM-Advanced.md#out-of-memory-during-startup).

For other issues, see the [troubleshooting reference](Local-vLLM-Advanced.md#troubleshooting).

## Security

Servers bind to `127.0.0.1` by default. API keys do not protect every vLLM
endpoint. Use a TLS reverse proxy with authentication for network exposure.
Read the [security reference](Local-vLLM-Advanced.md#security).

## More help

[Advanced guide](Local-vLLM-Advanced.md) ·
[Project README](https://github.com/hossbit/local-ai-server-vllm#readme) ·
[Report an issue](https://github.com/hossbit/local-ai-server-vllm/issues)
