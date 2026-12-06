---
title: Bonsai Dotfiles for the AI Agent Era
summary: How I tend a fast-changing development environment like a bonsai while pulling Nix, mise, chezmoi, and AI agent settings into my dotfiles.
headerAlt: A potted plant
legacyAnchors:
  'agent-is-the-assumption-given-to-ai': 'collecting-the-ai-facing-assumptions-in-agent'
  'problem-setting': 'the-problem'
---

## Introduction

I like dotfiles, the configuration files for various tools stored in a user's home directory.

More accurately, I can no longer leave them alone. In the past, shell aliases (short command shortcuts) and a config for the Neovim text editor were enough. Lately, though, adding more PCs, working in Linux environments, switching AI agents, and tracking CLI tool updates have caused what is installed on each machine to drift apart.

That shift shows up directly in recent commits to my `dotfiles` repository. On 2026-04-25, I migrated to chezmoi (a tool that deploys and manages home-directory config files) and reorganized my Nix setup (which declares packages and environments reproducibly). Since then, alongside Nix and mise (a version manager for development tools), I have kept adjusting AI agent settings, skills (reusable workflow instructions), evals that measure their quality, and hooks that run before and after agent actions.

Moving back and forth across multiple PCs and multiple agents turned dotfiles into daily infrastructure that gets messy quickly if I stop tending it. Here is how I maintain that setup, treated like a bonsai.

## The problem

I regularly move between several environments: my main macOS machine, Linux CLI environments, and separate working directories for research and classes. I also use multiple AI agents, including `codex`, `claude-code`, `copilot`, `cursor-agent`, `devin`, `hermes`, and `opencode`. As tools accumulate, I end up doing what feels like the same task under different assumptions.

The simplest fix is to patch each PC and each tool on the spot, which works only briefly. Soon you lose track of what is installed where and which prompt each agent reads, while a tool you thought you updated remains outdated on another machine.

When only a human uses an environment, memory can bridge small gaps. Once work goes to an AI agent, its output depends heavily on the settings and files available right there. When the environment drifts, the results drift with it.

To keep things aligned, I organize my dotfiles around three pillars:

- Absorb OS and machine differences where possible with Nix, a declarative package manager
- Gather AI agent prompts, skills, and hooks inside `.agent`
- Manage fast-moving CLI tools with mise, a version manager

Each piece is ordinary on its own, but together they let me start from the same assumptions when I move to another machine.

## Deciding what Nix should align

My dotfiles split profiles into `full` for macOS and `cli` for Linux. `full` combines nix-darwin (which manages macOS system settings and apps through Nix) and Home Manager (which manages user-level tools and configs) to cover GUI apps, macOS `defaults` system settings, config files, mise, and Neovim. `cli` is a CLI-focused profile tailored for Linux environments such as Ubuntu.

Trying to make macOS and Linux identical breaks down around GUI apps and OS-specific settings, yet keeping the CLI experience consistent goes a long way. Having `zsh` as the shell, `git` for version control, `rg` for fast search, `mise` for tool management, `uv` for Python packages, and Neovim aligned cuts most of the friction when switching machines.

Accordingly, `flake.nix` (which groups Nix configurations and dependencies) targets four platforms: `aarch64-darwin` and `x86_64-darwin` for macOS, and `aarch64-linux` and `x86_64-linux` for Linux. macOS uses nix-darwin together with Home Manager, while Linux uses Home Manager alone.

I also keep a clear boundary between Nix and chezmoi. Anything I want fixed declaratively, such as `zsh` and Neovim, lives in Nix. Files that belong naturally in the home directory, such as terminal configs, bash startup files, `mise` settings, and local config templates, stay in chezmoi. That split makes it clear where a change belongs.

For me, Nix holds things that should land the same way on every machine. Putting experimental settings into Nix makes every small tweak feel heavier than it needs to be.

## Collecting the AI-facing assumptions in `.agent`

