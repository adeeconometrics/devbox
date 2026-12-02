# devbox

Ansible playbook and thin CLI for provisioning a developer workspace in a VM, so each project gets a modular, reproducible environment — including an isolated agent session with its dependencies already installed.

## Why

Setting up a project today means rebuilding a machine: install the right runtime versions, the right database, the right CLI tools, then hope nothing leaks between projects. Running an agent in that environment is worse — it inherits your host, sees your credentials, and can touch every other project you own.

devbox fixes both with one idea: **a project declares what it needs, devbox builds a throwaway VM that has exactly that.** The agent runs inside that VM, not on your host.

## Principles

1. **Configurable workspace.** Capabilities are modules, not a monolith. A project picks the modules it needs and nothing else.
2. **Simple UX.** Two files and one command: a manifest in the repo, one `devbox up`. No daemon, no long-lived state.
3. **Minimal setup.** Start from a stock VM image. Install only what the manifest asks for. Destroy the VM to reset.

## How it works

Two layers:

- **Modules** — Ansible roles, one per capability: a language runtime, a database, a CLI tool, an agent runtime. Each is versioned and independent.
- **Profiles** — a project's `.devbox.yml` selects base image, modules, and setup commands.

`devbox up` creates a fresh VM from the base image, applies only the selected modules, runs the project's setup commands, and mounts the repo. `devbox agent` opens the agent inside that VM. `devbox down` destroys it.

Isolation is per-project: one VM per workspace, no shared home directory, no host credentials unless the manifest explicitly requests them.

Adding a module is adding a role. No core changes required.

## Baseline role

`roles/devbox` is the first module. It always installs git, openssh, curl, and neovim, and can optionally add semgrep, CodeQL, and opencode.

```sh
ansible-playbook playbooks/site.yml -i localhost, -c local

# with optional modules
ansible-playbook playbooks/site.yml -i localhost, -c local \
  -e devbox_install_semgrep=true \
  -e devbox_install_codeql=true \
  -e devbox_install_opencode=true
```

| Variable | Default | Purpose |
| --- | --- | --- |
| `devbox_install_semgrep` | `false` | Semgrep in an isolated virtualenv |
| `devbox_install_codeql` | `false` | CodeQL CLI bundle (x86_64 only) |
| `devbox_install_opencode` | `false` | opencode via npm |

Run `ansible-lint` and `semgrep scan --config auto` locally, or let CI do both.

## Agent sessions

An agent session runs inside the project VM with the same filesystem, tools, and secrets the project itself uses. The repo is mounted read-write; the rest of the host is not visible. Agent configuration is a module, so the same manifest works across agents.

## Non-goals

- Managing host machines directly (always a VM or disposable target).
- Replacing Docker or devcontainers for projects that already use them.
- A hosted service or shared state between workspaces.

