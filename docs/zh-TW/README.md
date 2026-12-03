<p align="center">
  <img src="../../assets/hero.png" alt="Fable Design - 網頁、動態、影片、螢幕錄影與 3D 模型的工藝打磨工作流" width="100%" />
</p>

<p align="center">
  <strong>語言：</strong>
  <a href="../../README.md">English</a> |
  <a href="README.md">繁體中文</a>
</p>

<p align="center">
  <a href="../../SKILL.md"><img src="https://img.shields.io/badge/skill-fable--design-E07856?style=flat" alt="Skill fable-design" /></a>
  <a href="https://ncusspm25.github.io/fable-design-public/"><img src="https://img.shields.io/badge/Live%20Demo-AOAWA%20Matcha-2ea44f" alt="線上示範" /></a>
  <img src="https://img.shields.io/badge/Three.js-0.170.0-black?logo=threedotjs&logoColor=white" alt="Three.js 0.170.0" />
  <a href="../../examples/hand-whisked-matcha/story.test.mjs"><img src="https://img.shields.io/badge/tests-3%20browser%20tests-2ea44f" alt="3 項瀏覽器測試" /></a>
</p>

<p align="center">
  <a href="https://github.com/ncusspm25/fable-design-public"><img src="https://img.shields.io/github/stars/ncusspm25/fable-design-public?style=flat" alt="GitHub stars" /></a>
  <a href="https://github.com/ncusspm25/fable-design-public/forks"><img src="https://img.shields.io/github/forks/ncusspm25/fable-design-public?style=flat" alt="GitHub forks" /></a>
  <a href="https://github.com/ncusspm25/fable-design-public/issues"><img src="https://img.shields.io/github/issues/ncusspm25/fable-design-public?style=flat" alt="GitHub issues" /></a>
  <a href="https://github.com/ncusspm25/fable-design-public/commits/main"><img src="https://img.shields.io/github/last-commit/ncusspm25/fable-design-public?style=flat" alt="Last commit" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white" alt="Markdown" />
  <img src="https://img.shields.io/badge/-Node.js%2022+-339933?logo=nodedotjs&logoColor=white" alt="Node.js 22+" />
  <img src="https://img.shields.io/badge/-Playwright-2EAD33" alt="Playwright" />
  <img src="https://img.shields.io/badge/-Codex-10A37F" alt="Codex" />
  <img src="https://img.shields.io/badge/-Claude%20Code-D97757" alt="Claude Code" />
  <img src="https://img.shields.io/badge/-Antigravity-4285F4" alt="Antigravity" />
</p>

