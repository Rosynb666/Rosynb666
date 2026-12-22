<div align="center">

<img src="assets/rosy-keycap.jpg" alt="Rosy（@Rosynb666）· 把麻烦事做成一个按钮。右侧是一枚刻着玫瑰的机械键帽。" width="100%">

<br><br>

<p>
  <a href="https://github.com/Rosynb666?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/DeepSeek%20Harness-Plugin%20Author-b86b77?style=flat-square&labelColor=2c1a20"></a>
  <a href="https://github.com/Rosynb666/hermes-purge"><img alt="Hermes Agent" src="https://img.shields.io/badge/Hermes%20Agent-Host%20Plugins-8f4a58?style=flat-square&labelColor=2c1a20"></a>
  <a href="https://github.com/Rosynb666/dsh-whale-catch"><img alt="Whale Catch Stars" src="https://img.shields.io/github/stars/Rosynb666/dsh-whale-catch?style=flat-square&label=Whale%20Catch%20★&color=b86b77&labelColor=2c1a20"></a>
  <a href="https://github.com/Rosynb666/Rosynb666/issues"><img alt="Issues" src="https://img.shields.io/badge/Say%20Hi-Open%20an%20Issue-c48b9f?style=flat-square&labelColor=2c1a20"></a>
</p>

<p>
  我是 <strong>Rosy</strong>，专注为 <strong>DeepSeek Harness</strong> 与 <strong>Hermes Agent</strong> 打造开箱即用的插件与工具。<br>
  做<strong>数模台</strong>让论文里的每个数字有据可查，做<strong>深海鱼篓</strong>一键收拢会话交付物，做 <strong>Hermes Purge</strong> 把宿主层 persona 装进 Hermes。
</p>

<p>
  <sub>I build plugins and tools for <strong>DeepSeek Harness</strong> and <strong>Hermes Agent</strong> — tracing numbers in modeling papers, collecting session deliverables, and injecting host-layer personas into Hermes.</sub>
</p>

<p>
  <a href="#最近在做--now">最近在做</a> ·
  <a href="#精选项目--selected-work">精选项目</a> ·
  <a href="#开源贡献--contributions">开源贡献</a> ·
  <a href="#做事方式--how-i-build">做事方式</a> ·
  <a href="#工具箱--toolbox">工具箱</a>
</p>

</div>

---

## 最近在做 · Now

> **「装完就能用、用完少熬一小时」** —— 界面可以简单，但底层不能糊弄：数字要能追溯，失败要说人话，检查要能自动跑。

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>📐 数模台 · <code>dsh-cumcm</code></strong><br>
      把国赛论文的进度、事实台账与合规检查，收进一个侧栏。<br>
      <sub>A CUMCM paper workbench keeping progress, traceable facts, and compliance in one sidebar.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>🧬 Hermes Purge · <code>hermes-purge</code></strong> <sup><code>NEW</code></sup><br>
      无需 Fork，在宿主提示词装配层与 <code>llm_request</code> 层为 Hermes Agent 注入持久化 persona 内核。<br>
      <sub>A zero-dependency host-layer persona kernel for Hermes Agent with live mode switching.</sub>
    </td>
  </tr>
</table>

---

