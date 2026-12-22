# Local AI Service

LocalAI runs local GGUF models through llama.cpp and llama-swap. Its Bash
commands manage installation, models, backends, and a local OpenAI-compatible
API. You can use the upstream browser dashboard or connect another client.

Model support depends on your installed llama.cpp version. Chat, base
completion, embedding, and reranking models use different request types;
vision and audio models may need a matching projector.

## Quick start

### 1. Install

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | bash
```

The default backend is Vulkan. On a machine where llama.cpp finds no GPU, the
installer uses the CPU backend instead (LocalAI 1.10.0 and newer). To choose
CPU explicitly:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | LLAMA_CPP_BACKEND=cpu bash
```

Minimal server images without `git` or `tar` need no preparation: the
one-line installer installs `tar` with your package manager.

### 2. Add a model

Add a compatible GGUF model: link a file you have, or download one with
`localai add ORG/REPO:QUANT`. Use a chat or instruct
model for your first chat request.

```bash
localai add /path/to/MODEL.gguf
localai reload
localai start
localai models
```

Replace `/path/to/MODEL.gguf` with your downloaded file. Find its exact
model ID in the output of `localai models`.

### 3. Check and open

```bash
localai doctor --chat
localai ui --chat --open
```

On a server without a desktop, run `localai ui` to print the dashboard URL.
Since LocalAI 1.12.0, `localai connect` prints client setup and `localai menu`
lets you pick common tasks and models by number.

| Default location | Purpose |
| --- | --- |
| `~/ai/models/` | GGUF model files |
| `~/ai/conf/localai.conf` | Global settings |
| `~/ai/conf/models.d/MODEL_ID.conf` | Settings for one model |
| `http://127.0.0.1:11435/ui` | llama-swap dashboard |
| `http://127.0.0.1:11435/v1` | Client API base URL |

These are defaults. Use the URLs printed by `localai status` or `localai ui`
if your installation uses a different port or directory.

## Find what you need

