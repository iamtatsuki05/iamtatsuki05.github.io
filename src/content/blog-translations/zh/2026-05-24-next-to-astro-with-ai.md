---
title: 我几乎把从 Next.js 迁移到 Astro 的工作都交给了 AI
summary: 记录我把这个网站从 Next.js 迁移到 Astro 的过程，从实现到验证基本都交给了 Codex。
headerAlt: 显示代码的屏幕
legacyAnchors:
  '开始': '前言'
  '我怎么让-codex-做': '我是怎么向-codex-提要求的'
  'reviewer-捡到的东西': 'reviewer-发现的问题'
  '数字': '迁移前后的数字'
  '结束': '结语'
  '先取-baseline': '先建立-baseline'
---

## 前言

我把这个网站从 Next.js 迁移到了 Astro。

目前站里只有博客、链接页、公开作品列表、语言切换和深色模式，本质上几乎就是一个静态网站。但之前却背着 Next.js 的 App Router、静态导出、图片优化以及 Cloudflare Pages 的整套配置，相对站点规模来说有点大材小用。虽然一直运行正常，但总觉得背负的机制太多了。

这次我没有自己一点点重写，而是几乎全部交给了 Codex。从代码实现、迁移前后的指标测量、测试、修复报错到处理 reviewer 的反馈，整条链路都打包交了出去。标题写着“几乎都交给了 AI”，但实际上我承担的角色，是把不能破坏的条件逐条讲清楚，并推动它把所有检查都跑通。

## 我想改变什么

这个网站的绝大多数页面在构建时就确定了，既没有登录功能，也几乎不需要服务端动态拼装页面。界面虽然用到了 React 组件，但完全没必要让整个页面在浏览器里一直跑客户端 JavaScript。既然如此，换成更贴合静态网站思路的架构会轻松得多。

用 Astro 的话，页面直接放在 `src/pages/**` 下，公共布局也由 Astro 接管。整体输出为静态 HTML，只有像点击交互这类确实需要在浏览器端运行的 React 组件，才作为独立模块嵌入页面。Astro 把这种模式叫作 island，正好契合这个网站的需求。

不过，迁移框架不只是把界面画得一样就行。URL、SEO、OGP、sitemap、RSS、Cloudflare Pages 配置、无障碍访问、语言切换和主题切换这些容易漏掉的细节，全都得原样保住。

## 我是怎么向 Codex 提要求的

我没有只丢给 Codex 一句“帮我迁到 Astro”，而是一开始就把下面这些条件一起提了出来：

- 保持现有的视觉样式、URL、SEO、无障碍支持以及 Cloudflare Pages 的部署路径不变
- 对比迁移前后的构建时间、产物大小和 Lighthouse 分数
- 跑通 lint、类型检查、Vitest、E2E 测试以及 preview 环境的实际验证
- 最后交给另一个只读、不改代码的 reviewer 单独检查 diff

把迁移工作交给 AI 时，只说实现思路往往让人不放心。页面看起来都能打开，背后却可能藏着 sitemap 内容出错、OGP meta 标签缺失、或者 Cloudflare 缓存头还指着旧路径之类的问题。所以比起细抠实现步骤，我先把验收标准定死了。

## 先建立 baseline

正式动工前，我先让 Codex 测了一遍 Next.js 版本的现状，作为后续对比的基准线（baseline）。测量范围包括 `bun run build` 耗时、产物大小、主要 HTML 文件体积、lint、Vitest、Playwright E2E 测试，以及 Lighthouse 的移动端和桌面端结果。

这一步听起来平平无奇，回头看却可能是最有价值的一环。迁移是在替换一个本来就能正常运行的系统，没有基准参照的话，根本说不清改完到底是变好了、悄悄弄坏了哪里，还是碰巧能跑。最后看到构建时间和产物体积明显改善，很庆幸一开始先留了这份基线数据。

## 实际改变了什么

Next.js App Router 下的 `src/app/**` 全部移除，换成了 Astro 的 `src/pages/**`。公共布局迁到 `BaseLayout.astro`，原有的 React 组件只在需要交互的地方保留为 Astro island。UI 组件本身尽量原封不动，真正替换的是和框架对接的边界层。