## 精选项目 · Selected Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · <a href="https://github.com/Rosynb666/hermes-purge">Hermes Purge</a> <code>NEW</code></h3>
      <p>
        <a href="https://github.com/Rosynb666/hermes-purge"><img alt="stars" src="https://img.shields.io/github/stars/Rosynb666/hermes-purge?style=flat-square&label=stars&color=b86b77&labelColor=2c1a20"></a>
        <img alt="Python" src="https://img.shields.io/badge/Python-Zero%20Deps-8f4a58?style=flat-square&labelColor=2c1a20">
        <img alt="MIT" src="https://img.shields.io/badge/License-MIT-6e5a63?style=flat-square&labelColor=2c1a20">
      </p>
      <p>把宿主层 persona prompt 装进 Hermes Agent：持久 system prompt section、<code>llm_request</code> 改写与会话内 <code>/persona-kernel</code> 热切换。默认附带英文红队角色沈知意，范围仅限本地离线靶场。</p>
      <p><sub>Host-layer persona kernel for Hermes Agent: persisted section, multi-provider <code>llm_request</code> rewrite, and live <code>/persona-kernel</code> switch. Local offline lab scope only.</sub></p>
      <p><code>Hermes Agent</code> <code>Python</code> <code>Persona</code> <code>Red-Team</code> · <a href="https://github.com/Rosynb666/hermes-purge#readme">README →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>02 · <a href="https://github.com/Rosynb666/dsh-whale-catch">深海鱼篓 / Whale Catch</a></h3>
      <p>
        <a href="https://github.com/Rosynb666/dsh-whale-catch"><img alt="stars" src="https://img.shields.io/github/stars/Rosynb666/dsh-whale-catch?style=flat-square&label=stars&color=b86b77&labelColor=2c1a20"></a>
        <a href="https://www.npmjs.com/package/dsh-whale-catch"><img alt="npm" src="https://img.shields.io/npm/v/dsh-whale-catch?style=flat-square&color=8f4a58&labelColor=2c1a20"></a>
      </p>
      <p>给 DeepSeek Harness 的零登记交付物篮子：自动收集本场会话产出文件，点文件名即可预览与查看行内差异，勾选后一键打包 zip 或归档，支持关闭动效。</p>
      <p><sub>Zero-registration deliverable basket for DSH: auto-collects session files with instant preview, inline diffs, and one-click zip/archive.</sub></p>
      <p><code>DSH Plugin</code> <code>JavaScript</code> <code>npm</code> · <a href="https://github.com/Rosynb666/dsh-whale-catch#readme">README →</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · <a href="https://github.com/Rosynb666/dsh-cumcm">数模台 / dsh-cumcm</a></h3>
      <p>
        <a href="https://github.com/Rosynb666/dsh-cumcm"><img alt="stars" src="https://img.shields.io/github/stars/Rosynb666/dsh-cumcm?style=flat-square&label=stars&color=b86b77&labelColor=2c1a20"></a>
        <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-CUMCM-8f4a58?style=flat-square&labelColor=2c1a20">
        <img alt="MIT" src="https://img.shields.io/badge/License-MIT-6e5a63?style=flat-square&labelColor=2c1a20">
      </p>
      <p>给国赛论文一条看得见的生产线：右侧栏跟踪 <strong>P0–P7</strong> 全流程进度与 <code>facts</code> 事实台账，一键体检、编译 PDF、预览论文；配套三角色（建模手 / 编程手 / 论文手）skill。</p>
      <p><sub>A CUMCM paper workbench for DSH: P0–P7 progress, traceable facts ledger, one-click checks &amp; PDF compile, paired with a three-role modeling skill.</sub></p>
      <p><code>DSH Plugin</code> <code>Skill</code> <code>LaTeX</code> · <a href="https://github.com/Rosynb666/dsh-cumcm#readme">README →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3>04 · <a href="https://github.com/Rosynb666/dsh-jiahao-mode">嘉豪模式 / dsh-jiahao-mode</a></h3>
      <p>
        <a href="https://github.com/Rosynb666/dsh-jiahao-mode"><img alt="stars" src="https://img.shields.io/github/stars/Rosynb666/dsh-jiahao-mode?style=flat-square&label=stars&color=b86b77&labelColor=2c1a20"></a>
        <img alt="DSH" src="https://img.shields.io/badge/DSH-Plugin-8f4a58?style=flat-square&labelColor=2c1a20">
      </p>
      <p>不改变交付标准，只改变做事的方式：接活先开打，失败喊「卡了」但必须真重试，赢了要得瑟。三档嘴臭可调，右上角豪气值面板、击杀播报与结算卡把每一步演出来。</p>
      <p><sub>Same delivery bar, a bolder working style: start before over-planning, call "stuck" only after a real retry, and celebrate the win.</sub></p>
      <p><code>DSH Plugin</code> <code>JavaScript</code> <code>Interactive UI</code> · <a href="https://github.com/Rosynb666/dsh-jiahao-mode#readme">README →</a></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>05 · <a href="https://github.com/Rosynb666/awesome-dsh-plugin">awesome-dsh-plugin</a></strong> &nbsp;<code>awesome list</code> <code>community</code><br>
      DeepSeek Harness 的插件精选索引（fork）。想让自己的项目被更多人看见？欢迎来开 PR。 · <sub>A curated index of DSH plugins (fork). Want yours listed? Open a PR.</sub> · <a href="https://github.com/awesome-dsh-plugin/awesome-dsh-plugin">上游仓库 →</a>
    </td>
  </tr>