| I want to… | Read |
| --- | --- |
| Install in another directory or from source | [Installation options](#install-localai) |
| Add a model or its split files | [Add models](#add-models) |
| Find a model on Hugging Face | [Find and download](#find-and-download-a-model) |
| Remove a model | [Remove a model](#remove-a-model) |
| Keep two models loaded | [Keep models loaded](#keep-models-loaded-together) |
| Start, stop, or check the service | [Daily commands](#start-stop-restart) |
| Open chat or manage loaded models | [Browser dashboard](#browser-dashboard-and-chat) |
| Connect a client or call the API | [Connect applications](#connect-applications) |
| Measure speed | [Suggestions and benchmarks](#suggestions-and-benchmarks) |
| Change one model's settings | [Per-model overrides](#per-model-overrides) |
| Choose CPU, CUDA, or another backend | [Backend selection](#backend-selection) |
| Protect requests with a key | [API keys](#api-keys) |
| Solve a startup or model error | [Troubleshooting](#troubleshooting) |
| Find every command | [Command reference](#commands) |


## Install LocalAI

Use the quick start above for a default installation. The following options
cover custom directories, source installs, and pinned component versions.

Default install:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | bash
```

CPU-only install for simple VMs, older machines, or systems without a supported
GPU backend:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | LLAMA_CPP_BACKEND=cpu bash
```

The LocalAI installer downloads current `llama.cpp` and `llama-swap` releases
by default. Pin explicit versions only when you need a known-good build:

```bash
LLAMA_CPP_VERSION=b9672 LLAMA_SWAP_VERSION=v226 ./install-local-ai.sh
```

Upstream `llama.cpp` publishes two release channels: fast-moving `b[NUM]`
tags cut on nearly every commit ("bleeding-edge"), and slower `vX.Y.Z` tags
("stable") for downstream distribution. LocalAI tracks `b[NUM]` by default
when `LLAMA_CPP_VERSION=latest` (the installer's default) — set
`LLAMA_CPP_CHANNEL=stable` to track `vX.Y.Z` instead:

```bash
LLAMA_CPP_CHANNEL=stable ./install-local-ai.sh
```

A stable `vX.Y.Z` release ships no backend binaries of its own, only a
pointer to the bleeding-edge build it was cut from; LocalAI resolves that
pointer automatically either way, so `localai version` always reports the
actual `llama.cpp` build installed, not just the channel tag.

Custom install directory:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | LOCALAI_DIR="$HOME/my-ai" bash
```

Manual install from source:

```bash
git clone https://github.com/hossbit/local-ai-server.git
cd local-ai-server
chmod +x ./*.sh
./install-local-ai.sh
```

Install with a specific llama.cpp backend. The installer defaults to Vulkan
when `LLAMA_CPP_BACKEND` isn't set — see [Backend Selection](#backend-selection)
below for what each one means and how to switch later without reinstalling:

```bash
LLAMA_CPP_BACKEND=cpu ./install-local-ai.sh
LLAMA_CPP_BACKEND=vulkan ./install-local-ai.sh
LLAMA_CPP_BACKEND=rocm ./install-local-ai.sh
LLAMA_CPP_BACKEND=openvino ./install-local-ai.sh
LLAMA_CPP_BACKEND=sycl-fp16 ./install-local-ai.sh
LLAMA_CPP_BACKEND=sycl-fp32 ./install-local-ai.sh
LLAMA_CPP_BACKEND=cuda ./install-local-ai.sh
LLAMA_CPP_BACKEND=auto ./install-local-ai.sh
```

The same `LLAMA_CPP_BACKEND=<name>` form also works piped through the
one-line installer, e.g. `curl -fsSL https://hossbit.github.io/localai/install.sh | LLAMA_CPP_BACKEND=vulkan bash`.

Already installed? Use `localai backend install BACKEND` to add a backend
without switching. See [Managing Multiple Backends](#managing-multiple-backends).

## Add Models

Choose a model supported by your installed llama.cpp version. A filename alone
does not guarantee compatibility. Follow the model publisher's guidance for
context limits, pooling, templates, and projectors.

Use a chat or instruct GGUF model for chat requests. For example:

```text
Qwen2.5-Coder-7B-Instruct-Q2_K.gguf
Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf
```

### Find and download a model

LocalAI 1.12.0 and newer can search and download for you:

```bash
localai search qwen coder                  # repositories, most downloaded first
localai add ORG/REPO                       # list files: fits GPU, fits RAM, tight, too big
localai add ORG/REPO:Q4_K_M                # download one
localai add /path/to/MODEL.gguf            # or link a file you already have
localai reload
```

The fit labels compare file size with your VRAM and RAM. They are a rough
guide, because context size also uses memory. Downloads are checked against
their checksum and resume when interrupted. Set `HF_TOKEN` for private or
gated repositories.

For a vision model, `localai add` also downloads or links the `mmproj*.gguf`
projector and puts both in one folder. If you downloaded the model earlier
without it, run the same command again.

### Remove a model

```bash
localai remove MODEL_ID
```

A linked model loses only its link; your files stay. Downloaded files are
deleted after you confirm (`--yes` skips the question). Its `models.d` file is
kept. Run `localai reload` afterwards.

### Add files by hand

Place GGUF files under the LocalAI models directory:

```text
~/ai/models
```

Models on another disk can stay there. Since LocalAI 1.10.0 a symlink to a
`.gguf` file or to a model folder is discovered like the real thing, and so is
a symlinked `~/ai/models` directory. Broken links are ignored.

```bash
ln -s /data/models/Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf ~/ai/models/
```

Example with an existing file:

```bash
cp Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf ~/ai/models/
localai reload
localai start
localai check
localai models
```

Example with the Hugging Face CLI:

```bash
python3 -m pip install --user huggingface_hub
hf auth login

hf download bartowski/Qwen2.5-Coder-7B-Instruct-GGUF \
  Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf \
  --local-dir ~/ai/models
```

Some model repositories require a Hugging Face account and read token. See
[Hugging Face access tokens](https://huggingface.co/docs/hub/security-tokens).

The model ID exposed by LocalAI is the filename without `.gguf`:

```text
Qwen2.5-Coder-7B-Instruct-Q4_K_M.gguf
```

becomes:

```text
Qwen2.5-Coder-7B-Instruct-Q4_K_M
```

Embedding models, such as many `bge` or `e5` files, are for embeddings and
search-style workflows. They are not the right first choice for chat.

Quantization tradeoffs:

| Quantization | Use |
| --- | --- |
| Q2_K | Smallest, lower quality, useful for limited RAM or quick tests |
| Q4_K_M | Better default balance for chat quality and memory |
| Q6_K/Q8_0 | Higher quality, more memory |

Use `localai suggest` after adding large models to get advisory runtime settings
based on your installed models, RAM, backend, and detected GPU memory. The
advisor uses the actual GGUF file size as the base estimate, not an exact
parameter-count formula. Runtime memory also depends on context length, KV
cache type, batch size, backend buffers, and operating-system headroom.

### Split GGUF Models

Split GGUF models are supported when shards use llama.cpp canonical naming:

```text
name-00001-of-00003.gguf
name-00002-of-00003.gguf
name-00003-of-00003.gguf
```

For a small number of split models, a flat layout works:

```text
~/ai/models/DeepSeek-V4-Flash-UD-IQ1_M-00001-of-00003.gguf
~/ai/models/DeepSeek-V4-Flash-UD-IQ1_M-00002-of-00003.gguf
~/ai/models/DeepSeek-V4-Flash-UD-IQ1_M-00003-of-00003.gguf
```

For many split models, use one folder per model:

```text
~/ai/models/deepseek-v4-flash/
  DeepSeek-V4-Flash-UD-IQ1_M-00001-of-00003.gguf
  DeepSeek-V4-Flash-UD-IQ1_M-00002-of-00003.gguf
  DeepSeek-V4-Flash-UD-IQ1_M-00003-of-00003.gguf
```

LocalAI registers only the first shard and passes it to `llama-server`;
llama.cpp loads the remaining shards from the same directory. If a folder
contains one model, the folder name becomes the model ID.

Files that look like split fragments but do not follow canonical naming are
skipped with a warning. Rename shards to `name-00001-of-000NN.gguf`, keep all
shards in one directory, or merge them:

```bash
llama-gguf-split --merge FIRST_SHARD.gguf OUTPUT.gguf
```

## Start, Stop, Restart

Use the LocalAI command:

```bash
localai start
localai stop
localai restart
```

Or use the LocalAI user service directly:

```bash
systemctl --user start localai
systemctl --user stop localai
systemctl --user restart localai
```

Start LocalAI at boot and keep it running after you log out:

```bash
localai autostart on
localai start
```

LocalAI runs as a systemd *user* service. Without lingering, systemd stops a
user's services when their last session ends, so on a server you reach over SSH
the API goes away when you disconnect, and an enabled service only starts once
you log in again. `localai autostart on` enables the service and turns on
lingering for your user (`loginctl enable-linger`, using sudo when polkit does
not allow it). `localai autostart status` shows both settings;
`localai autostart off` disables the service and leaves lingering on, because
other user services may rely on it.

## Check Status

```bash
localai status
localai check
localai models
```

`localai check` verifies the process, port, and API model list. Add `--chat`
to also round-trip a real chat completion against the first configured chat
model, which confirms the model loads and generates:

```bash
localai doctor --chat
```

Manual API check:

```bash
curl -s http://127.0.0.1:11435/v1/models | jq -r .data[].id
```

## Browser Dashboard and Chat

LocalAI is a Bash project with shortcuts to llama-swap’s built-in dashboard:

```bash
localai ui --help                  # all destinations and examples
localai ui --chat --open           # chat playground
localai ui --models --open         # live model management
localai ui --logs --open           # troubleshooting logs
localai ui --performance --open    # live system statistics
localai ui                         # print dashboard and chat URLs
localai ui --open                  # open the dashboard on a Linux desktop
localai ui --open MODEL_ID         # open one model's llama.cpp chat UI
localai models                    # find the exact model ID
```

The dashboard is served by llama-swap at `/ui`; model chat is served through
`/upstream/MODEL_ID/`. The dashboard provides chat and model management without a separate
frontend installation. Run `localai update` to update installed components and helper scripts.

On SSH or a headless server, `localai ui` prints URLs without launching a
browser. `--open` requires a graphical desktop and `xdg-open`. Open the URL
from a browser that can reach the server; a loopback address refers to the
machine where the browser runs.

With API keys enabled, the dashboard (llama-swap v281 or newer) shows a sign-in
form: enter your saved API key. Older llama-swap versions show the browser's
login prompt instead: leave the username blank and use the key as the password.
`localai key list` only shows metadata; if you need a new secret, run
`localai key create browser` and save the key printed once. Keys are never
included in the printed URL.


## Connect Applications

`localai connect` prints your API address with ready-to-paste setup for curl,
Python and OpenCode (LocalAI 1.12.0+). Add `curl`, `python` or `opencode` to
show one, and `--model MODEL_ID` to choose the model. It never prints your API
key; the examples read it from `LOCALAI_API_KEY`.

Set an OpenAI-compatible client's API base URL to:

```text
http://127.0.0.1:11435/v1
```

Choose an exact model ID from `localai models`. When [API keys](#api-keys)
are enabled, use your saved key in the client's API-key field.

The loopback address reaches LocalAI from the same computer. From another
computer, use a reachable server address and configure authentication.

### List models

```bash
curl -fsS http://127.0.0.1:11435/v1/models
```

### Send a chat request

Replace `MODEL_ID` with your chat model's ID:

```bash
curl -fsS http://127.0.0.1:11435/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "Reply with OK"}],
    "max_tokens": 32
  }'
```

For an authenticated API, add `-H "Authorization: Bearer YOUR_SAVED_KEY"`.

| Model mode | API path |
| --- | --- |
| Chat / instruct | `/v1/chat/completions` |
| Base completion | `/v1/completions` |
| Embedding | `/v1/embeddings` |
| Reranking | `/v1/rerank` |


## Suggestions and Benchmarks

Start with advice based on model file size, detected RAM/VRAM, and the active
backend:

```bash
localai suggest
localai suggest MODEL_ID
```

Suggestions are estimates. Context, cache, batching, model architecture, and
other running applications also affect memory and speed.

To save a suggestion as the model's own settings (LocalAI 1.12.0+):

```bash
localai suggest --apply MODEL_ID
localai reload
localai config MODEL_ID --reset    # undo: removes all of that model's settings
```

### Measure your current configuration

```bash
localai suggest --benchmark MODEL_ID --runs 3 --tokens 128
```

The command warms the model once, then reports median timings from measured
requests. It can unload another model while loading the selected model.
It does not change settings.

| Option | When to use it |
| --- | --- |
| `--runs N` | Repeat 1–10 measured requests; default 3 |
| `--tokens N` | Limit generated output to 1–4096 tokens; default 128 |
| `--type auto` | Use configured model mode, then filename hints; default |
| `--type chat` or `--type completion` | Select chat or base-model requests |
| `--type embedding` or `--type reranking` | Select retrieval workloads |
| `--prompt-file FILE` | Supply your own text input |
| `--json` | Return samples and medians for comparison |

### Save comparable results

LocalAI 1.12.0 and newer keeps every benchmark in `~/ai/conf/benchmarks.jsonl`,
with the backend, context size and GPU layers it ran with:

```bash
localai suggest --history
localai suggest --history MODEL_ID
```

To keep one run's full samples in your own file:

```bash
localai suggest --benchmark MODEL_ID --runs 3 --tokens 128 --json > benchmark.json
```

Compare the same model, workload, token limit, and settings on idle hardware.
Median request time includes API overhead; engine token speeds appear only
when the response provides them. Embeddings and reranking may show request
time without token speeds. This measures text workload speed, not answer
quality, maximum context, or vision/audio performance.


## Per-Model Overrides

Global settings and auto-tuning apply to every model the same way. To
override settings for one model, drop a file at
`conf/models.d/<model-id>.conf`, using the same `<model-id>` shown by
`localai models`. It's sourced as bash after auto-tuning runs, so it can set:

| Term | Meaning |
| --- | --- |
| Context | The token space available to a request; larger values usually need more memory |
| GPU layers | How much model work is placed on the GPU |
| KV cache | Memory used to retain context during generation |
| Parallel | How many requests can be processed at once |
| Batch / microbatch | How input tokens are grouped for processing |

### Change settings from the command line

LocalAI 1.12.0 and newer edits this file for you and checks each value:

```bash
localai config MODEL_ID                             # show settings
localai config MODEL_ID ctx_size=8192 parallel=1
localai config MODEL_ID ctx_size=                   # back to the default
localai config MODEL_ID --reset                     # remove all its settings
localai reload
```

`localai config --help` lists the supported keys. Edit the file by hand for
anything else.

### Keep models loaded together

By default loading one model unloads another. To keep one in memory, for
example an embedding model next to a chat model:

```bash
localai config EMBED_MODEL_ID keep_loaded=1
localai reload
```

Loading other models no longer unloads it, and several kept models run at the
same time. A kept model does not expire unless you also set its `ttl`. Make
sure the models fit in memory together.

### Start with a small override

Only set values you need. This is an example, not a profile for every model:

```bash
# ~/ai/conf/models.d/MODEL_ID.conf
CTX_SIZE=4096
PARALLEL=1
```

`MODEL_ID` must match `localai models`. Keep context within the model's
supported limit, then apply the change:

```bash
localai reload
localai check
```

### Choose the model's mode

Use an explicit mode for models whose filenames do not describe their purpose:

| Setting | Intended workload |
| --- | --- |
| `MODEL_TYPE=chat` | Chat or instruct model |
| `MODEL_TYPE=completion` | Base model using a plain prompt |
| `MODEL_TYPE=embedding` | Text embedding model |
| `MODEL_TYPE=reranking` | Query/document relevance model |

For embeddings, leave `POOLING` empty to use the model default, or set
`mean`, `cls`, `last`, `none`, or `rank` only as required by the model.

### Keep batching within memory limits

Each embedding input must fit the context and microbatch. Match
`BATCH_SIZE` and `UBATCH_SIZE` to your chunk size and available memory.
Longer documents should be split into chunks.

Since 1.6.13, model settings apply after auto-tuning and reset to global defaults
for each model. Use the supported variables directly instead of the internal
`COMMON_EXTRA_ARGS`.

<details>
<summary>Advanced override variables — choose only those your model needs</summary>

```bash
# conf/models.d/MODEL_ID.conf
CTX_SIZE=32768
THREADS=8
PARALLEL=1
BATCH_SIZE=512
UBATCH_SIZE=128
JINJA=1
MLOCK=0
NO_MMAP=0
N_GPU_LAYERS=999        # or "auto"/"all"
CACHE_TYPE_K=q8_0
CACHE_TYPE_V=q8_0
FLASH_ATTN=1
SPEC_TYPE=ngram-simple  # or "" to disable for this model
SPEC_DRAFT_N_MAX=24
TTL=0                   # seconds; 0 = never auto-unload
ALIASES="gpt-4o-mini, coder"
MMPROJ=/path/to/mmproj.gguf
SET_TEMPERATURE=0.2
SET_TOP_P=0.9
EXTRA_ARGS="--no-mmproj-offload"
SPLIT_MODE=none        # or "layer"/"tensor"; blank = llama-server's own default
TENSOR_SPLIT=3,1
MAIN_GPU=1
DEVICE=CUDA1            # pin this one model to a specific GPU
CPU_MOE=1               # or N_CPU_MOE=20; see MoE CPU Offload
OVERRIDE_TENSOR="blk\.(2[0-9]|[3-9][0-9])\.ffn_.*_exps\.=CPU"
REASONING=auto           # see Reasoning / Thinking Models
REASONING_BUDGET=-1
REASONING_FORMAT=deepseek
REASONING_PRESERVE=1
SPEC_DRAFT_MODEL=/path/to/small-draft-model.gguf  # see Speculative Decoding
SPEC_DRAFT_N_MIN=2
SPEC_DRAFT_DEVICE=CUDA1
SPEC_DRAFT_NGL=999
SPEC_DRAFT_CACHE_TYPE_K=q8_0
SPEC_DRAFT_CACHE_TYPE_V=q8_0
SPEC_DRAFT_CPU_MOE=1
SPEC_DRAFT_N_CPU_MOE=20
MMPROJ_URL=https://example.com/mmproj.gguf  # see Multimodal Models
MMPROJ_OFFLOAD=1
IMAGE_MIN_TOKENS=64
IMAGE_MAX_TOKENS=1024
LORA="/path/to/a.gguf, /path/to/b.gguf"
LORA_SCALED=/path/to/c.gguf:0.5
```

</details>


`ALIASES` becomes llama-swap `aliases:`; `SET_TEMPERATURE`/`SET_TOP_P` become
a `filters.setParams` block. Embedding models get `LOCALAI_EMBEDDING_TTL`
(120s default) automatically unless a `models.d` file sets `TTL` explicitly.

An alias must differ from its own model ID and be unique across all models,
otherwise llama-swap refuses to start. LocalAI skips such an alias with a
warning; the first model (in file order) keeps a shared alias.

`LORA`/`LORA_SCALED` accept a comma-separated list of adapter paths (plain
paths for `LORA`, `path:scale` pairs for `LORA_SCALED`) and pass it straight
through as llama-server's own `--lora`/`--lora-scaled` comma list.

`EXTRA_ARGS` as a plain string (as above) works for simple space-separated
flags. If a value itself needs embedded spaces or quotes -- for example
Qwen's own thinking-mode toggle -- declare it as a bash array instead, and
each element is safely quoted for you:

```bash
EXTRA_ARGS=(--chat-template-kwargs '{"enable_thinking":false}')
```

Don't hand-escape quotes into a plain-string `EXTRA_ARGS`; the generated
`cmd:` line is re-parsed by llama-swap's own tokenizer, so characters like
`"` and `{` surviving that second parse is exactly what the array form
guarantees and manual escaping usually gets wrong.

## LocalAI Configuration

Installed LocalAI defaults live in:

```text
~/ai/conf/localai.conf
```

Environment variables can override runtime settings for one start:

```bash
LOCALAI_CTX_SIZE=8192 LOCALAI_N_GPU_LAYERS=20 localai start
LOCALAI_FLASH_ATTN=1 LOCALAI_PARALLEL=2 localai start
```

Useful tuning variables:

<details>
<summary>Global configuration reference</summary>

| Variable | Effect | Example |
| --- | --- | --- |
| `LOCALAI_CTX_SIZE` | Sets `--ctx-size`. | `LOCALAI_CTX_SIZE=16384` |
| `LOCALAI_N_GPU_LAYERS` | Sets `--n-gpu-layers` (overridden per model when auto-tune is on; see below). | `LOCALAI_N_GPU_LAYERS=20` |
| `LOCALAI_THREADS` | Sets `-t`. | `LOCALAI_THREADS=8` |
| `LOCALAI_CACHE_TYPE_K` / `LOCALAI_CACHE_TYPE_V` | Set KV cache quantization (overridden per model when auto-tune is on). | `LOCALAI_CACHE_TYPE_K=q8_0 LOCALAI_CACHE_TYPE_V=q8_0` |
| `LOCALAI_PARALLEL` | Adds `--parallel` when set. | `LOCALAI_PARALLEL=4` |
| `LOCALAI_BATCH_SIZE` | Adds `--batch-size` when set. | `LOCALAI_BATCH_SIZE=2048` |
| `LOCALAI_UBATCH_SIZE` | Adds `--ubatch-size` when set. | `LOCALAI_UBATCH_SIZE=512` |
| `LOCALAI_FLASH_ATTN` | Adds `--flash-attn on` when set to `1` (overridden per model when auto-tune is on). | `LOCALAI_FLASH_ATTN=1` |
| `LOCALAI_JINJA` | Adds `--jinja` when set to `1`. | `LOCALAI_JINJA=1` |
| `LOCALAI_MLOCK` | Set to `1` to lock the model in RAM. Maps onto llama-server's `--load-mode` (`mmap+mlock`, or `mlock` if combined with `LOCALAI_NO_MMAP=1`). | `LOCALAI_MLOCK=1` |
| `LOCALAI_NO_MMAP` | Set to `1` to disable memory-mapping the model. Maps onto `--load-mode` the same way as `LOCALAI_MLOCK`. | `LOCALAI_NO_MMAP=1` |
| `LOCALAI_EXTRA_LLAMA_ARGS` | Appends extra single-line llama-server flags. | `LOCALAI_EXTRA_LLAMA_ARGS="--no-warmup"` |
| `LOCALAI_SPLIT_MODE` | Sets `--split-mode` (`none`, `layer`, or `tensor`) for multi-GPU installs. See [Multi-GPU](#multi-gpu). | `LOCALAI_SPLIT_MODE=layer` |
| `LOCALAI_TENSOR_SPLIT` | Sets `--tensor-split`, e.g. `3,1` to give GPU 0 three times GPU 1's share. | `LOCALAI_TENSOR_SPLIT=3,1` |
| `LOCALAI_MAIN_GPU` | Sets `--main-gpu` (device index), used with `--split-mode none`. | `LOCALAI_MAIN_GPU=1` |
| `LOCALAI_DEVICE` | Sets `--device`, a comma-separated device list (e.g. `CUDA0,CUDA1`) to restrict which GPUs llama-server uses. | `LOCALAI_DEVICE=CUDA0,CUDA1` |
| `LOCALAI_AUTO_TUNE` | `1` (default on non-CPU backends) auto-computes per-model GPU layers/cache/flash-attn. Set `0` to force the flat values above onto every model. | `LOCALAI_AUTO_TUNE=0` |
| `LOCALAI_SPEC_TYPE` | Speculative-decoding mode. Defaults to `ngram-simple` on non-CPU backends, `""` on CPU. See [Speculative Decoding](#speculative-decoding). | `LOCALAI_SPEC_TYPE=draft-mtp` |
| `LOCALAI_SPEC_DRAFT_SAMPLING` | Optional `greedy` or `probabilistic` sampling for `draft-simple`/`draft-mtp` on supported engines. Empty preserves defaults. | `LOCALAI_SPEC_DRAFT_SAMPLING=probabilistic` |
| `LOCALAI_SPEC_DRAFT_N_MAX` | Max tokens to draft per step for speculative decoding. Default `16`. | `LOCALAI_SPEC_DRAFT_N_MAX=32` |
| `LOCALAI_SPEC_DRAFT_CACHE_TYPE_K` / `LOCALAI_SPEC_DRAFT_CACHE_TYPE_V` | KV cache quantization for the speculative draft model. Default unset. See [Speculative Decoding](#speculative-decoding). | `LOCALAI_SPEC_DRAFT_CACHE_TYPE_K=q8_0` |
| `LOCALAI_MTP_MODELS_DIR` | Directory of MTP (multi-token prediction) assistant models for speculative decoding; maps onto llama-server `--models-dir`. Empty (default) disables it. See [Speculative Decoding](#speculative-decoding). | `LOCALAI_MTP_MODELS_DIR="~/ai/models/mtp"` |
| `LOCALAI_SPEC_DRAFT_CPU_MOE` / `LOCALAI_SPEC_DRAFT_N_CPU_MOE` | MoE CPU offload for the draft model (`--cpu-moe-draft` / `--n-cpu-moe-draft`). Default off. See [MoE CPU Offload](#moe-cpu-offload). | `LOCALAI_SPEC_DRAFT_N_CPU_MOE=2` |
| `LOCALAI_CPU_MOE` | `1` keeps every MoE expert layer on CPU (`--cpu-moe`). Default `0`. See [MoE CPU Offload](#moe-cpu-offload). | `LOCALAI_CPU_MOE=1` |
| `LOCALAI_N_CPU_MOE` | Keeps only the first N expert layers on CPU (`--n-cpu-moe N`); wins over `LOCALAI_CPU_MOE` when both are set. Default unset. See [MoE CPU Offload](#moe-cpu-offload). | `LOCALAI_N_CPU_MOE=4` |
| `LOCALAI_MOE_CACHE_MIB` | Optional GPU cache for CPU-offloaded MoE experts, in MiB. Default `0` (off); requires engine support. Prefer setting per model. | `LOCALAI_MOE_CACHE_MIB=256` |
| `LOCALAI_DISABLE_KEEP_ALIVES` | Opens a fresh backend connection per request to work around intermittent streaming-related 502 errors. Default `0` (off); requires llama-swap v263+. Prefer setting per model. | `LOCALAI_DISABLE_KEEP_ALIVES=1` |
| `LOCALAI_REASONING` | Sets `--reasoning` (`on`/`off`/`auto`) for thinking models. Default unset (llama-server auto-detects from the chat template). See [Reasoning / Thinking Models](#reasoning--thinking-models). | `LOCALAI_REASONING=on` |
| `LOCALAI_REASONING_BUDGET` | Sets `--reasoning-budget` (token budget; `-1` unrestricted, `0` = answer immediately). Default unset. | `LOCALAI_REASONING_BUDGET=1024` |
| `LOCALAI_REASONING_FORMAT` | Sets `--reasoning-format` (`none`/`deepseek`/`deepseek-legacy`). Default unset. | `LOCALAI_REASONING_FORMAT=deepseek` |
| `LOCALAI_REASONING_PRESERVE` | `1` sets `--reasoning-preserve`, keeping the reasoning trace across turns. Default `0`. | `LOCALAI_REASONING_PRESERVE=1` |
| `LOCALAI_METRICS_ENABLED` | `1` (default) exposes llama-swap's `/metrics` endpoint; `0` turns the system/GPU statistics collection off entirely (the generated config sets llama-swap's `performance.disabled: true`). See [Metrics](#metrics). | `LOCALAI_METRICS_ENABLED=0` |
| `LOCALAI_PRELOAD_MODELS` | Comma/space-separated model IDs to warm on `start`/`restart`. See [Preloading Models](#preloading-models). | `LOCALAI_PRELOAD_MODELS="deepseek-v4-flash"` |
| `LOCALAI_EMBEDDING_TTL` | Default `ttl` (seconds) applied to detected embedding models. Default `120`. | `LOCALAI_EMBEDDING_TTL=300` |
| `LOCALAI_MAX_REQUEST_BODY_MB` | Global request-body size limit in MB. Blank keeps the upstream default (currently 250 MB). An explicit value requires llama-swap v266+. | `LOCALAI_MAX_REQUEST_BODY_MB=500` |
| `LOCALAI_MODELS_OVERRIDE_SUBDIR` | Subdirectory name for per-model override files. Default `models.d`. See [Per-Model Overrides](#per-model-overrides). | `LOCALAI_MODELS_OVERRIDE_SUBDIR=models.d` |
| `LOCALAI_API_KEY_FILE` | Key registry filename under `conf/`. Default `api-keys.tsv`. See [API Keys](#api-keys). | `LOCALAI_API_KEY_FILE=api-keys.tsv` |
| `LOCALAI_REQUIRE_API_KEY` | `1` refuses to generate a config with zero active keys, so auth can never be silently disabled. Default `0`. See [API Keys](#api-keys). | `LOCALAI_REQUIRE_API_KEY=1` |

</details>

## Auto-Tuning

On any non-CPU backend, `rebuild-config.sh` (run automatically by
`start`/`restart`/`reload`) auto-tunes each model instead of applying one flat
setting to all of them:

- `--n-gpu-layers auto` — lets llama-server fit layers to free device memory
  at load time. This is deliberately not a fixed number: llama-server's own
  auto-fit logic is disabled whenever `-ngl` is set to an explicit number, so
  a hardcoded "does it fit" guess is actually less safe than `auto` and can
  OOM a model that would otherwise have partially offloaded successfully.
- `--cache-type-k f16 --cache-type-v f16` — compatible defaults, including
  models with attention dimensions that do not support quantized cache.
  Compatible models can opt into `CACHE_TYPE_K=q8_0` and `CACHE_TYPE_V=q8_0`
  in their `models.d` overrides to reduce memory use.
- `--flash-attn on`.

Set `LOCALAI_AUTO_TUNE=0` to disable this and use the flat
`LOCALAI_N_GPU_LAYERS`/`LOCALAI_CACHE_TYPE_K`/`LOCALAI_CACHE_TYPE_V`/`LOCALAI_FLASH_ATTN`
values from the table above for every model instead.

## Backend Selection

The LocalAI installer defaults to the Vulkan llama.cpp backend. See
[Install LocalAI](#install-localai) above for the install command for each
backend.

If a non-CPU backend installs but cannot run on the system, LocalAI retries once
with the CPU backend by default.

Since LocalAI 1.10.0 the default (or `auto`) Vulkan choice also switches to the
CPU backend when `llama-server --list-devices` lists no GPU. A Vulkan loader
with only a software driver (Mesa's lavapipe) is enough for Vulkan to install,
but llama.cpp then runs on the CPU with the GPU settings. An explicit
`LLAMA_CPP_BACKEND=vulkan` keeps Vulkan.

CPU installs use conservative runtime settings:

```text
LOCALAI_N_GPU_LAYERS=0
LOCALAI_CTX_SIZE=4096
LOCALAI_FLASH_ATTN=0
LOCALAI_PARALLEL=1
```

CPU mode is useful for compatibility testing, but larger models may be slow.

Before LocalAI 1.9.0, installed CPU backends used the GPU settings by mistake
(16384 context, two parallel slots). From 1.9.0 the CPU settings above apply.
If you need the longer context, set `LOCALAI_CTX_SIZE=16384` in
`~/ai/conf/localai.conf` and run `localai reload`.

### CUDA

CPU, Vulkan, ROCm, OpenVINO, and SYCL install prebuilt llama.cpp releases.
By default LocalAI builds CUDA from source against your installed CUDA Toolkit
and GPU architecture, so its initial installation takes longer. No CUDA
Toolkit? Use the [prebuilt CUDA build](#prebuilt-cuda-no-cuda-toolkit)
instead.

`auto` selects CUDA when the driver and compiler are usable, then Vulkan,
then CPU. Explicit `cuda` requires CUDA and reports a clear error when its
requirements are missing. Performance depends on the model, settings, and
hardware; use [benchmarks](#suggestions-and-benchmarks) to compare.

`auto` and explicit `cuda` both need:

- A working NVIDIA driver — `nvidia-smi` must succeed and list a GPU.
- The CUDA Toolkit's `nvcc` compiler, found on `PATH`, in a common location
  (`/usr/local/cuda/bin/nvcc`, etc.), or via `LOCALAI_NVCC=/path/to/nvcc`.

**`nvidia-smi`'s "CUDA Version" is the driver's maximum supported runtime, not
proof the CUDA Toolkit is installed.** A GPU with a current driver and no
`nvcc` will not build with CUDA. The installer never installs the CUDA
Toolkit or an NVIDIA driver for you — that's a deliberately manual,
system-sensitive step. Install a CUDA Toolkit yourself (see your distro's or
[NVIDIA's own instructions](https://developer.nvidia.com/cuda-downloads)),
or point `LOCALAI_NVCC` at one you already have, or use `vulkan`/`auto`
instead.

Useful overrides:

```bash
# Pin a specific nvcc when more than one CUDA Toolkit is installed.
LLAMA_CPP_BACKEND=cuda LOCALAI_NVCC=/usr/local/cuda-12.4/bin/nvcc ./install-local-ai.sh

# Pin GPU architectures (compute capability) instead of auto-detecting it.
# 86 = Ampere laptop/desktop (RTX 30-series), 89 = Ada (RTX 40-series).
LLAMA_CPP_BACKEND=cuda LOCALAI_CUDA_ARCHITECTURES=86 ./install-local-ai.sh

# Explicit "cuda" fails clearly by default if the environment isn't usable.
# Set this to fall back to vulkan/cpu automatically instead (auto mode
# already does this without needing the flag).
LOCALAI_CUDA_FALLBACK=1
```

CUDA compatibility depends on the driver, CUDA Toolkit, host C++ compiler,
GPU architecture, CMake, and the pinned `llama.cpp` revision all being
mutually compatible. A newer system compiler than the CUDA Toolkit supports
is a common failure (`nvcc` rejects it outright); installing an older `g++`
(e.g. `g++-13`) alongside your default compiler and re-running resolves it
without changing your system's default compiler.

CUDA doesn't change how GPU layers work: a 4GB GPU still does partial layer
offload rather than requiring the whole model to fit in VRAM, same as
Vulkan/ROCm — see [Auto-Tuning](#auto-tuning). Verify a CUDA install with:

```bash
~/ai/bin/llama-server --list-devices   # expect a "CUDA0 ... NVIDIA ..." line
localai version                         # "llama.cpp backend: cuda"
```

### Prebuilt CUDA (no CUDA Toolkit)

Since LocalAI 1.9.0 you can use llama.cpp's own prebuilt CUDA build instead of
compiling. It needs only a working NVIDIA driver; no CUDA Toolkit, compiler,
or CMake.

| CUDA build | Driver needed |
| --- | --- |
| CUDA 13.x | 580 or newer |
| CUDA 12.x | 570 or newer |

New install:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | LOCALAI_CUDA_BUILD=prebuilt LLAMA_CPP_BACKEND=cuda bash
```

Existing install: set `LOCALAI_CUDA_BUILD=prebuilt` in
`~/ai/conf/localai.conf`, then:

```bash
localai backend use cuda   # only if CUDA is not active yet
localai update        # replaces a source-built CUDA backend with the prebuilt one
```

How it works:

- LocalAI tries the newest CUDA version your driver supports, and installs it
  only after it detects your GPU. If that fails, it tries the next one; if
  none works, your current backend is left unchanged.
- The first install downloads about 600-800 MB: the llama.cpp build plus the
  CUDA runtime libraries. Later updates download only the 210 MB llama.cpp
  build until the CUDA version changes.
- Updates keep the method your CUDA backend was installed with. Set
  `LOCALAI_CUDA_BUILD=source` and run `localai update` to go back to compiling.
- `LOCALAI_CUDA_PREBUILT_VERSION=12.8` forces one CUDA version (it skips the
  driver check, not the GPU check).
- With `LOCALAI_CUDA_BUILD=prebuilt`, `auto` also selects CUDA whenever the
  driver works.

The source build stays the default because it is compiled for your exact GPU
and toolkit. `localai backend list` shows which method each CUDA backend uses.

### Switching Backends

Every backend you install stays on disk in its own slot
(`~/ai/bin/llama.cpp.d/<backend>/`) instead of being deleted when you switch
away from it, so switching back to one you've used before is instant:

```bash
localai backend use vulkan
localai backend use cuda
localai backend use auto
```

`switch` repoints the active backend and restarts the service — no
redownload, and for CUDA, no rebuild. If a backend was never installed
before, `switch` transparently installs it first (same as a fresh
`LLAMA_CPP_BACKEND=<name>` install above), then is instant on every switch
after that.

### Managing Multiple Backends

See everything you have installed, which one is active, and how much disk
space each uses:

```bash
localai backend list
```

```text
    BACKEND    BUILD        SIZE   DETAILS
    cpu        b12648       58M
*   cuda       b12648       861M   prebuilt, CUDA 13.5
    vulkan     b12648       90M
```

For CUDA, DETAILS shows `source build` or `prebuilt, CUDA X.Y`.

Install a backend without switching to it — useful for pre-building CUDA
ahead of time while staying on your current backend:

```bash
localai backend install cuda
```

Update everything you have installed (not just the active backend) to the
latest `llama.cpp` release/revision, without changing which one is active:

```bash
localai update --all
```

A plain `localai update` (no `--all`) only refreshes the currently active
backend, same as before.

## Fedora Notes

Fedora may need `git` before cloning the projects:

```bash
sudo dnf install -y git
```

LocalAI installs its runtime dependencies with `dnf`, including:

```text
ca-certificates curl iproute jq mesa-vulkan-drivers tar vulkan-loader
```

On RHEL 7/8, enable EPEL first if `jq` is not available from the enabled
repositories.

For a CPU-only Fedora VM, use:

```bash
curl -fsSL https://hossbit.github.io/localai/install.sh | LLAMA_CPP_BACKEND=cpu bash
```

For CUDA on Fedora/RHEL, the installer additionally installs ordinary build
tools with `dnf`:

```text
gcc gcc-c++ make cmake ninja-build pkgconfig git
```

Fedora doesn't ship the CUDA Toolkit itself in its own repositories — install
it from [NVIDIA's official CUDA repo](https://developer.nvidia.com/cuda-downloads)
for your Fedora/RHEL version before using `LLAMA_CPP_BACKEND=cuda` there.

## API Keys

By default LocalAI has no authentication, matching llama-swap's own default —
fine as long as it only listens on `127.0.0.1` (the default). If you plan to
reach it from another machine on your LAN, create a key first:

```bash
localai key create work-laptop
localai key list
localai key revoke KEY_ID
localai key rotate KEY_ID
```

`create` and `rotate` print the full secret exactly once, right after it
becomes active — save it immediately, it cannot be shown again. `list` only
ever shows a masked fingerprint.

Once at least one key is active, every request needs it:

```bash
curl http://127.0.0.1:11435/v1/models \
  -H "Authorization: Bearer sk-localai-REPLACE_ME"
```

Revoking the last active key returns to unauthenticated behavior, unless
`LOCALAI_REQUIRE_API_KEY=1` is set (see the table below), which makes config
generation refuse to produce an unauthenticated config at all.

Creating, revoking, or rotating a key restarts the running service, the same
way changing a model does. Keys are stored in `conf/api-keys.tsv`, outside
Git, mode `600`. Active keys are also rendered into `conf/keys.d/keys.yaml`
(mode `600`), each with a `# name` comment taken from its `api-keys.tsv`
label, and merged into the running config via llama-swap's `--config-dir` —
`conf/config.yaml` itself never contains a plaintext key. `keys.yaml` is
removed entirely once no keys are active. You still only manage keys through
`localai key ...`, never by hand-editing either file.

Using ComAI's `local` provider against a key-protected LocalAI? See
[Securing LocalAI With API Keys](ComAI-and-LocalAI.md#securing-localai-with-api-keys).

API keys authenticate requests; they don't encrypt them. For LAN/WAN access,
put a TLS-terminating reverse proxy in front and restrict it with a
firewall.


## Troubleshooting

| What you see | What to check next |
| --- | --- |
| No models listed | Confirm GGUF files are in the configured models directory, then run `localai reload` |
| Service is running but a request fails | Run `localai logs`; confirm the model mode and architecture support |
| Out-of-memory error | Reduce context, concurrency, or batching; check GPU offload with `localai suggest MODEL_ID` |
| Long embedding input fails | Split the input or adjust its context and microbatch limits |
| CUDA installation fails | Check both `nvidia-smi` and `nvcc`; see [CUDA requirements](#cuda). No CUDA Toolkit? Use the [prebuilt CUDA build](#prebuilt-cuda-no-cuda-toolkit) |
| Shorter context after updating a CPU install | LocalAI 1.9.0 applies the CPU defaults (4096); see [Backend Selection](#backend-selection) |
| Browser cannot connect | Use the printed service URL; `127.0.0.1` refers to the browser's own computer |
| Request is unauthorized | Use an active saved API key; keys are displayed only when created or rotated |
| Changed settings have no effect | Edit the correct model override, run `localai reload`, then check logs |

If configuration validation fails, LocalAI keeps the working configuration.
Correct the reported setting before retrying. An unsupported draft-sampling
setting needs a compatible llama.cpp build or removal of that setting.

See [Troubleshooting LocalAI](Troubleshooting-LocalAI.md) for more help.


## Logs

LocalAI service logs are written under the LocalAI install directory:

```bash
~/ai/logs/llama-swap.log
```

Watch logs:

```bash
localai logs
```

## Speculative Decoding

Non-CPU backends default to `LOCALAI_SPEC_TYPE=ngram-simple` with
`LOCALAI_SPEC_DRAFT_N_MAX=16`. This drafts tokens from patterns already seen
in the response (useful for code, which repeats structure) and verifies every
draft against the target model, so it never changes output quality, only
speed. It needs no separate draft model and no extra VRAM.

Set `LOCALAI_SPEC_TYPE=""` to disable it globally, or override it per model
(see below). Other supported values (draft-model and n-gram variants) come
from llama.cpp's own [speculative decoding
docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md).

The `draft-*` `SPEC_TYPE` values (`draft-simple`, `draft-eagle3`, `draft-mtp`,
`draft-dflash`, `draft-dflash2`, `draft-dspark`, `draft-lilicorr`) need an
actual smaller model to draft from, unlike the `ngram-*` self-speculative
variants above. `draft-dflash2` and `draft-lilicorr` need LocalAI 1.11.1 or
newer and a llama.cpp build that supports them. Point one at a model
with a per-model override (see [Per-Model Overrides](#per-model-overrides)):

```bash
# conf/models.d/big-model.conf
SPEC_TYPE=draft-simple          # select a draft-model mode first
SPEC_DRAFT_MODEL=/path/to/small-draft-model.gguf
SPEC_DRAFT_SAMPLING=probabilistic # optional; requires a newer llama.cpp
SPEC_DRAFT_N_MIN=2              # optional; minimum tokens to draft per step
SPEC_DRAFT_DEVICE=CUDA1         # optional; run the draft model on its own GPU
SPEC_DRAFT_NGL=999              # optional; GPU layers for the draft model
SPEC_DRAFT_CACHE_TYPE_K=q8_0    # optional; cheaper KV cache for the draft model
SPEC_DRAFT_CACHE_TYPE_V=q8_0
SPEC_DRAFT_CPU_MOE=1            # optional; keep draft-model MoE experts on CPU
SPEC_DRAFT_N_CPU_MOE=20         # or keep only the first N expert layers on CPU
```

## MoE CPU Offload

Large Mixture-of-Experts releases (DeepSeek, GLM, Qwen3-MoE, Kimi K2, gpt-oss,
...) are often far too big to fit entirely in VRAM even with heavy
quantization. llama.cpp can keep the (large, mostly-idle-per-token) expert
weights in system RAM while keeping attention and shared layers on GPU,
letting these models run on a GPU that could never hold the full model.
Set this per model with an override, since it only applies to MoE
architectures:

```bash
# conf/models.d/big-moe-model.conf
CPU_MOE=1        # keep every expert layer on CPU -- simplest "make it fit"
# or, for finer control (lower N = more experts stay on GPU = faster):
N_CPU_MOE=20     # keep only the first 20 expert layers on CPU
```

`N_CPU_MOE` wins over `CPU_MOE` when both are set. Start with `CPU_MOE=1` to
confirm the model loads at all, then switch to `N_CPU_MOE` and reduce N until
you run out of VRAM, for the best speed/fit tradeoff.

For even finer-grained placement than a flat layer count, `OVERRIDE_TENSOR`
takes a raw `-ot` tensor-buffer-type pattern (regex, including backslashes):

```bash
OVERRIDE_TENSOR="blk\.(2[0-9]|[3-9][0-9])\.ffn_.*_exps\.=CPU"
```

See llama.cpp's own docs on
[`--n-cpu-moe`/`--cpu-moe`](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
and `--override-tensor` for the full pattern syntax.

## Optional reliability and MoE settings
Normal installations need no changes. These settings are off by default and
can be added to `conf/models.d/<model-id>.conf` for a single model.

If streaming requests occasionally fail with `502` or `proxy error: EOF`, use:

```bash
DISABLE_KEEP_ALIVES=1
```

This opens a fresh backend connection for each request and requires llama-swap
v263 or newer. It does not change the public API or OpenCode configuration.

For a compatible MoE model with experts offloaded to CPU, you can try a GPU
expert cache:

```bash
CPU_MOE=1
MOE_CACHE_MIB=256
```

The cache uses additional VRAM and requires llama-server support for
`--moe-cache-mib`. Leave space for the context cache and other GPU allocations.
Compare `localai suggest --benchmark <model-id>` before and after changing it;
more cache is not always faster. Dense models do not benefit from this setting.
Set either option to `0` to disable it. Run `localai reload` after editing
to apply the configuration. If your runtime is too old,
LocalAI explains how to update it and preserves the working configuration.

## Reasoning / Thinking Models

Reasoning/thinking models (DeepSeek-R1, GLM, Qwen3 thinking mode, gpt-oss,
...) already have their thinking behavior driven by the model's own chat
template; the variables below only need setting to override that default:

```bash
# conf/models.d/thinking-model.conf
REASONING=auto              # on/off/auto
REASONING_BUDGET=0          # token budget; -1 unrestricted, 0 = no thinking
REASONING_FORMAT=deepseek   # none/deepseek/deepseek-legacy
REASONING_PRESERVE=1        # keep the reasoning trace across turns
```

`LOCALAI_REASONING`/`LOCALAI_REASONING_BUDGET`/`LOCALAI_REASONING_FORMAT`/
`LOCALAI_REASONING_PRESERVE` set the same values globally (see the table
above). Some models (e.g. Qwen3) instead toggle thinking mode through their
chat template's own kwargs -- for those, use `EXTRA_ARGS` as shown in
[Per-Model Overrides](#per-model-overrides) instead.

## Multi-GPU

All blank by default, which leaves llama-server on its own defaults (splits
each model across every visible GPU by layer). Set these to change how a
system with more than one GPU is used:

```bash
LOCALAI_SPLIT_MODE=layer localai start    # default: split layers across GPUs
LOCALAI_SPLIT_MODE=tensor localai start   # split tensors/KV cache across GPUs (needs fast interconnect, --flash-attn)
LOCALAI_SPLIT_MODE=none LOCALAI_MAIN_GPU=1 localai start  # pin to one GPU
LOCALAI_TENSOR_SPLIT=3,1 localai start    # give GPU 0 three times GPU 1's share
LOCALAI_DEVICE=CUDA0,CUDA1 localai start  # restrict which GPUs are visible
```

`localai suggest` reports the number of GPUs it detects and reminds you these
variables exist when there's more than one. `tensor` split mode isn't
available for every model architecture (MoE and state-space models fall back
to `layer`); KV cache quantization also only applies in `layer`/`none` mode.
See llama.cpp's own [multi-GPU
docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)
for the full tradeoffs. Override any of these per model the same way as other
tuning variables (see [Per-Model Overrides](#per-model-overrides)).

## Multimodal Models

Keep a vision/audio model in its own folder alongside a projector file named
`mmproj*.gguf`:

```text
~/ai/models/gemma-vision/
|-- gemma-vision.gguf
`-- mmproj-gemma.gguf
```

`localai add` creates this layout for you (LocalAI 1.12.0+, see
[Find and download](#find-and-download-a-model)).

LocalAI detects the projector file and adds `--mmproj` automatically. The
projector file itself is never registered as its own model entry. Flat
top-level models (not in their own folder) need an explicit `MMPROJ=` in a
per-model override instead (see below).

A few related per-model overrides are also available:

```bash
# conf/models.d/vision-model.conf
MMPROJ_URL=https://example.com/mmproj.gguf  # download instead of a local MMPROJ path
MMPROJ_OFFLOAD=1                            # offload the projector to GPU too
IMAGE_MIN_TOKENS=64                         # minimum tokens per image
IMAGE_MAX_TOKENS=1024                       # maximum tokens per image
```

`MMPROJ_URL` is only used when `MMPROJ` isn't already set (explicitly or via
folder auto-detection); `MMPROJ_OFFLOAD` requires one of the two to be set.

## Request size limit


Normal installations need no changes. If an image, audio, or other large
request receives `413 Request Entity Too Large`, you can increase the limit
with llama-swap v266 or newer. Edit `~/ai/conf/localai.conf` (or the `conf`
folder in your custom install location):

```bash
LOCALAI_MAX_REQUEST_BODY_MB=500
```

Then run `localai reload`. This limits the complete request body, including
encoded attachments, for all models; it does not enable new model capabilities.
Larger requests can use more system memory. Set the value to an empty string
(`LOCALAI_MAX_REQUEST_BODY_MB=""`) to restore the upstream default, currently
250 MB. Older llama-swap versions work normally while this setting is blank;
LocalAI explains how to update if you request an unsupported setting.


## Metrics

`LOCALAI_METRICS_ENABLED=1` (default) exposes llama-swap's built-in
`/metrics` endpoint — system and GPU stats in Prometheus format, no
llama-server rebuild or extra flags required:

```bash
curl -s http://127.0.0.1:11435/metrics
```

Setting `LOCALAI_METRICS_ENABLED=0` turns that collection off: the generated
config writes llama-swap's `performance.disabled: true`, so no system or GPU
statistics are gathered (`/metrics` returns HTTP 503 with
`performance monitor not available` in v257). llama-swap
collects these stats by default, so this is the only way to stop them.

If you have [API keys](#api-keys) active, `/metrics` requires the same
`Authorization: Bearer` header as every other endpoint — llama-swap doesn't
carve out an exception for it:

```bash
curl -s http://127.0.0.1:11435/metrics \
  -H "Authorization: Bearer sk-localai-REPLACE_ME"
```

llama-swap accepts Bearer keys, `x-api-key`, and HTTP Basic with the key as
the password. For Prometheus, use `bearer_token` (or `bearer_token_file` to
avoid putting the secret in the scrape config itself):

```yaml
scrape_configs:
  - job_name: localai
    bearer_token: sk-localai-REPLACE_ME
    static_configs:
      - targets: ["127.0.0.1:11435"]
```

llama-swap ships a [ready-made Grafana
dashboard](https://github.com/mostlygeek/llama-swap/blob/main/docs/grafana/example-dashboard.json)
for these metrics.

## Preloading Models

Set `LOCALAI_PRELOAD_MODELS="model-a,model-b"` (comma or space separated
model IDs, as shown by `localai models`) to warm those models on
`localai start`/`restart` instead of paying cold-start latency on the first
request.

## Update or Uninstall

```bash
localai update             # active backend, llama-swap, and helpers
localai update --all       # every installed backend
localai version            # installed component versions
```

Updates preserve the supported installation layout; uninstalling before an
ordinary update is unnecessary.

`localai uninstall` removes runtime, configuration, and log directories while
keeping `~/ai/models`. Add `--remove-models` only if you also want to delete
the downloaded models.


## Commands

Use these examples one at a time for the action you want.

Replace `MODEL_ID` with an exact ID from `localai models`, and `KEY_ID`
with an ID from `localai key list`. Replace file and directory paths with
your own. Backend names are `cpu`, `vulkan`, `rocm`, `openvino`,
`sycl-fp16`, `sycl-fp32`, `cuda`, or `auto`; availability depends on
your hardware and installed dependencies.

### Service

| Action | Example | What happens |
| --- | --- | --- |
| Start | `localai start` | Starts the service |
| Stop | `localai stop` | Stops the service |
| Restart | `localai restart` | Restarts the service |
| Apply model changes | `localai reload` | Rescans models; restarts a running service only when generated configuration changes. A stopped service stays stopped |
| Show status | `localai status` | Shows service and connection information |
| Find problems | `localai doctor` | Checks the engine, GPU, models, disk space, autostart and API |
| Check API health | `localai check` | Checks process, port, and API model list |
| Test chat generation | `localai doctor --chat` | Sends a short request to the first configured chat model and asks reasoning models to answer without thinking. An empty reply fails the check |
| Follow logs | `localai logs` | Follows `~/ai/logs/llama-swap.log`; press Ctrl+C to stop following. Service start/stop events: `journalctl --user -u localai` |
| Autostart | `localai autostart on` | Starts LocalAI at boot and keeps it running after logout; `off` and `status` too |

### Models

| Action | Example | What happens |
| --- | --- | --- |
| Search Hugging Face | `localai search qwen coder` | Lists GGUF repositories by downloads |
| Show or change settings | `localai config MODEL_ID ttl=0` | Shows or edits one model's `models.d` file |
| Keep a model loaded | `localai config MODEL_ID keep_loaded=1` | Stays in memory while others load |
| Remove a model | `localai remove MODEL_ID` | Removes a link, or deletes a download after asking |
| Save suggested settings | `localai suggest --apply MODEL_ID` | Writes the suggestion to the model's settings |
| Compare benchmarks | `localai suggest --history` | Shows saved results |
| Link a local model | `localai add /path/to/MODEL.gguf` | Links a file or folder without copying it |
| Download a model | `localai add ORG/REPO:Q4_K_M` | Downloads GGUF files from Hugging Face with checksum verification; `ORG/REPO` alone lists them |
| List models | `localai models` | Shows IDs, model modes, sizes, and loaded state |
| Get advice for all models | `localai suggest` | Shows hardware and runtime advice |
| Get advice for one model | `localai suggest MODEL_ID` | Limits advice to that model |
| Load one model | `localai load MODEL_ID` | Sends a small request to load it |
| Load all models | `localai load all` | Requests each model in turn; models may replace one another in memory |
| Unload one model | `localai unload MODEL_ID` | Releases that loaded model |
| Unload everything | `localai unload all` | Releases all loaded models |
| Show suggestion help | `localai suggest --help` | Shows advice and benchmark usage |

### Benchmarks

| Action | Example | What happens |
| --- | --- | --- |
| Use default benchmark settings | `localai suggest --benchmark MODEL_ID` | One warm-up, then three measured requests |
| Choose repeats and output limit | `localai suggest --benchmark MODEL_ID --runs 5 --tokens 256` | Measures five requests with up to 256 output tokens each |
| Use automatic mode selection | `localai suggest --benchmark MODEL_ID --type auto` | Reads the configured mode, with filename hints as a fallback |
| Measure chat | `localai suggest --benchmark MODEL_ID --type chat` | Uses chat messages |
| Measure a base model | `localai suggest --benchmark MODEL_ID --type completion` | Uses a plain completion prompt |
| Measure embeddings | `localai suggest --benchmark MODEL_ID --type embedding` | Sends text to the embeddings API |
| Measure reranking | `localai suggest --benchmark MODEL_ID --type reranking` | Scores documents against a query |
| Use your own input | `localai suggest --benchmark MODEL_ID --prompt-file ./prompt.txt` | Reads benchmark text from an existing file |
| Save JSON results | `localai suggest --benchmark MODEL_ID --json > benchmark.json` | Saves measured samples and medians |

You can combine options:

```bash
localai suggest --benchmark MODEL_ID --type completion \
  --runs 3 --tokens 128 --prompt-file ./prompt.txt --json > benchmark.json
```

Supported limits: `--runs` is 1–10 and `--tokens` is 1–4096.
The token limit applies to generated output; embedding and reranking requests
use their own request shapes. Benchmarking loads the selected model and can
unload another model. See [Suggestions and Benchmarks](#suggestions-and-benchmarks)
for interpreting results.

### Browser Dashboard and Model Chat

Without `--open`, UI commands print a URL. Add `--open` to launch the
destination on a Linux graphical desktop.

| Action | Example | What happens |
| --- | --- | --- |
| Print dashboard URL | `localai ui` | Prints the dashboard URL |
| Open dashboard | `localai ui --open` | Launches the dashboard |
| Open chat playground | `localai ui --chat --open` | Opens llama-swap chat |
| Manage models | `localai ui --models --open` | Opens loaded-model management |
| View logs | `localai ui --logs --open` | Opens dashboard logs |
| View performance | `localai ui --performance --open` | Opens live statistics when enabled |
| View hardware | `localai ui --hardware --open` | Opens hardware information |
| Open preferences | `localai ui --settings --open` | Opens dashboard settings |
| View activity | `localai ui --activity --open` | Opens request activity |
| Print one model's chat URL | `localai ui MODEL_ID` | Prints its llama.cpp chat URL |
| Open one model's chat | `localai ui --open MODEL_ID` | Opens its llama.cpp chat interface |
| Show UI help | `localai ui --help` | Lists supported destinations |

Embedding and reranking models use their APIs rather than a model chat page.
Use the models dashboard to manage them.

### Backends and Updates

| Action | Example | What happens |
| --- | --- | --- |
| List installed backends | `localai backend list` | Shows builds, disk size, how CUDA was installed, and the active backend |
| Install without switching | `localai backend install cpu` | Adds the CPU backend while keeping the active one |
| Prepare CUDA | `localai backend install cuda` | Builds CUDA, or downloads the [prebuilt build](#prebuilt-cuda-no-cuda-toolkit) when `LOCALAI_CUDA_BUILD=prebuilt` |
| Switch to CPU | `localai backend use cpu` | Activates CPU and restarts the service |
| Switch to Vulkan | `localai backend use vulkan` | Activates Vulkan, installing it first if needed |
| Switch to CUDA | `localai backend use cuda` | Activates CUDA, installing it first if needed |
| Choose automatically | `localai backend use auto` | Selects a usable backend |
| Show backend help | `localai backend help` | Lists backend commands and supported names |
| Update active backend and components | `localai update` | Updates active llama.cpp, llama-swap, and helpers |
| Update every installed backend | `localai update --all` | Updates every backend without changing which is active |
| Update and leave stopped | `localai update --no-start` | Updates components and leaves the service stopped |
| Update all and leave stopped | `localai update --all --no-start` | Combines both update options |

To use another supported backend, replace the name in
`localai backend install cpu` or `localai backend use cpu`.

### API Keys

Create and rotate commands print a secret once. Save it immediately.
Key changes restart a running service; creating the first active key enables
authentication.

| Action | Example | What happens |
| --- | --- | --- |
| Create a named key | `localai key create desktop` | Creates a key named desktop |
| Create a default key | `localai key create` | Uses the name default |
| List key IDs | `localai key list` | Shows metadata and masked fingerprints |
| Rotate a key | `localai key rotate KEY_ID` | Creates a replacement secret and revokes the old key |
| Revoke a key | `localai key revoke KEY_ID` | Deactivates the selected key |
| Show key help | `localai key help` | Explains key commands and secret handling |

### Help and Versions

| Action | Example | What happens |
| --- | --- | --- |
| Show common commands | `localai help` | Grouped into Models, Server, Connect and System |
| Show all commands | `localai help --all` | Includes every command |
| Pick from a menu | `localai menu` | Numbered tasks and models; needs a terminal |
| Client setup | `localai connect` | API address and curl, Python, OpenCode examples |
| Help for one command | `localai COMMAND --help` | Shows that command's options without running it; `localai help COMMAND` is the same |
| List models for scripts | `localai models --json` | Prints the model list as JSON |
| Recent log lines | `localai logs --no-follow -n 50` | Prints the end of the log and exits |
| Show help using a flag | `localai --help` | Displays the same main help |
| Show installed versions | `localai version` | Shows LocalAI, llama.cpp, and llama-swap versions |

The main help also accepts `localai -h` or simply `localai`.
UI, key, and backend help accept `-h` and `--help` aliases.

### Uninstall

These commands remove installed files. The default keeps downloaded models;
`--remove-models` deletes them too. Read the confirmation before proceeding.

| Action | Example | What happens |
| --- | --- | --- |
| Preview supported options | `localai uninstall --help` | Shows help without uninstalling |
| Uninstall and keep models | `localai uninstall` | Removes service, helpers, configuration, and logs |
| Also delete models | `localai uninstall --remove-models` | Includes the downloaded models directory |
| Select another installation | `localai uninstall --dir "$HOME/my-ai"` | Targets the specified install directory |
| Remove an external llama-swap binary | `localai uninstall --remove-llama-swap` | Also removes a configured llama-swap binary outside the install tree |
| Skip confirmation | `localai uninstall --force` | Removes the default installation without prompting; keeps models |

Options can be combined, for example:
`localai uninstall --dir "$HOME/my-ai" --remove-models`.
---

<div align="center">
  <a href="https://buymeacoffee.com/mirhh">
    <img src="https://raw.githubusercontent.com/hossbit/mirassets/main/images/support.gif" alt="Support the project" width="220">
  </a>
</div>
