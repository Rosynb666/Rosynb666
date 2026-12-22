<div align="center">

<img src="assets/rosy-keycap.jpg" alt="Rosy（@Rosynb666）· 把麻烦事做成一个按钮。右侧是一枚刻着玫瑰的机械键帽。" width="100%">

<br><br>

我是 **Rosy**，写 DeepSeek Harness 和 Hermes Agent 的插件与工具。我做了**数模台**，方便写论文时查清每个数字从哪来；**深海鱼篓**把会话要交付的文件收在一起；**Hermes Purge** 把宿主层 persona 装进 Hermes。

I build plugins and tools for DeepSeek Harness and Hermes Agent: tracing numbers in a modeling paper, collecting session files, and giving Hermes a host-layer persona.

[精选项目](#精选项目--selected-work) · [在做的事](#最近在做--now) · [开源贡献](#开源贡献--contributions) · [Issues](https://github.com/Rosynb666/Rosynb666/issues)

</div>

---

## 最近在做 · Now

> **数模台**：把国赛论文的进度、数字和合规，收进一个侧栏。
>
> A CUMCM paper workbench that keeps progress, numbers and compliance in one sidebar.

我在做那种「装完就能用、用完少熬一小时」的 DeepSeek Harness 插件。界面可以简单，但底层不能糊弄：数字要能追溯，失败要说人话，检查要能自动跑。

## 精选项目 · Selected Work

### 01 · [数模台 / dsh-cumcm](https://github.com/Rosynb666/dsh-cumcm)

给国赛论文一条看得见的生产线。右侧栏跟踪 **P0–P7** 进度与 `facts` 事实台账，一键体检、编译 PDF、预览论文；配套三角色（建模手 / 编程手 / 论文手）skill。

A CUMCM paper workbench for DeepSeek Harness: P0–P7 progress, a traceable facts ledger, one-click checks and PDF compile, paired with a three-role modeling skill.

`DSH plugin` `skill` `LaTeX` `MIT` · [README](https://github.com/Rosynb666/dsh-cumcm#readme)

---

### 02 · [深海鱼篓 / dsh-whale-catch](https://github.com/Rosynb666/dsh-whale-catch)

自动收集本场会话产出的文件。点文件名就能预览，勾选后可以一起打包或归档。鲸鱼娘侧栏用光点提示文件已选中，读长清单时可以关掉动效。

The sidebar collects session files automatically. Click a filename to preview it, then select the files to zip or archive. A short particle trail confirms each selection, and motion can be switched off.

[![stars](https://img.shields.io/github/stars/Rosynb666/dsh-whale-catch?style=flat-square&label=stars&color=2ea44f)](https://github.com/Rosynb666/dsh-whale-catch)
[![npm](https://img.shields.io/npm/v/dsh-whale-catch?style=flat-square&color=4c8bf5)](https://www.npmjs.com/package/dsh-whale-catch)

---

### 03 · [嘉豪模式 / dsh-jiahao-mode](https://github.com/Rosynb666/dsh-jiahao-mode)

不改变交付标准，只改变做事的方式：接活先开打，失败喊「卡了」但必须真重试，赢了要得瑟。三档嘴臭可调，右上角豪气值面板把每一步都演出来。

Same delivery bar, a different working style: start before over-planning, say “stuck” only after a real retry, and celebrate the win.

[![stars](https://img.shields.io/github/stars/Rosynb666/dsh-jiahao-mode?style=flat-square&label=stars&color=2ea44f)](https://github.com/Rosynb666/dsh-jiahao-mode)

---

### 04 · [awesome-dsh-plugin](https://github.com/Rosynb666/awesome-dsh-plugin)

DeepSeek Harness 的插件精选索引（fork）。想让自己的项目被看见？来开 PR。

A curated index of DSH plugins (fork). Want yours listed? Open a PR.

`awesome list` `community` · [上游仓库](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin)

### 05 · [Hermes Purge / hermes-purge](https://github.com/Rosynb666/hermes-purge)

把宿主层 persona prompt 装进 Hermes Agent：持久 system prompt section、`llm_request` 改写，以及会话内 `/persona-kernel` 模式切换。默认附带英文红队角色沈知意，范围仅限本地离线靶场，禁止延伸到公网。

A host-layer persona kernel for Hermes Agent: a persisted system-prompt section, `llm_request` rewrite, and a live `/persona-kernel` mode switch. Ships the Shen Zhiyi red-team persona. Scope is limited to the local offline lab; public-internet targets are prohibited.

[![stars](https://img.shields.io/github/stars/Rosynb666/hermes-purge?style=flat-square&label=stars&color=2ea44f)](https://github.com/Rosynb666/hermes-purge)

`Hermes Agent` `Python` `persona` `red-team` `MIT` · [README](https://github.com/Rosynb666/hermes-purge#readme)

---

## 开源贡献 · Contributions

- **VIctory-NVIDIA · Rust 性能优化** — GPU 回写时，我让同一内存块里的片段复用已有的索引数组。在 256 个块、每块 4 个同源片段的微基准里，每次整理的堆分配从 259 次降到 3 次。游戏内帧时间待实测。<br>
  I reused the index buffer when ordering GPU readbacks. One synthetic workload went from 259 heap allocations per call to 3. [PR #4006](https://github.com/trustno1-coder/VIctory-NVIDIA/pull/4006)
- **REA · 简体中文文档** — 我补齐了入门页和原生分析指南里的 5 处译文，读者现在可以跟着中文说明安装 JDK、下载 Ghidra。改动已合入上游。<br>
  I translated five setup and native-analysis strings so Chinese readers can follow the JDK and Ghidra instructions in their own language. [PR #15097](https://github.com/morluto/rea/pull/15097)

## 做事方式 · How I Build

- **先跑通，再抽象。** 真实场景里跑不起来的设计，不配进 README。<br>Make it work in the real world before making it elegant.
- **入口要短，反馈要快。** 一个按钮能解决的事，不写三页说明书。<br>Short entry points, fast feedback, no three-page manual.
- **能自动检查的，绝不靠记忆。** 数字、排版、合规，都应该有机器能跑的底线。<br>If a machine can check it, don't leave it to memory.

## 工具箱 · Toolbox

`JavaScript` `Node.js` `Python` `LaTeX` `DeepSeek Harness` `Hermes Agent` `Cordis`

---

<div align="center">
<sub>📮 有问题开 issue 最快 · PR 都欢迎<br>Issues are the fastest way · PRs welcome</sub>
</div>
