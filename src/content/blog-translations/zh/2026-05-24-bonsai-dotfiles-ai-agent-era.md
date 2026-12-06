---
title: AI Agent 时代的盆栽 dotfiles
summary: 这篇文章讲述我如何把 Nix、mise、chezmoi 和 AI Agent 配置收进 dotfiles，并像照料盆栽一样维护变化很快的开发环境。
headerAlt: 盆栽植物
legacyAnchors:
  'agent-是交给-ai-的前提': '把交给-ai-的前提集中到-agent'
  '用-mise-追变化快的部分': '用-mise-跟上快速的变化'
  '用-nix-决定要对齐的部分': '确定用-nix-统一哪些部分'
---

## 前言

我很喜欢 dotfiles，也就是放在用户主目录下、用来配置各类工具的一组文件。

与其说是喜欢，不如说它成了让我放不下心的存在。以前只要有 Shell 的快捷别名（alias）和文本编辑器 Neovim 的配置就够用了。但这阵子随着电脑越添越多，平时还要接触 Linux 环境，一边换着用不同的 AI Agent，一边追着更新 CLI 工具，每台机器上装了什么就开始慢慢出现偏差。

这种变化也直接反映在 `dotfiles` 仓库最近的 commit 里。2026-04-25 那次提交中，我迁移到了用来部署和管理主目录配置文件的 chezmoi，并把以声明式方式描述软件包和环境的 Nix 相关配置理顺了一遍。此后，除了继续调整 Nix 和负责开发工具版本管理的 mise，我也一直在折腾 AI Agent 的配置、整理工作流程的 skill、衡量其质量的 eval，以及在执行前后自动介入的 hook。

在多台电脑和多个 agent 之间来回切换的过程中，我越来越觉得 dotfiles 已经是支撑日常工作的基础设施，只要不持续打理就会很快变乱。这篇文章就把最近一直在做的这些维护工作，比作照料盆栽来聊一聊。

## 问题设定

我平时会在多个环境之间来回切换。除了主力 macOS，还有 Linux 的 CLI 环境，研究和课程的工作目录也各自独立。日常使用的 AI Agent 也有不少，包括 `codex`、`claude-code`、`copilot`、`cursor-agent`、`devin`、`hermes` 和 `opencode`。工具越多，就越容易出现明明在做同一件事、底层前提却不一样的情况。

图省事的话，直接在每台电脑、每个工具里就地修改也能跑起来，但这种做法很快就会失控。时间一长，既记不清哪台机器装了什么、哪个 agent 正在读哪份 prompt，以为更新好的工具在另一台机器上也还是旧版本。

如果只有人自己用，靠记忆还能补上一点差异；一旦把任务交给 AI Agent，agent 的输出会强烈受限于它当场能读到的配置和文件。环境一跑偏，交回来的结果也会跟着跑偏。

因此，我最近把 dotfiles 整理成了三条主线：

- 操作系统和机器之间的差异，尽量用声明式包管理工具 Nix 来吸收
- AI Agent 的 prompt、skill 和 hook 统一收进 `.agent` 目录
- 更新频繁的 CLI 工具交给版本管理工具 mise 来管

单看每一条都很平常，但三件事凑齐之后，换到另一台机器也能在同样的前提下开工。

## 确定用 Nix 统一哪些部分

现在的 dotfiles 分成了面向 macOS 的 `full` 和面向 Linux 的 `cli` 两种 profile。`full` 整合了通过 Nix 管理 macOS 系统设置和应用的 nix-darwin，以及管理用户级工具和配置的 Home Manager，涵盖 GUI 应用、macOS 的 `defaults` 系统设置、配置文件、mise 和 Neovim。`cli` 则是以命令行工具为主的轻量配置，适合在 Ubuntu 等 Linux 环境中使用。

强行让 macOS 和 Linux 保持完全一致，在 GUI 应用和系统特有设置上肯定会很别扭，但命令行里的操作手感还是尽量统一比较好。只要 Shell `zsh`、版本控制 `git`、高速搜索 `rg`、工具管理 `mise`、Python 包管理 `uv` 和编辑器 Neovim 保持一致，切到另一台机器时的违和感就会少很多。

因此，用于汇总 Nix 配置和依赖的 `flake.nix` 同时覆盖了四个平台：macOS 的 `aarch64-darwin`、`x86_64-darwin`，以及 Linux 的 `aarch64-linux`、`x86_64-linux`。macOS 上同时使用 nix-darwin 和 Home Manager，Linux 上则单独使用 Home Manager。

与此同时，Nix 和 chezmoi 的分工也很明确。像 `zsh` 和 Neovim 这样希望用声明式配置固定下来的部分放在 Nix 这边；终端配置、bash 启动文件、`mise` 配置和本地配置模板这类自然放在主目录里的文件，则交给 chezmoi。有了这个边界，每次想改配置时就不太会纠结该往哪边写。

对我来说，Nix 用来放那些需要在所有环境里始终保持一致的东西。如果连还在反复试错的配置也塞进 Nix，每次改动都会觉得流程太重。

## 把交给 AI 的前提集中到 `.agent`