All AI CLI agent files live under `dotfiles/.agent/`: `AGENTS.md` (the shared instruction file read by every agent), `apps/` for per-agent settings, `hooks/` for shared scripts run before and after tasks, `skills/` for Codex-compatible agents and Waza (a skill evaluation tool), and `evals/` for testing each skill's behavior.

When working with AI agents, attention usually goes to model quality or prompt wording. Those matter, yet repeated use reveals differences in much more mundane places. One agent has recent notes while another still reads an older prompt, or one PC has a required skill that another lacks. If hooks behave differently across tools, the same request leaves different logs and verification records behind.

What looks like a minor gap to a person is a completely different set of readable assumptions to an agent, and different assumptions lead to different results.

Instead of placing prompts and skills directly inside each tool's config directory, I treat dotfiles as the source of truth. `dotfiles/.agent/sync.sh` calls `scripts/setup_agent_files.sh` to create symlinks (symbolic links pointing to the real files) inside each tool's config directory. Every agent on every PC then reads the exact same prompt and skill files. If AI agents are part of the development environment, the assumptions handed to them belong under version control as well.

## Tracking fast changes with mise

CLI tools around AI agents update rapidly, so I pair Nix and `.agent` with mise. Tools like `codex`, `claude-code`, `opencode`, `cursor-agent`, and `devin` change quickly if left untouched. They move too fast for an OS package manager, and installing them manually makes updates easy to forget.

I delegate version management for both development tools and AI CLIs to mise. `config/mise/config.toml` lists core tools such as `bun`, `node`, `go`, `python`, `uv`, `rust`, and `chezmoi`, alongside AI CLIs including `codex`, `claude-code`, `opencode`, `npm:@github/copilot`, `npm:openclaw`, Hermes Agent installed via `pipx`, `http:devin`, and `http:cursor-agent`.

Using mise records which release line each tool follows in a single config file. Keeping it in sync with the chezmoi template `home/.chezmoitemplates/mise-config.toml` links it directly to the active configuration deployed in the home directory.

Update tasks are split by scope: `mise run nix-update` updates Nix-managed tools, `mise run mise-update` updates mise-managed tools, and `mise run package-update` updates both together. When moving to a new major version line such as `node@22`, I edit `config/mise/config.toml` explicitly first.

That cadence feels sustainable. Stop updating and tools go stale quickly; update blindly and yesterday's working setup breaks. Recording versions in mise at least lets me inspect every change as a diff.

## Dotfiles as bonsai

In the end, dotfiles resemble a bonsai. Even after a bonsai takes shape, you keep trimming overgrown branches, repotting it, and making small adjustments.

Only adding new tools crowds an environment fast. I remove unused GUI apps from the package list and move what I can from Homebrew (the macOS package manager) to Nix. Whenever I edit an agent prompt, I verify sync and tests. When bringing in an external skill, I record its source and pinned commit in `upstreams.json` and review the contents before updating.

Recent maintenance followed the same pattern: resolving the Nix username dynamically, fixing the nix-darwin primary user setting, dropping Discord, Cinebench, and Bitwarden from managed apps, and writing down rules for agent logging and local wiki use.

Each tweak is small on its own, yet together they keep the environment aligned with how I actually work today.

## Closing

As more work shifts to AI agents, humans may write less code directly, while maintaining the environment underneath becomes more important.

Specifically, what matters is where agents read their prompts, which version of a skill is active, and whether hooks behave consistently across machines, along with how CLI tools are updated or rolled back and how Nix, mise, and chezmoi divide responsibilities. When those details stay vague, the reproducibility of AI-assisted work becomes vague too. When they are in order, AI agents become dependable tools.

For me, dotfiles are now where I maintain Nix packages across multiple PCs, mise tools, chezmoi configs, and AI agent prompts, skills, hooks, and evals in one place. Reviewing them now and then, removing what no longer fits, and adding what has become necessary is the kind of ordinary upkeep I plan to keep doing.