`next/link`、`next/image` 和 `next/navigation` 改成了轻量的本地封装。原本用来切换主题的 `next-themes`，以及把 URL 查询参数当作状态管理的库 `nuqs` 也一起移除，只保留这个网站实际需要的少量本地实现。同时，RSS、sitemap、robots、metadata、OGP 和 JSON-LD 全部改为由 Astro 生成，Cloudflare Pages 的工作流也切到了 Astro 构建配置。

单看每一项都很朴素，但把对旧框架的依赖一条条剥离出来的过程，核心就是这些替换工作。

## 卡住的地方

最让人卡壳的是 hydration，也就是把浏览器端 JavaScript 绑定到静态 HTML 上、让交互生效的过程。在 Next.js 里直接作为客户端组件就能跑的模块，到了 Astro 里如果不显式加上像 `client:load` 这样在页面加载时激活的指令，就不会响应操作。结果第一次跑 E2E 测试就直接挂了。

暴露出来的全都是粗看页面很难发现的细节问题：

- 英文页面里语言切换按钮的激活状态不对
- 主题切换按钮停留在占位状态
- Publications 页面的筛选功能没有响应
- 从英文页点进博客详情页时，日期还是按日语格式显示

Codex 对着 E2E 报错日志逐一排查：把当前 pathname 从 Astro 传进 Header、把 theme provider 挪进 Header island 内部，并给 Publications 页面本身加上 hydration。排查思路和人手动修没什么两样，差别在于循环速度极快，读日志、提假设、改代码、重跑测试这一套动作它能一直稳稳推进。

## reviewer 发现的问题

等整站基本跑通后，我又让一个独立的只读 reviewer 审了一遍 diff，果然抓出几处遗漏：sitemap 里还留着实际上并不存在的 publication 详情页 URL，博客文章少了 `article:published_time` 这类 OGP meta 信息，Cloudflare 的 headers 配置也还写着 `/_next/static/*`，没有改成 Astro 的 `/_astro/*`。

这些问题光靠点几下页面很难察觉，表面上页面正常显示、链接也能跳转，但 SEO 和部署细节其实已经坏掉了。

拿到反馈后，Codex 修复了 sitemap、文章 meta、缓存头和 base path 的处理，最后还直接打开构建生成的 HTML 确认 meta 标签确实输出到位。AI 自己审自己写的代码，很容易带着同一套盲区漏看；多加一个独立视角，能抓出来的问题类型完全不同，这步 review 很值。

## 迁移前后的数字

最终，以下所有验证全部通过：

- TypeScript
- lint
- Vitest: 42 files / 152 tests
- Chromium E2E: 50 tests
- Storybook build
- Astro build
- Playwright visual smoke 测试

迁移前后的构建时间和产物大小对比如下：

| 项目 | Next.js | Astro |
| --- | ---: | ---: |
| build time | 26.74s | 3.41s |
| static output | 11M | 5.5M |
| framework cache/output | `.next` 184M | `.astro` 12K |

构建时间降到了原来的八分之一，静态产物体积也直接减半。

Lighthouse 测试结果方面，桌面端所有受测路由都有提升，移动端绝大多数路由也变好了。只有博客详情页的性能分从 `72` 降了 1 分到 `71`，但衡量页面主要内容渲染耗时的 LCP 从 `11040ms` 降到了 `8836ms`，衡量页面因主线程繁忙而无法响应输入总时长的 TBT 也从 `65ms` 降到了 `28ms`。对这个体量的个人网站来说，这个结果已经很满意了。

## 结语

这次迁移让我体会很深的一点是，交给 AI 的范围越大，验收条件就越要写清楚。只说一句“迁到 Astro”，大概也能做到页面正常显示；但要把 URL、SEO、部署配置、性能、E2E 测试和 review 全都守住，一开始把条件白纸黑字定下来非常关键。

整个过程中，人这边最核心的工作其实是定好“什么绝对不能坏”，代码本身我几乎没怎么写。对个人网站这个规模来说，只要构建和测试环境健全，由 AI 主导框架迁移完全可行。反过来说，如果人自己心里没有明确的完成标准，最后多半只会得到一个“看起来能跑”的迁移结果。

下次再做类似迁移时，我会先把 SEO metadata 和 sitemap URL 的快照测试补上再动工。这次正是靠 reviewer 才兜住了这两块，以后希望从一开始就用自动化测试守住。
