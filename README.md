<p align="center">
  <a href="https://keikaku.ai"><img src="https://keikaku.ai/assets/logo.png" alt="Keikaku" width="96" /></a>
</p>

<h1 align="center">Keikaku</h1>

<p align="center">
  <strong>Plan, build and ship software with a team of AI agents — on models you run yourself.</strong>
</p>

<p align="center">
  <a href="https://keikaku.ai">Website</a> ·
  <a href="https://app.keikaku.ai">Keikaku Cloud</a> ·
  <a href="https://keikaku.ai/docs">Docs</a> ·
  <a href="https://keikaku.ai/pricing">Pricing</a> ·
  <a href="https://github.com/keikaku-ai/keikaku/issues">Issues</a>
</p>

---

Describe what you want. Keikaku turns it into **outcomes** and **tasks**, and hands the
tasks to **agents** that write the code, build it, test it, review it and fix it — then
push it to your repo or open a pull request.

Agents run **open-weights models on your own hardware** (a built-in llama.cpp engine — no
Ollama, nothing else to install), so your code and prompts never have to leave your
machine. Keikaku runs **fully air-gapped** if you need it to.

## What you get

- **From idea to tasks.** A chat assistant interviews you, writes the definition, and turns
  it into outcomes; a planner breaks each outcome into tasks with dependencies.
- **A chat that runs your project.** Plan, design the architecture, manage tasks, and check
  your infrastructure ("can this Cloudflare token deploy a Worker?") with only the secrets
  you tick for that chat. Every change is a card you apply. → [Chat assistant](https://keikaku.ai/docs/assistant)
- **Software lifecycle, built in.** Definition → Architecture → Implementation → DevOps →
  Automated testing — every phase optional. Export the architecture as a C4 model.
- **Agents that check their own work.** Every task builds, runs the project's real tests,
  boots the app and checks it renders, and goes through review before it's delivered.
- **Your hardware, measured.** Each agent self-tests the models that fit its GPU and picks
  the best one for coding, testing, UI, planning, chat and images. → [Model self-test](https://keikaku.ai/docs/model-self-test)
- **Many machines, one fleet.** Rank the models you accept for each kind of work; Keikaku
  gives every task to the best-placed free machine. → [Allocation](https://keikaku.ai/docs/allocation)
- **Schedules.** Keep the GPU free while you use your computer — let agents work at night.
- **Images too.** Logos, app icons and site art from an open-weights image model, on the
  same GPU. One click makes one the project logo, or commits it to your repo and wires it in.
  → [Images](https://keikaku.ai/docs/images)
- **Multi-repo projects, secrets, design imports, pull requests, previews** — and an MCP
  server so your own AI tools can drive Keikaku: every chat action is an MCP tool too.

## Two ways to run it

| | Keikaku Cloud | Self-hosted |
| --- | --- | --- |
| Control plane | Hosted at [app.keikaku.ai](https://app.keikaku.ai) | One Docker container on your server |
| Agents | On your machines | On your machines |
| Your code | Stays on your machines | Stays on your machines |
| Air-gapped | — | ✅ |
| Get started | [Sign up](https://app.keikaku.ai) | [`server/`](#self-host-the-server) below |

## Run an agent

An agent is a small program on a machine with (ideally) a GPU. It connects out to Keikaku,
picks up tasks, and runs them on a local model.

**The easy way:** in Keikaku go to **Agents → New agent**. It shows a one-paste command for
your machine — Docker (NVIDIA, AMD/Intel or CPU) or a native install for macOS and Windows.

**With Docker Compose:**

```bash
cd agent
cp .env.example .env        # paste AGENT_TOKEN from Agents → New agent
docker compose up -d                                  # NVIDIA GPU
# docker compose -f docker-compose.cpu.yml up -d      # no GPU
```

**Native (no Docker):**

```bash
# macOS / Linux
curl -fsSL https://keikaku.ai/install/agent.sh | sh -s -- --server https://api.keikaku.ai --token <AGENT_TOKEN>
```

```powershell
# Windows (PowerShell)
& ([scriptblock]::Create((irm https://keikaku.ai/install/agent.ps1))) -Server https://api.keikaku.ai -Token <AGENT_TOKEN>
```

Then open the agent in Keikaku and click **Start self-test**: it measures your hardware,
downloads the models that fit, and picks the best one for each kind of work.
→ [Agents on Linux](https://keikaku.ai/docs/agent-linux) · [Windows](https://keikaku.ai/docs/agent-windows) · [Native install](https://keikaku.ai/docs/agent-native) · [GPU access](https://keikaku.ai/docs/gpu-access)

## Self-host the server

```bash
cd server
cp .env.example .env        # set a long random JWT_SECRET
docker compose up -d
```

Open **https://localhost:9143** (self-signed certificate on first run). If you left
`ADMIN_PASSWORD` blank, the generated one is in the logs:

```bash
docker compose logs server | grep "generated password"
```

Your data lives in the `keikaku_data` volume (SQLite) — back it up.
→ [Self-hosted server guide](https://keikaku.ai/docs/self-hosted-server)

## Images

| Image | What it is |
| --- | --- |
| [`ghcr.io/keikaku-ai/server`](https://github.com/orgs/keikaku-ai/packages/container/package/server) | Self-hosted Keikaku: API, web app and database in one container |
| [`ghcr.io/keikaku-ai/agent`](https://github.com/orgs/keikaku-ai/packages/container/package/agent) | The agent, with its engine built in. Tags: `nvidia`, `amd` (AMD/Intel on Linux), `cpu` |

Agents update themselves in place (**Update now** on the agent's page), so you rarely need
to pull a new image. Models live in the `keikaku-models` volume and survive updates.

## Help and feedback

- 📖 [Documentation](https://keikaku.ai/docs)
- 🐛 [Open an issue](https://github.com/keikaku-ai/keikaku/issues)
- 🌐 [keikaku.ai](https://keikaku.ai)

The Keikaku source code is not public; this repository holds the public deployment files
and documentation.