所有与 AI CLI agent 相关的文件都集中在 `dotfiles/.agent/` 下。里面包括给所有 agent 共用的说明文件 `AGENTS.md`、各 agent 单独配置所在的 `apps/`、任务前后自动执行的通用 `hooks/`、供 Codex 兼容 agent 和 skill 评估工具 Waza 使用的 `skills/`，以及用来验证各个 skill 行为的 `evals/`。

使用 AI Agent 时，大家往往更关注模型能力或 prompt 怎么写。这些当然重要，但用久了会发现，真正拉开差距的常常是更不起眼的细节：某个 agent 已经加上了最新注意事项，另一个却还在读旧版；某台电脑装了必需的 skill，另一台却没有；如果不同工具的 hook 行为不一致，哪怕提的是同样的需求，留下的日志和校验结果也会不一样。

在人看来只是微小的差别，对 agent 来说却是能读到的前提本身变了，前提一变，产出的结果也会跟着变。

于是我不再把 prompt 和 skill 直接放进各个工具的配置目录，而是以 dotfiles 为唯一来源。通过 `dotfiles/.agent/sync.sh` 调用 `scripts/setup_agent_files.sh`，在各个工具的配置目录里创建指向实际文件的符号链接（symlink）。这样无论在哪台电脑上用哪个 agent，读到的都是同一份 prompt 和 skill。既然把 AI Agent 当作开发环境的一部分，交给它的前提同样应该纳入版本管理。

## 用 mise 跟上快速的变化

agent 周边的 CLI 工具更新节奏太快，所以我把 mise 和 Nix、`.agent` 搭配起来用。`codex`、`claude-code`、`opencode`、`cursor-agent`、`devin` 这类工具只要放着不管一阵子，情况就已经变了。交给系统包管理器跟不上节奏，每次手动重装又很容易忘记更新。

因此，我把开发工具和 AI CLI 的版本管理都交给了 mise。配置文件 `config/mise/config.toml` 里除了 `bun`、`node`、`go`、`python`、`uv`、`rust`、`chezmoi` 等常规开发工具，也列出了各种 AI CLI，包括 `codex`、`claude-code`、`opencode`、`npm:@github/copilot`、`npm:openclaw`、通过 `pipx` 安装的 Hermes Agent，以及 `http:devin` 和 `http:cursor-agent`。

统一交给 mise 后，每个工具跟踪哪个版本线都能清楚地留在配置文件里。再配合 chezmoi 模板 `home/.chezmoitemplates/mise-config.toml` 保持内容一致，就能和部署到主目录里的实际配置一一对应。

更新任务也按用途做了拆分：`mise run nix-update` 更新 Nix 管理的工具，`mise run mise-update` 更新 mise 管理的工具，`mise run package-update` 则把两边一起更新。像升级到 `node@22` 这样需要切换主版本线时，我会先手动修改 `config/mise/config.toml`。

我觉得这样对待更新的节奏刚刚好。完全不更新很快就会过时，盲目跟着升级又容易把昨天还能正常工作的环境搞坏。把版本写进 mise 配置文件，至少每次变动都能通过 diff 看得清清楚楚。

## 作为盆栽的 dotfiles

说到底，我觉得 dotfiles 很像盆栽。盆栽定型之后，还是要不时剪掉长长的枝条、换换盆，一点点持续打理。

如果只顾着往里加新工具，环境很快就会变得拥挤。所以我会把不再使用的 GUI 应用从软件包清单里删掉，把能从 macOS 包管理器 Homebrew 迁到 Nix 的东西逐步迁过去。改了 agent 的 prompt 就顺手跑一遍同步和测试；引入外部 skill 时，则先在 `upstreams.json` 里记下来源和固定的 commit，看过内容确认没问题再更新。

最近我也陆陆续续做了不少这类小修整：把 Nix 这边的用户名解析改成动态获取，修好了 nix-darwin 的 primary user 配置，从受管应用列表里移除了 Discord、Cinebench 和 Bitwarden，还把 agent 日志记录和 local wiki 的使用规范写进了文档。

单独看每一项都很不起眼，但这些小整理日积月累下来，开发环境就会一点点贴合当下真实的工作方式。

## 结语

交给 AI Agent 的活越多，人亲手写的代码可能会变少，但把底层环境收拾妥当这件事反而变得更重要了。

具体来说，Agent 读取的 prompt 放在哪里、skill 停在哪个版本、hook 换到另一台电脑能不能照常生效，以及 CLI 工具的更新粒度、回退方式和 Nix、mise、chezmoi 之间的职责划分，都会直接影响结果。这些地方如果含糊不清，AI 帮忙干活的可复现性也会跟着变差；反过来，只要把这些理顺，AI Agent 就能成为趁手又稳定的工具。

现在的 dotfiles 对我而言，就是把跨多台电脑的 Nix 软件包配置、mise 工具链、chezmoi 配置文件，以及 AI Agent 的 prompt、skill、hook 和 eval 集中在一起打理的地方。隔一阵子回头看看，去掉不再合身的旧配置，补上新需要的东西，这种平平常常的维护，我打算一直坚持下去。