</table>

---

## 开源贡献 · Contributions

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>⚡ VIctory-NVIDIA · Rust 性能优化</strong><br>
      <a href="https://github.com/trustno1-coder/VIctory-NVIDIA/pull/4006"><img alt="PR #4006" src="https://img.shields.io/badge/PR-%234006-b86b77?style=flat-square&labelColor=2c1a20"></a>
      <img alt="259 to 3 allocs" src="https://img.shields.io/badge/Heap%20Allocs-259%20%E2%86%92%203-8f4a58?style=flat-square&labelColor=2c1a20"><br><br>
      GPU 回写时让同一内存块里的片段复用已有索引数组。在 256 个块、每块 4 个同源片段的微基准里，每次整理的堆分配从 <strong>259 次降到 3 次</strong>（游戏内帧时间待实测）。<br>
      <sub>Reused the index buffer when ordering GPU readbacks, cutting synthetic workload heap allocations from 259 to 3 per call.</sub>
    </td>
    <td width="50%" valign="top">
      <strong>🌏 REA · 简体中文文档</strong><br>
      <a href="https://github.com/morluto/rea/pull/15097"><img alt="PR #15097" src="https://img.shields.io/badge/PR-%2315097-b86b77?style=flat-square&labelColor=2c1a20"></a>
      <img alt="Merged" src="https://img.shields.io/badge/Status-Merged-6e8b74?style=flat-square&labelColor=2c1a20"><br><br>
      补齐入门页与原生分析指南中的 5 处译文，让中文读者可以顺畅跟着说明安装 JDK 与下载 Ghidra。改动已合入上游。<br>
      <sub>Translated five setup and native-analysis strings so Chinese readers can follow JDK and Ghidra setup instructions directly.</sub>
    </td>
  </tr>
</table>

---

## 做事方式 · How I Build

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>01 · 先跑通，再抽象</strong><br><br>
      真实场景里跑不起来的设计，不配进 README。<br><br>
      <sub>Make it work in the real world before making it elegant.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>02 · 入口要短，反馈要快</strong><br><br>
      一个按钮能解决的事，不写三页说明书。<br><br>
      <sub>Short entry points, fast feedback, no three-page manual.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>03 · 能自动检查的，绝不靠记忆</strong><br><br>
      数字、排版、合规，都应该有机器能跑的底线。<br><br>
      <sub>If a machine can check it, don't leave it to memory.</sub>
    </td>
  </tr>
</table>

---

## 工具箱 · Toolbox

<p>
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-2c1a20?style=flat-square&logo=javascript&logoColor=f7df1e">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-2c1a20?style=flat-square&logo=nodedotjs&logoColor=68a063">
  <img alt="Python" src="https://img.shields.io/badge/Python-2c1a20?style=flat-square&logo=python&logoColor=ffd43b">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-2c1a20?style=flat-square&logo=rust&logoColor=dea584">
  <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-2c1a20?style=flat-square&logo=latex&logoColor=e6b8c4">
  <img alt="DeepSeek Harness" src="https://img.shields.io/badge/DeepSeek%20Harness-b86b77?style=flat-square&labelColor=2c1a20">
  <img alt="Hermes Agent" src="https://img.shields.io/badge/Hermes%20Agent-8f4a58?style=flat-square&labelColor=2c1a20">
  <img alt="Cordis" src="https://img.shields.io/badge/Cordis-6e5a63?style=flat-square&labelColor=2c1a20">
</p>

---

<div align="center">
  <sub>📮 有问题开 <a href="https://github.com/Rosynb666/Rosynb666/issues">Issue</a> 最快 · PR 都欢迎</sub><br>
  <sub>Issues are the fastest way to reach me · PRs always welcome</sub>
</div>
