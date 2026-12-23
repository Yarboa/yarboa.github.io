---
layout: post
title:  "A Local LangChain Model with RamaLama and Podman Quadlets"
categories: ai ramalama podman
---

## Learning LangChain with a Local Model

While learning LangChain, I didn't want to pay for API usage to experiment with
an LLM. I don't have a Mac M2 or newer, so I tried running a model on the
integrated GPU in my ThinkPad. I used **RamaLama** to serve Gemma 3 locally, then
connected LangChain through its familiar `ChatOpenAI` integration.

Running a model locally keeps prompts on my own machine, avoids sending every
experiment to a hosted API, and lets me explore without per-request costs. With
RamaLama, I can use the same OpenAI-compatible API style that many LangChain
examples already use, while taking advantage of local hardware acceleration.

## Serve Gemma 3 with RamaLama

The model reference uses RamaLama's `hf://` transport to fetch a GGUF file from
Hugging Face. This Gemma repository is public and ungated, so it does not need
login. For a gated model, first request access on Hugging Face, then authenticate
RamaLama with a read token. With the Hugging Face CLI (`hf`) installed, select
Hugging Face as the transport and pass the token; do not add `hf://` as a
positional argument:

```bash
export RAMALAMA_TRANSPORT=huggingface
ramalama login --token "$HF_TOKEN"
```

GGUF is a model file format used by `llama.cpp` runtimes. The `Q4_K_M` suffix
identifies a quantized version of Gemma: it uses lower-precision weights to
reduce storage and memory needs, with some trade-off in model quality. RamaLama
downloads the file on first use and reuses the local copy for later runs.

On my Fedora system with Intel Arc graphics, I used the Vulkan backend and a
quantized GGUF model:

```bash
ramalama serve \
  --backend vulkan \
  --ctx-size 2048 \
  --host 127.0.0.1 \
  --port 8080 \
  hf://ggml-org/gemma-3-4b-it-GGUF/gemma-3-4b-it-Q4_K_M.gguf
```

RamaLama exposes an OpenAI-compatible endpoint at
`http://127.0.0.1:8080/v1`. In Python, LangChain can connect with
`ChatOpenAI`—no custom model adapter is needed:

First, ask the running server which model ID it advertises:

```bash
curl -fsS http://127.0.0.1:8080/v1/models | jq .
```

Use the `id` value from that response for `model`:

```python
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="<id returned by /v1/models>",
    base_url="http://127.0.0.1:8080/v1",
    api_key="local",
)

response = model.invoke("Explain LangChain in one sentence.")
print(response.content)
```

The API key value is required by the client but is not used to authenticate to
this local server.

### A note about context size

`--ctx-size 2048` sets the model's context window to 2,048 tokens—the input and
conversation history it can consider while generating a response. A smaller
context can reduce memory use, which is useful on a local machine, but leaves
less room for long prompts or chat history.

## Keep it running with a Quadlet

Starting a model manually is convenient for a quick test. For a service I want
to manage with systemd, RamaLama can generate a Podman Quadlet. The
`--generate=quadlet:~/.config/containers/systemd/` option tells RamaLama to
write the Quadlet definition into the directory where the rootless user's
systemd manager looks for container units. It prepares the unit without
starting the model, so you can review or adjust it before enabling the service.

```bash
mkdir -p \
  ~/.config/containers/systemd \
  ~/.local/state/ramalama

ramalama serve \
  --name gemma-3-4b \
  --backend vulkan \
  --ctx-size 2048 \
  --host 127.0.0.1 \
  --port 8080 \
  --generate=quadlet:~/.config/containers/systemd/ \
  hf://ggml-org/gemma-3-4b-it-GGUF/gemma-3-4b-it-Q4_K_M.gguf
```

This creates a `gemma-3-4b.container` Quadlet file (and any required companion
files). Quadlets are declarative Podman unit files: systemd reads them and
generates a corresponding `.service` unit. That means the model can be managed
with familiar `systemctl --user` commands and configured to restart if it exits.

The generator supplies the container settings for your model and machine. You
can add a health check and restart policy to the generated
`~/.config/containers/systemd/gemma-3-4b.container` file. Keep its generated
image, volume, device, port, and command settings; add or adjust the relevant
lines in the `[Container]` and `[Service]` sections:

```ini
[Container]
# Keep the generated Image, Volume, Device, PublishPort, and Exec lines.
HealthCmd=curl -sf http://127.0.0.1:8080/health || exit 1
HealthInterval=30s
HealthTimeout=5s
HealthRetries=3
HealthStartPeriod=60s
HealthOnFailure=kill
LogDriver=k8s-file
LogOpt=path=%h/.local/state/ramalama/gemma-3-4b.log
LogOpt=max-size=50mb

[Service]
Restart=always
RestartSec=5
```

Podman runs `HealthCmd` inside the container, so the check uses the model's
container-side port (`8080`), not a different host-side mapped port. It probes
the `/health` endpoint every 30 seconds and allows time for the model to load.
After repeated failed probes, `HealthOnFailure=kill` stops the unhealthy
container; systemd's `Restart=always` then brings the service back, waiting five
seconds first. If you only want systemd to restart after a failure rather than
after any stop, use `Restart=on-failure`.

Reload the user systemd configuration and start the generated service:

```bash
systemctl --user daemon-reload
systemctl --user start gemma-3-4b.service
```

Check that the systemd service is active, then query RamaLama's health endpoint
from the host:

```bash
systemctl --user is-active gemma-3-4b.service
curl -fsS http://127.0.0.1:8080/health | jq .
curl -fsS http://127.0.0.1:8080/v1/models | jq .
```

The first command should print `active`; the `curl` command succeeds when the
commands print the health status and the model IDs advertised by the server as
formatted JSON. Install `jq` if it is not already available. To inspect service state and recent logs, use
`systemctl --user status gemma-3-4b.service` and
`journalctl --user -u gemma-3-4b.service`.

For the model server's container output, use `podman logs -f gemma-3-4b`.
Systemd's journal is useful for service lifecycle messages, while Podman's
`k8s-file` log driver writes the container output to the file configured by
`LogOpt`. In this example, `%h` expands to the user's home directory, and
`max-size=50mb` limits the log file size:

```bash
tail -f ~/.local/state/ramalama/gemma-3-4b.log
```

## Further Reading

- [RamaLama `serve` documentation](https://github.com/containers/ramalama/blob/main/docs/ramalama-serve.1.md)
- [Podman Quadlet documentation](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
- [LangChain `ChatOpenAI` integration](https://docs.langchain.com/oss/python/integrations/chat/openai/)

This gave me a practical way to learn LangChain against a real model locally,
then keep that model available as a systemd-managed service.

---

[![HitCount](https://hits.dwyl.com/yarboa/yarboagithubio/local-llm-ramalama-quadlet.svg?style=flat&show=unique)](http://hits.dwyl.com/yarboa/yarboagithubio/local-llm-ramalama-quadlet)