> [!WARNING]
> **官方來源與實測證據原則。** 請僅從 [github.com/ncusspm25/fable-design-public](https://github.com/ncusspm25/fable-design-public) 安裝 `fable-design`。視覺品質必須根據真實渲染截圖或影片影格進行比對與驗收，不得僅憑未渲染的程式碼宣告完成。

## 快速導覽

<div align="center">

<table aria-label="Fable Design 快速連結">
<tr>
<td width="33%" align="center">
  <a href="https://ncusspm25.github.io/fable-design-public/">
    <img src="../../assets/icons/architecture.svg" height="42" alt="線上體驗" /><br />
    <strong>AOAWA 線上體驗</strong>
  </a><br />
  <sub>Three.js 捲動敘事 · WebGL 降級支援</sub>
</td>
<td width="33%" align="center">
  <a href="#安裝與執行示範">
    <img src="../../assets/icons/install.svg" height="42" alt="安裝與執行" /><br />
    <strong>安裝與執行示範</strong>
  </a><br />
  <sub>Skill 安裝 · Node.js 22+ 範例</sub>
</td>
<td width="33%" align="center">
  <a href="../../README.md">
    <img src="../../assets/icons/docs.svg" height="42" alt="English README" /><br />
    <strong>English README</strong>
  </a><br />
  <sub>Full English documentation</sub>
</td>
</tr>
</table>

</div>

<sub>**顯式觸發視覺工藝 Skill＋Three.js 實戰展示專案。** 含 `SKILL.md`、跨媒介指南（`references/workflows.md`）、事件帳本擷取腳本（`scripts/event-ledger.mjs`）與 15 張多尺寸實機截圖。</sub>

<p align="center"><a href="#安裝與執行示範">直接跳至安裝 ↓</a></p>

# Fable Design

**從作品需求出發，打磨構圖、材質、動作與互動。** 這是一個顯式啟用的 Agent Skill（`/fable-design` 或 `$fable-design`），適用於網站、動態設計、短片、螢幕錄影與獨立 3D 模型。

```text
簡報與受眾定位 -> 實作代表性切片 -> 渲染與擷取 -> 修正最大可視落差 -> 實機檢查交付物
```

內附原創示範 **青沫 AOAWA · Whisked by Hand** 將篩粉、注水、刷出細沫與奉茶製作成可逆的捲動敘事。[開啟線上 AOAWA 抹茶示範](https://ncusspm25.github.io/fable-design-public/)。

> 先用一個代表性畫面或完整轉場證明方向，再依實際渲染截圖逐輪精修。

## 青沫 AOAWA · Whisked by Hand 實機截圖

[![青沫 AOAWA 桌面首屏](../../docs/screenshots/desktop-opening.png)](../../docs/screenshots/desktop-opening.png)

| 刷茶（`375×844`） | 奉茶（`375×844`） |
| :---: | :---: |
| [<img src="../../docs/screenshots/mobile-whisk.png" alt="手機版茶筅與茶沫" width="280">](../../docs/screenshots/mobile-whisk.png) | [<img src="../../docs/screenshots/mobile-serve.png" alt="手機版完成的抹茶碗" width="280">](../../docs/screenshots/mobile-serve.png) |

## 工作流程

```mermaid
flowchart TD
    A["需求與受眾"] --> B["美術方向"]
    B --> C["代表性視角或轉場"]
    C --> D["渲染並擷取"]
    D --> E{"主體與動作是否清晰可讀？"}
    E -->|"精修"| F["修正最大可視落差"]
    F --> D
    E -->|"就緒"| G["完成並實機驗收交付物"]
```

## 安裝與執行示範

> [!IMPORTANT]
> Skill 本體適用於 Codex、Claude Code、Antigravity 等工具；若要在本地啟動 AOAWA 3D 範例則需要 **Node.js 22 以上**。

**Windows PowerShell：**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/fable-design-public.git "$HOME\.agents\skills\fable-design"
```

**macOS / Linux：**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/fable-design-public.git "$HOME/.agents/skills/fable-design"
```

在對話中透過 `/fable-design` 或 `$fable-design` 呼叫：

```text
$fable-design Build an interactive matcha story. Prove the whisk-to-foam transition first.
```

<details>
<summary><strong>在本機啟動 AOAWA Three.js 示範與事件帳本驗證（Node.js 22+）</strong></summary>

```sh
cd examples/hand-whisked-matcha
npm ci --ignore-scripts
npm start
```

開啟 `http://127.0.0.1:4182` 即可體驗；支援章節快捷導覽、向上捲動倒帶、`prefers-reduced-motion` 靜態視圖與無 WebGL 圖片降級。在 `examples/hand-whisked-matcha/` 下可執行 `npm test` 與 `npm run capture -- <output-directory>`（需 Playwright Chromium 或設定 `AOAWA_CHROMIUM`）。詳見 [references/event-ledger.md](../../references/event-ledger.md)。

</details>

## 視覺檢視與參考來源

Chromium 截圖涵蓋 `375×844`、`768×900` 與 `1280×900` 三種解析度，三項瀏覽器測試涵蓋捲動／倒帶、鍵盤與觸控導覽、減少動態與 WebGL 降級。[瀏覽全部截圖](../../docs/screenshots/)。

- **考據來源：** [Ippodo usucha](https://global.ippodo-tea.co.jp/blogs/tea-recipe/basic-usucha-matcha) · [Takayama chasen](https://japan-sui-collection.go.jp/en/collection/takayamachasenteawhisk/)
- **內嵌字體授權（OFL）：** [Fraunces](../../examples/hand-whisked-matcha/assets/OFL-Fraunces.txt) · [Hanken Grotesk](../../examples/hand-whisked-matcha/assets/OFL-Hanken-Grotesk.txt)
