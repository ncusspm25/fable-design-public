<p align="center">
  <img src="assets/hero.png" alt="Fable Design - Craft and polish workflow for websites, motion, films, screen recordings, and 3D models" width="100%" />
</p>

<p align="center">
  <strong>Language:</strong>
  <a href="README.md">English</a> |
  <a href="docs/zh-TW/README.md">繁體中文</a>
</p>

<p align="center">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/skill-fable--design-E07856?style=flat" alt="Skill fable-design" /></a>
  <a href="https://ncusspm25.github.io/fable-design-public/"><img src="https://img.shields.io/badge/Live%20Demo-AOAWA%20Matcha-2ea44f" alt="Live Demo" /></a>
  <img src="https://img.shields.io/badge/Three.js-0.170.0-black?logo=threedotjs&logoColor=white" alt="Three.js 0.170.0" />
  <a href="examples/hand-whisked-matcha/story.test.mjs"><img src="https://img.shields.io/badge/tests-3%20browser%20tests-2ea44f" alt="3 browser tests" /></a>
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
> **Official source & verification evidence rule.** Install `fable-design` only from [github.com/ncusspm25/fable-design-public](https://github.com/ncusspm25/fable-design-public). Always verify deliverables from real rendered captures and playback — never claim visual polish from unrendered code alone.

## Quick Links

<div align="center">

<table aria-label="Fable Design primary links">
<tr>
<td width="33%" align="center">
  <a href="https://ncusspm25.github.io/fable-design-public/">
    <img src="assets/icons/architecture.svg" height="42" alt="Open Live Demo" /><br />
    <strong>AOAWA Live Demo</strong>
  </a><br />
  <sub>Three.js 3D scroll narrative · WebGL fallback</sub>
</td>
<td width="33%" align="center">
  <a href="#install-fable-design">
    <img src="assets/icons/install.svg" height="42" alt="Install Fable Design" /><br />
    <strong>Install &amp; Run Example</strong>
  </a><br />
  <sub>Codex / Agents · Node.js 22+ demo</sub>
</td>
<td width="33%" align="center">
  <a href="docs/zh-TW/README.md">
    <img src="assets/icons/docs.svg" height="42" alt="Traditional Chinese Docs" /><br />
    <strong>繁體中文說明</strong>
  </a><br />
  <sub>工藝流程 · 示範執行 · 截圖與驗證</sub>
</td>
</tr>
</table>

</div>

<sub>**Explicit craft workflow + working Three.js showcase.** Includes `SKILL.md`, `references/workflows.md`, event-ledger capture harness (`scripts/event-ledger.mjs`), and 15 responsive screenshots.</sub>

<p align="center"><a href="#install-fable-design">Jump to install ↓</a></p>

# Fable Design

**A craft workflow for composition, materials, motion, and interaction.** Fable Design is an explicitly invoked Agent Skill (`/fable-design` or `$fable-design`) for websites, motion, films, screen recordings, and standalone 3D models.

```text
brief & audience -> representative slice -> render & capture -> refine largest visible gap -> inspect deliverable
```

The bundled **AOAWA · Whisked by Hand** showcase follows sifting, pouring, whisking, and serving on a reversible scroll timeline. [Open the live AOAWA matcha demo](https://ncusspm25.github.io/fable-design-public/).

> Prove one representative view or complete transition first, then iterate from rendered evidence.

| Included | Path | What it gives you |
| --- | --- | --- |
| Craft skill | `SKILL.md` | 5-stage visual polish workflow from brief definition to deliverable inspection |
| Medium guides | `references/workflows.md` | Craft checks and medium-specific workflows across web, video, and 3D |
| Event ledger | `scripts/event-ledger.mjs` & `references/event-ledger.md` | Shared browser/capture progress markers, Playwright sampling, and FFmpeg frame extraction |
| AOAWA showcase | `examples/hand-whisked-matcha/` | Procedural Three.js tea ceremony with reduced-motion chapter views & still fallback |
| Captures | `docs/screenshots/` | 15 verified screenshots covering `375×844`, `768×900`, and `1280×900` viewports |

## AOAWA · Whisked by Hand Showcase

[![AOAWA opening on desktop](docs/screenshots/desktop-opening.png)](docs/screenshots/desktop-opening.png)

| Whisk (`375×844`) | Serve (`375×844`) |
| :---: | :---: |
| [<img src="docs/screenshots/mobile-whisk.png" alt="Bamboo whisk and foam on mobile" width="280">](docs/screenshots/mobile-whisk.png) | [<img src="docs/screenshots/mobile-serve.png" alt="Finished bowl of matcha on mobile" width="280">](docs/screenshots/mobile-serve.png) |

## Workflow

Prove the direction with one representative view or complete transition. Correct visible weaknesses, extend the experience, then inspect the real deliverable.

```mermaid
flowchart TD
    A["Brief and audience"] --> B["Art direction"]
    B --> C["Representative view or transition"]
    C --> D["Render and capture"]
    D --> E{"Do the subject and action read clearly?"}
    E -->|"Refine"| F["Fix the largest visible gap"]
    F --> D
    E -->|"Ready"| G["Complete and verify the deliverable"]
```

## Install Fable Design

> [!IMPORTANT]
> The skill itself works in Codex, Claude Code, Antigravity, or any Agent Skills client. Running the bundled AOAWA demo locally requires **Node.js 22+**.

### Install the skill

Place `SKILL.md`, `agents/`, `references/`, `scripts/`, and `templates/` in a `fable-design/` directory under your skills folder:

**macOS / Linux:**

```sh
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/ncusspm25/fable-design-public.git "$HOME/.agents/skills/fable-design"
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills" | Out-Null
git clone https://github.com/ncusspm25/fable-design-public.git "$HOME\.agents\skills\fable-design"
```

Invoke `/fable-design` or `$fable-design` with the deliverable you want:

```text
$fable-design Build an interactive matcha story. Prove the whisk-to-foam transition first.
```

### Run the AOAWA example locally

<details>
<summary><strong>Start the local server &amp; verification harness (Node.js 22+)</strong></summary>

Run from the repository root and open `http://127.0.0.1:4182`:

```sh
cd examples/hand-whisked-matcha
npm ci --ignore-scripts
npm start
```

The chapter rail supports direct navigation. Scroll up to reverse the action. Reduced motion uses stable chapter views, and a still-image fallback keeps the story readable without WebGL.

**Verification harness:**
- [events.json](examples/hand-whisked-matcha/events.json) defines shared progress markers for the browser and capture script.
- [references/event-ledger.md](references/event-ledger.md) documents Node.js validation, Playwright sampling, and FFmpeg extraction.
- In `examples/hand-whisked-matcha/`, run `npm test` and `npm run capture -- <output-directory>` (uses Playwright Chromium or `AOAWA_CHROMIUM`).

</details>

## Visual Review & Captures

| Observation | Refinement |
| --- | --- |
| The whisk read as a wire whisk, the bowl texture was too strong, and the foam was faint. | Reshaped and recolored the bamboo tines, softened the glaze texture, and clarified bubble edges. |
| Mobile line breaks were awkward, the tablet art was too tall, and a bowl seam was visible. | Shortened the copy, reframed the tablet stage, and smoothed the bowl normals across the seam. |

In the current demo, water falls directly below the spout and ripples spread from the landing point. The whisk sweeps inside the bowl and lifts over the rim before leaving.

Chromium captures cover `375×844`, `768×900`, and `1280×900`. Three browser tests passed for scrolling and reversal, keyboard and touch navigation, reduced motion, and WebGL fallback. [Browse all screenshots](docs/screenshots/).

## Assets & Primary Sources

- Procedural 3D bowl, whisk, sieve, kettle, powder, and foam grounded in primary references: [Ippodo usucha](https://global.ippodo-tea.co.jp/blogs/tea-recipe/basic-usucha-matcha) · [Takayama chasen](https://japan-sui-collection.go.jp/en/collection/takayamachasenteawhisk/).
- Self-hosted fonts with OFL notices: [Fraunces](examples/hand-whisked-matcha/assets/OFL-Fraunces.txt) · [Hanken Grotesk](examples/hand-whisked-matcha/assets/OFL-Hanken-Grotesk.txt).
