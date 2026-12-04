<div align="center">

# Anti-Fraud Big Character Poster · 反诈大字报 📰 · 拦一下

**Type in what your parents are about to buy and get a "scammer-style" anti-fraud poster in ten seconds — but every line of it is a verifiable, real court judgment.**

[![License](https://img.shields.io/badge/license-Not_provided-lightgrey)](#license)
[![GitHub Pages](https://img.shields.io/badge/Live_Demo-GitHub%20Pages-3B6D11)](https://zhuxian518.github.io/fanzha-dazibao/)

English · [中文](README.md)

[**Live demo**](https://zhuxian518.github.io/fanzha-dazibao/) · [How to use](#how-to-use) · [Design philosophy](#design-philosophy) · [Run locally](#run-locally)

</div>

A purely front-end tool for family anti-fraud education: when adult children remotely help their parents vet a "quantum mattress", "free eggs" or a "guaranteed-win retirement scheme", the hard part is never explaining the reasoning — it's **getting them to believe you**. This tool translates authoritative anti-fraud information into the visual language parents know best — the loudspeaker-style big-character posters of streets and alleys — using the scammers' own form to deliver the hard evidence against them.

**A 1024 Build Challenge entry · built in full collaboration with the WorkBuddy AI partner**

<p align="center">
  <img src="preview-blackgold.png" width="240" alt="Black-and-gold notice layout">
  <img src="preview-redburst-cn.png" width="240" alt="Red burst layout">
  <img src="preview-notice.png" width="240" alt="Police notice layout">
</p>
<p align="center"><em>Actual output of three of the layouts</em></p>

## How to Use

1. Type or pick the suspicious thing your parents are being offered (e.g. "quantum mattress", "collectibles buy-back")
2. The engine fuzzy-matches a keyword library of 36 preset scenarios
3. On a hit → evidence is pulled from real judgments / official bulletins and a poster is generated in 10 seconds (6 layouts × multiple copy variants; cycle through styles)
4. On a miss → a fallback card: generic anti-fraud reminder + self-check list; never fabricates
5. Save the image to the family group chat, or generate a "self-check list" for your parents

## Design Philosophy

**"Evidence grading is this tool's lifeline"**:

- Every scenario in `data.js` is tagged `verified` (manually checked or not) and an evidence `level`
- **Only scenarios with `verified: true` and evidence level=1 (verifiable judgment / official bulletin) produce a card**
- Unverified scenarios show only a "under verification" skeleton placeholder — **better no card than a made-up case**
- When nothing matches, it degrades to the generic FALLBACK card and still invents nothing

**"Imitate the form, not the substance"**: the visuals deliberately mimic the "form" of low-end fake ads — explosive stickers, miracle-cure ads, police notices (high-saturation burst corners, sensational headline tone) — but the compliance red lines are hard-coded in comments: no imitation of any official emblem or seal; the "red seal" is a slanted text box, and sign-offs always use "source cited" wording.

**"Old devices first"**: the target scenario is an adult child posting the generated image to a family group and a parent opening it on an old phone. Zero dependencies, zero network requests, Canvas-generated locally — runs in any WebView.

### Data credibility discipline

| Field | Meaning |
|---|---|
| `verified: true` | The corresponding judgment / official bulletin was manually checked; may produce a card |
| `verified: false` | Skeleton placeholder (shown as "under verification"); **forbidden from producing a card** |
| `evidence.level` | 1 = judgment / official bulletin; lower levels are reference only and never produce a card alone |

Evidence lookup entry points are built into the page (e.g. the NMPA data query page) so users can verify further on their own.

## Six Layouts

Black-and-gold notice / Red burst / Miracle healer / Police notice (no emblem imitation) / Shocking price / Fallback white card — each with multiple copy variants, so the same scenario can be posted to the family group in a different style each time.

## Run Locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Tech Stack

- **Zero-dependency, four files**: `index.html` (entry) / `data.js` (evidence arsenal) / `templates.js` (6 Canvas layouts) / `app.js` (matching engine + rendering pipeline)
- **Canvas 2D generation**: 750×1056 logical size exported @2x; 9 shared drawing primitives including CJK line-breaking rules, burst stickers and price-explosion labels
- **Matching engine**: exact + fuzzy two-layer keywords; after a scenario hit, evidence is filtered by `verified/level`
- **localStorage**: only records generation count; no personal information

## Project Structure

```
├── index.html      # Entry
├── data.js         # 36-scenario evidence library (verified/level graded)
├── templates.js    # 6 Canvas layouts + drawing primitives
├── app.js          # Matching engine + rendering pipeline + interaction
└── preview-*.png   # Layout previews
```

## Privacy

Zero network requests, zero accounts, zero uploads. Keywords you type are matched only in local memory — never stored, never reported.

## License

The original README declared MIT, but the repository ships no LICENSE file and the licensing text is incomplete; confirm with the maintainer before reuse.
