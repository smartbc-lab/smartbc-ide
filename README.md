# smartbc-ide

> Lightweight self-hosted IDE in your browser with web terminal and AI coding agents. Fully self-controlled alternative to GitHub Codespaces.

smartbc-ide is a small, opinionated setup built around [wede](https://github.com/vul-os/wede), a single-binary web IDE, and terminal-based AI coding agents such as [opencode](https://opencode.ai). It gives you a browser-accessible development environment that runs on hardware you control, synchronizes through GitHub, and can be reached securely from anywhere with Tailscale or Cloudflare Tunnel.

It is not a hosted service. There is no vendor account required to open your editor, no per-minute compute meter, and no third-party IDE backend holding your workspace. The browser is the client. Your machine is the server. Git is the synchronization layer.

---

## Table of Contents

- [Why smartbc-ide Exists](#why-smartbc-ide-exists)
- [What You Get](#what-you-get)
- [Architecture and Workflow](#architecture-and-workflow)
- [How the Pieces Fit Together](#how-the-pieces-fit-together)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [AI Coding Agents](#ai-coding-agents)
- [Secure Remote Access](#secure-remote-access)
- [Security Model](#security-model)
- [Repository Layout](#repository-layout)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Why Not Just Use Codespaces?](#why-not-just-use-codespaces)
- [Project Status](#project-status)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

---

## Why smartbc-ide Exists

Modern development has quietly become dependent on managed cloud IDEs. GitHub Codespaces is excellent, but it is still someone else's computer:

- **Corporate environments restrict what you can install.** On a locked-down laptop, the browser may be the only development surface available. Native editors, language servers, and agent CLIs are often blocked.
- **Cloud IDEs cost money by the minute.** A full working day in a hosted environment can become a recurring bill, and idle time can be surprisingly expensive.
- **Your workspace lives on a vendor's infrastructure.** Source code, terminals, credentials, extensions, and agent sessions all pass through systems you do not own.
- **Availability is outside your control.** Outages, quota limits, policy changes, and organization-level restrictions can remove your development environment without warning.
- **AI tooling is moving faster than hosted IDE extension ecosystems.** Terminal-based agents are frequently the best option, but they need a real shell, a real filesystem, and the ability to run arbitrary command-line tools.

smartbc-ide takes a different position:

> **The browser should be a thin client. The repository should be the control plane. The developer's own machine should do the work.**

The result is a development environment with:

- **No corporate install requirement.** Open a browser tab and work.
- **Zero recurring IDE or cloud-compute cost.** Use the machine you already own. The only optional costs are network services, tunnel providers, and AI model APIs.
- **Full self-control.** Your editor server, terminal, files, Git history, and agent processes run on your hardware.
- **Freedom to choose tools.** Any CLI that runs in a terminal can run here, including opencode, gptme, aider, compilers, test runners, and language servers.
- **Portable source of truth.** GitHub remains the synchronization and collaboration layer, so moving between machines never requires exporting a proprietary workspace.

This repository is the glue: installation, secure defaults, documentation, and a repeatable workflow around that idea.

---

## What You Get

The current smartbc-ide stack is built on a locally running wede server. The browser UI is served from that process, and the terminal is attached to the same machine.

### Editor and workspace

- Browser-based code editor with syntax highlighting, search, tabs, and a file explorer.
- Workspace folders that can be opened directly from the UI or passed on the command line.
- Command palette, go-to-line, file search, and configurable themes.
- Auto-save, word wrap, tab width, font size, and format-on-save options.
- Markdown preview and a built-in browser preview for web projects.
- Built-in API client for HTTP requests with basic and bearer-token authentication.

### Terminal and tooling

- Full web terminal backed by a real shell on your machine.
- Run any installed CLI: Git, package managers, compilers, test suites, language servers, and AI agents.
- Language server support for diagnostics, hover information, and completion where a compatible server is installed.
- Debug adapter support for languages with an available debugger, such as Go and Python.
- Task runner support through workspace task definitions.
- Formatter integration for tools such as `gofmt`, Prettier, and Black.

### Git

- Source Control view with staging, unstaging, commits, and diffs.
- Branch creation and switching, tags, remotes, and stashes.
- Commit history, file blame, and a visual Git graph.
- Conflict handling and workspace status at a glance.
- Git operations execute on your machine against your real repository.

### Collaboration and sharing

- Password-protected login with session handling.
- Share links and invite tokens with viewer or editor roles.
- Experimental real-time collaborative editing with live cursors and presence.
- Optional tunnel integration for exposing the IDE through a relay.
- Built-in support for running behind Tailscale or Cloudflare Tunnel.

### AI coding agents

- Plug-and-play terminal agents, including opencode, gptme, and aider.
- Bring your own model provider and API keys.
- Agents run on the same machine as the repository, so they can use compilers, tests, linters, and Git directly.
- Every agent action happens in a normal terminal, which keeps the workflow inspectable and interruptible.

### Operational simplicity

- Single static binary for the IDE server.
- No database, Kubernetes cluster, or container runtime required for the basic setup.
- A verification-first installer that checks SHA-256 digests and, when available, sigstore build provenance.
- Local-only binding by default, with deliberate opt-in remote access.
- Configuration stored in a small JSON file with restrictive permissions.

---

## Architecture and Workflow

The design has three lanes: a browser surface at work, GitHub as the synchronization layer, and a home machine that runs the self-hosted environment.

```text
+-------------------------+          +-------------------------+          +-------------------------+
|   COMPANY (BROWSER)     |          |         GITHUB          |          |    HOME (MACBOOK)       |
|                         |          |                         |          |                         |
| [GitHub Codespaces]     |  Commit  | [smartbc-lab/           |   Pull   | [Local Terminal]        |
|   + Web VS Code         | -------> |  smartbc-ide repo]      | -------> |   + wede (Web IDE)      |
|   + opencode (CLI/UI)   |          |                         |          |   + opencode (AI Agent) |
|                         | <------- |                         | <------- |                         |
+-------------------------+  Pull    +-------------------------+  Push    +-------------------------+
                                                                                ^
                                                                                |
                                                                     [Tailscale/Cloudflare]
                                                                     (Secure Remote Access)
```

### The company lane: browser-only work

At the office, or on any managed device where installing software is not an option, the browser is enough. The company lane may use GitHub Codespaces with web VS Code and a browser-based or CLI agent. This lane is intentionally disposable: it can make small fixes, review changes, and commit work to GitHub without requiring wede to be installed on the corporate machine.

The arrow marked **Commit** points from the company browser to GitHub. The **Pull** arrow back means the company browser can also pick up work pushed from home. The browser is a first-class editing surface, not a fallback.

### The GitHub lane: repository as the control plane

GitHub hosts the `smartbc-lab/smartbc-ide` repository and whatever project repositories you work on. It is not the place where builds, agents, or long-running terminals execute. It is the durable synchronization point:

- Commits carry work between machines.
- Branches and pull requests carry review and history.
- GitHub Actions, if used, can provide CI without owning a server.
- The repository remains readable and portable if any one machine disappears.

This is why the workflow does not need a proprietary sync service. Git already solves synchronization, conflict resolution, history, and access control.

### The home lane: self-hosted compute

The home MacBook runs the real environment:

- `wede` serves the browser IDE and web terminal on `127.0.0.1:9090` by default.
- `opencode` (or another agent) runs inside the web terminal, in the repository, with access to the local toolchain.
- The local terminal pulls from GitHub, runs builds and tests, lets agents work, and pushes results back.

The **Pull** arrow into home and the **Push** arrow out of home are the daily sync loop. Heavy work, private code, model calls, and agent execution stay on hardware you control.

### The optional remote-access lane

The vertical arrow is what makes the setup usable away from home. Tailscale or Cloudflare Tunnel provides encrypted, authenticated access to the home machine's local wede server:

- **Tailscale** puts your devices on a private tailnet and can serve the local port over HTTPS without opening a router port.
- **Cloudflare Tunnel** creates an outbound tunnel from the home machine to Cloudflare, avoiding inbound firewall rules.

Remote access is optional. At home, `http://localhost:9090` is all you need. When you are away, the same IDE can be reached through a private URL.

### Why this architecture works

1. **The browser is stateless.** Losing the browser tab does not lose the workspace. Reconnect and continue.
2. **Git is the handoff protocol.** There is no custom sync daemon and no vendor-specific workspace format.
3. **Compute is where the code is.** Agents and compilers run next to the files, not in a remote sandbox with a different toolchain.
4. **Each lane can fail independently.** If the home machine is offline, the company browser can still commit through Codespaces. If corporate policy blocks tunnel access, the home lane still works locally.
5. **The expensive parts are already yours.** The laptop, the network, and the repository replace per-minute cloud IDE compute.

---

## How the Pieces Fit Together

### wede

`wede` is the self-hosted IDE server. It is a single static binary that serves the web UI, exposes the file system and terminal APIs, handles authentication, and manages workspaces. It binds to loopback by default, which is why the remote-access layer is important: the server is not meant to be exposed directly to the public internet without protection.

### opencode

`opencode` is a terminal-based AI coding agent. It runs inside the wede terminal, reads the repository, proposes and applies changes, and can use the local shell and test suite. Because it is a normal CLI process, it is visible, interruptible, and replaceable. You are not locked into a proprietary in-editor agent.

### GitHub

GitHub provides the remote repository, history, issues, pull requests, and CI. The installer and source code for this setup live in `smartbc-lab/smartbc-ide`; wede itself is distributed from `vul-os/wede`.

### Tailscale or Cloudflare

These are transport and identity layers, not application layers. They make the home-hosted IDE reachable from a browser without requiring a public IP or a manually managed TLS certificate. They are interchangeable; pick the one that fits your network.

---

## Quick Start

### Prerequisites

- A machine you control: Linux, macOS, or Windows with a supported shell.
- A modern browser: Chrome, Firefox, Safari, or Edge.
- Git, for cloning and synchronizing repositories.
- Optional: Python, Node.js, Go, or other toolchains used by your projects and agents.
- Optional: Tailscale or Cloudflare Tunnel for remote access.

The primary tested paths are Linux and macOS. The installer also recognizes Windows shells such as Git Bash, MSYS, and Cygwin when the corresponding release asset exists.

### 1. Install wede

The recommended installer is the verification-first script in this repository:

```bash
curl -fsSL https://raw.githubusercontent.com/smartbc-lab/smartbc-ide/main/install.sh | bash
```

The installer:

- resolves the latest release of `vul-os/wede`,
- refuses plaintext, non-loopback release origins,
- downloads the platform-specific binary,
- downloads the release's `checksums.txt`,
- compares the exact SHA-256 digest before installing,
- verifies sigstore build provenance when the `gh` CLI is available,
- installs the binary to `~/.local/bin` by default,
- creates `~/.config/wede/wede.config.json` with a random 24-character password and restrictive permissions.

If the manifest is missing, empty, malformed, or does not vouch for the exact asset name, the installer aborts. There is no "skip verification" path.

If `~/.local/bin` is not on your `PATH`, add it:

```bash
# Bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Zsh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

### 2. Start the IDE

Open a project folder and start the server:

```bash
cd ~/code/my-project
wede .
```

Then open:

```text
http://localhost:9090
```

Sign in with the password printed by the installer. If you no longer have it, read `~/.config/wede/wede.config.json`.

If you do not pass a folder, wede starts without a workspace and you can use **Open a Folder** in the UI.

To use a different port:

```bash
wede -port 9091 .
```

The short form works too:

```bash
wede -p 9091 .
```

Flags must come before the folder argument, because wede uses Go's standard flag parsing.

### 3. Verify the basic workflow

Inside the web terminal:

```bash
git status
git pull
npm test        # or pytest, go test, cargo test, make test, etc.
```

Open the Source Control view, make a small change, stage it, write a commit message, and commit. Push when you are ready.

### Alternative: use the bundled Linux binary

This repository includes `wede-linux-amd64` for convenience on x86-64 Linux:

```bash
git clone https://github.com/smartbc-lab/smartbc-ide.git
cd smartbc-ide
chmod +x wede-linux-amd64
./wede-linux-amd64 .
```

Open `http://localhost:9090` and use the password in `~/.config/wede/wede.config.json`. For macOS, ARM, Windows, and the latest fixes, use the installer or the upstream release.

### macOS notes

See [`docs/setup-macos.md`](docs/setup-macos.md) for the short macOS walkthrough. The upstream wede installer is also available:

```bash
curl -fsSL https://raw.githubusercontent.com/vul-os/wede/main/install.sh | bash
```

---

## Configuration

wede reads its main configuration from:

```text
~/.config/wede/wede.config.json
```

A minimal configuration looks like this:

```json
{
  "password": "replace-with-a-long-random-password",
  "port": "9090"
}
```

The installer creates this file with mode `600` and a random password. Keep those permissions. If the file is readable by other users, they can log in to your IDE.

### Configuration options

| Option | Type | Description |
| --- | --- | --- |
| `password` | string | Password for the web login. Use a long random value. |
| `port` | string | HTTP port for the IDE server. Defaults to `9090`. |

### Command-line options

| Flag | Description |
| --- | --- |
| `-p <port>` | Shorthand for overriding the port. |
| `-port <port>` | Override the configured port. |
| `-version` | Print the wede version and exit. |

Examples:

```bash
wede -version
wede -p 8080 .
wede -port 9091 ~/code/project
```

### State and workspace data

wede keeps per-user state in your home directory, separate from your repositories. Workspace-specific metadata can live under a `.wede/` directory in the project. Task definitions, for example, may be stored in a workspace task file rather than in the repository root.

Do not commit secrets, tokens, or machine-specific state to a shared repository. Keep credentials in your shell environment or a local secret store.

### Installer environment variables

The installer supports overrides for mirrors and version pinning:

| Variable | Purpose |
| --- | --- |
| `WEDE_REPO` | Repository in `owner/name` form. Defaults to `vul-os/wede`. |
| `WEDE_VERSION` | Pin a specific release tag, for example `v0.3.0`. |
| `WEDE_INSTALL_BASE_URL` | Override the release base URL. HTTPS is required except for loopback test origins. |
| `WEDE_INSTALL_DIR` | Override the install directory. Defaults to `~/.local/bin` on Unix-like systems. |

Example:

```bash
WEDE_VERSION=v0.3.0 WEDE_INSTALL_DIR="$HOME/bin" bash install.sh
```

---

## AI Coding Agents

The web terminal is the integration point. Any agent that runs as a CLI can run inside wede, using the same repository, the same environment variables, and the same toolchain as your own commands.

### opencode

Install opencode on the home machine:

```bash
curl -fsSL https://opencode.ai/install | bash
```

Or, if you prefer a Node.js installation:

```bash
npm install -g opencode-ai
```

Start it inside the wede terminal from the project root:

```bash
cd ~/code/my-project
opencode
```

Configure your model provider according to the opencode documentation. Keep API keys in your shell environment or a local configuration file outside the repository.

### gptme

```bash
python -m pip install gptme
gptme
```

### aider

```bash
python -m pip install aider-chat
aider
```

### A practical agent loop

1. Open a terminal in wede and start the agent in the repository root.
2. Describe the task precisely: the desired behavior, constraints, relevant tests, and what must not change.
3. Let the agent inspect files, propose changes, and run commands.
4. Review every change in the Source Control view and the terminal.
5. Run the test suite yourself.
6. Commit only the changes you understand and want to keep.

Agents are powerful because they can execute commands. Treat them like a capable collaborator with shell access, not like a trusted service:

- Review diffs before committing.
- Do not paste production secrets into prompts.
- Use scoped tokens for GitHub and model providers.
- Run untrusted code in a container or a separate user account when appropriate.
- Keep backups and use branches for risky work.

### Why terminal agents fit this architecture

- They run on the same machine as the files, so they can compile and test immediately.
- They are not tied to a specific editor extension API.
- They are inspectable: you can see the command, interrupt it, and run it yourself.
- They are replaceable: switching agents does not require switching IDEs or losing your environment.

---

## Secure Remote Access

wede listens on loopback by default. Do not expose the port directly to the public internet. Use one of the following layers instead.

### Option A: Tailscale

Tailscale creates a private mesh network between your devices. Install Tailscale on the home machine and on the device you will use remotely, then sign both into the same tailnet.

On the home machine:

```bash
tailscale up
tailscale serve --bg 9090
tailscale serve status
```

Tailscale serves the local wede port over HTTPS on your tailnet. Open the URL shown by `tailscale serve status` from another device on the tailnet.

To stop serving:

```bash
tailscale serve reset
```

### Option B: Cloudflare Tunnel

Cloudflare Tunnel creates an outbound connection from your machine, so you do not need to open an inbound firewall port.

Quick ephemeral tunnel:

```bash
cloudflared tunnel --url http://localhost:9090
```

For a persistent hostname, create a named tunnel in the Cloudflare dashboard or with `cloudflared tunnel create`, route a hostname to it, and run the tunnel as a service. Add Cloudflare Access policies if the IDE should be limited to specific identities.

### Option C: SSH port forwarding

If you already reach the home machine over SSH, forward the port:

```bash
ssh -L 9090:localhost:9090 user@home-machine
```

Then open `http://localhost:9090` on the remote device. The traffic travels inside the SSH connection.

### Remote-access checklist

- Keep the wede password strong and unique.
- Prefer identity-aware access such as Tailscale or Cloudflare Access over a bare public hostname.
- Do not port-forward `9090` from your router.
- Keep the host machine's operating system and wede release updated.
- Remove unused invite links and tokens.
- Use HTTPS for any access that crosses an untrusted network.
- Remember that an open editor tab is equivalent to shell access. Treat it accordingly.

---

## Security Model

smartbc-ide is designed around local ownership and fail-closed installation, not around hiding the fact that an IDE is a powerful remote shell.

### Installer integrity

The installer in this repository is deliberately strict:

- It refuses plaintext, non-loopback release origins, because downloading both the binary and its checksum over the same unauthenticated channel proves nothing.
- It requires a SHA-256 tool. A machine that cannot hash cannot verify.
- It aborts if `checksums.txt` is missing, empty, HTML, or malformed.
- It matches asset names exactly instead of using a substring or regex match.
- It compares lowercase-normalized digests and deletes the download on mismatch.
- It optionally verifies sigstore build provenance with `gh attestation verify`.
- It never falls back to an unverified install.

### Authentication and authorization

- Login is password-based, with session handling and lockout protection.
- Share links and invite tokens can be scoped to viewer or editor roles.
- Collaboration is explicitly marked experimental in the current wede build.
- Workspace trust and access controls are part of the UI, but they are not a substitute for host-level security.

### Host security

The IDE process can read files, run commands, and access environment variables available to its user. That is the point of a development environment, and it is also the primary risk.

Recommendations:

1. Run wede as a normal user, not as root.
2. Keep the host patched and the wede binary current.
3. Use full-disk encryption on the home machine.
4. Protect API keys and Git credentials with the operating system's keychain or a secret manager.
5. Back up repositories and important local state.
6. Use separate user accounts or containers for untrusted projects and untrusted agent runs.
7. Review the security posture of any tunnel or relay service you enable.

### What stays local

The editor, terminal, file access, language servers, and agent processes run on your machine. Code leaves that machine only through paths you choose, such as Git pushes, package registry requests, model API calls, or a remote-access tunnel. Git repositories hosted on GitHub are, of course, stored on GitHub.

---

## Repository Layout

```text
smartbc-ide/
├── README.md              This document.
├── install.sh             Verification-first wede installer.
├── wede-linux-amd64       Convenience binary for x86-64 Linux.
├── docs/
│   └── setup-macos.md     macOS setup walkthrough.
└── scripts/               Reserved for verification and automation helpers.
```

Related upstream projects:

- wede: <https://github.com/vul-os/wede>
- opencode: <https://opencode.ai>
- this repository: <https://github.com/smartbc-lab/smartbc-ide>

---

## Troubleshooting

### `wede: command not found`

The binary was probably installed to `~/.local/bin`, which is not on your `PATH`. Add it as shown in the Quick Start, or call the binary by its full path.

### The port is already in use

Start on another port and open the matching URL:

```bash
wede -p 9091 .
```

Then visit `http://localhost:9091`.

### I forgot the admin password

Read the configuration file:

```bash
cat ~/.config/wede/wede.config.json
```

If you change the password, restart wede. Keep the file mode at `600`.

### The browser keeps asking me to log in

Check that you are using the same host and scheme consistently. Cookies are scoped to an origin; switching between `localhost`, a tailnet hostname, and an IP address can look like different sites. Clear stale cookies for the old origin if necessary.

### The installer aborts during verification

That is intentional. Read the error. Common causes are a missing release asset, a malformed or missing checksum manifest, a proxy returning an HTML page, or an actual digest mismatch. Do not work around verification by installing an unverified download.

### Tailscale shows the machine but the IDE does not load

Confirm that wede is running, then check the serve configuration:

```bash
tailscale serve status
curl -I http://localhost:9090
```

Restart the serve command if the target port changed.

### A language server or agent is not found in the web terminal

The web terminal starts a shell on the same machine. Tools must be installed for that user and available on the shell's `PATH`. Install the tool, verify it in a normal terminal, then restart wede or open a new terminal tab.

### Git says the folder is not a repository

Initialize one or clone an existing project:

```bash
git init
git add .
git commit -m "Initial commit"
```

Or clone the repository you intend to work on, then start wede inside it.

### The home machine sleeps or goes offline

Remote access depends on the host being reachable. Adjust power settings if the machine should stay available, or accept that the company browser lane is the fallback while the home machine is offline.

### I need to run wede on a different bind address

The current configuration focuses on loopback operation followed by a secure tunnel. Prefer Tailscale, Cloudflare Tunnel, or SSH forwarding rather than binding the IDE directly to a public interface.

---

## FAQ

### Is this VS Code in the browser?

No. wede is its own lightweight browser IDE. It provides the essentials: an editor, file explorer, terminal, Git integration, language tooling, and a workspace model. It is not a full VS Code extension host.

### Is smartbc-ide a drop-in replacement for GitHub Codespaces?

For many self-hosted workflows, yes: browser editing, a terminal, Git, and AI agents all work. It does not provide managed infrastructure, automatic dev containers, or GitHub's hosted compute. You are responsible for the machine, updates, backups, and uptime.

### Does my code leave my machine?

wede itself does not send your workspace to a third-party IDE service. Your code can still leave through services you choose: Git pushes to GitHub, package managers, model providers, or an optional tunnel. Review those choices as you would in any development setup.

### Does it work offline?

The local editor and terminal work offline. Git synchronization, package installation, and cloud-hosted model APIs require network access.

### Can multiple people use one instance?

Yes. wede supports authentication, invite links, viewer and editor roles, and experimental real-time collaboration. For team use, put the instance behind an identity-aware access layer rather than exposing it publicly.

### Can I use a different AI agent?

Yes. Any CLI agent that can run in a terminal is fair game. The workflow is intentionally agent-agnostic.

### Why keep GitHub if the goal is self-control?

GitHub is a synchronization and collaboration layer, not the compute layer. It provides history, reviews, and CI, and it keeps the workflow portable. If GitHub is unavailable or unwanted, point the same Git workflow at another remote.

### Can I run this on a server instead of a MacBook?

Yes, as long as the server has the toolchain you need and you secure access to it. The architecture is about ownership, not about a specific laptop.

### Is the collaboration feature production-ready?

Treat it as experimental. Use it for pairing and small teams, keep backups, and do not rely on it as the only copy of important work.

---

## Why Not Just Use Codespaces?

| Concern | smartbc-ide | GitHub Codespaces | Local VS Code |
| --- | --- | --- | --- |
| Where compute runs | Your machine | GitHub's cloud | Your machine |
| Browser access | Yes, via wede | Yes | No, unless additionally configured |
| Install required on client | No, just a browser | No, just a browser | Yes |
| Per-minute IDE cost | No | Yes | No |
| Data and workspace control | High | Limited to vendor terms | High |
| Terminal AI agents | Full local shell | Available, subject to environment | Full local shell |
| Managed infrastructure | No | Yes | No |
| Remote access | Tailscale, Cloudflare, or SSH | Built in | Requires separate setup |
| Vendor lock-in | Low | Higher | Low |

Codespaces is still the better choice when you need managed, ephemeral, organization-controlled compute with no home machine involved. smartbc-ide is the better choice when ownership, cost, unrestricted tooling, and browser-only access matter more than managed convenience.

---

## Project Status

smartbc-ide is an early-stage scaffold. The installer and the self-hosted workflow are usable, while some features in the underlying wede build, especially real-time collaboration, are marked experimental upstream.

Expect the following:

- The installer is intentionally conservative and may abort on unusual release or network conditions.
- Feature availability depends on the wede release you install.
- Interfaces, configuration details, and documentation will evolve.
- Pin a known-good version for important environments and test upgrades before relying on them.

Reasonable next steps for the project include stronger verification tooling, service-unit examples, container-based development, and curated agent presets. Those are directions, not commitments.

---

## Contributing

Contributions that improve the self-hosted workflow are welcome:

- Reproduce installation problems and include the full installer output.
- Improve the macOS, Linux, and Windows setup documentation.
- Add practical agent recipes with clear safety notes.
- Test remote-access paths with Tailscale, Cloudflare Tunnel, and SSH.
- Report unclear or unsafe defaults.

Please keep the project's core constraint intact: the browser should remain a thin client, and the user should remain in control of the compute and the data.

---

## Acknowledgements

This setup stands on excellent open-source and independent tools:

- [wede](https://github.com/vul-os/wede) for the single-binary self-hosted IDE.
- [opencode](https://opencode.ai) for terminal-based AI coding agents.
- [gptme](https://github.com/gptme/gptme) and [aider](https://aider.chat) for additional agent workflows.
- CodeMirror and xterm.js for the editor and terminal foundations.
- [Tailscale](https://tailscale.com) and [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) for secure remote access.
- GitHub for the repository, collaboration, and CI layer.

The goal is not to rebuild every cloud service. The goal is to make the browser a window into a development environment that is genuinely yours.
