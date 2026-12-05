# FrogRim.github.io

Static GitHub Pages portfolio for [FrogRim](https://github.com/FrogRim).

The page positions the work as an AI agent engineer portfolio with a strength in evaluation and quality: three representative cases, role lenses (Evaluation/QA, Agent Engineer, FDE/AX), and public evidence for supporting repositories.

<p align="center">
  <a href="https://frogrim.github.io/">
    <img src="https://img.shields.io/badge/OPEN_PORTFOLIO-frogrim.github.io-00E5FF?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=0B1017" alt="Open portfolio: frogrim.github.io" />
  </a>
</p>

```txt
> portfolio
https://frogrim.github.io/

> role
AI agent engineer, strong in evaluation and quality

> anchors
agent verification | rubric evaluation | output contract evaluation
```

## Structure

| Path | Purpose |
| --- | --- |
| `index.html` | static portfolio shell |
| `portfolio.config.js` | public project data, role lenses, evidence board |
| `app.js` | case studies, role lenses, evidence, filters, stack rendering |
| `styles.css` | dark terminal/system layout |
| `profile-readme.md` | source draft for `FrogRim/FrogRim` profile README |
| `.github/workflows/pages.yml` | GitHub Pages deployment workflow |

## Representative Stories

1. Agent Verification Stack: [HaltTrace](https://github.com/FrogRim/halttrace) + [Signature Harness](https://github.com/FrogRim/signature-harness) (2026.05)
2. Cairn — personal project in the pre-startup stage (not yet registered), started during OverEdge cohort 1 (2026.07~). No public repository.
3. [LLM-First-Robot-Control](https://github.com/FrogRim/LLM-First-Robot-Control) — graduation thesis (2025.09–2026.02)

## Supporting Repositories

1. [RobotDataForge](https://github.com/FrogRim/RobotDataForge): data trust layer and Isaac held-out pre/post-curation comparison (2026.05)
2. [LinguaCall](https://github.com/FrogRim/LinguaCall): real-time voice product runtime (2026.03–04)

## Robot Data Forge Claim Boundary

The portfolio describes Robot Data Forge as a data trust layer with a pre/post-curation comparison on an Isaac held-out evaluator, matching the resume. The site states baseline 5/50 (0.10) -> candidate 40/50 (0.80), uplift 0.70, 50 rollouts per policy on held-out seeds. Real robot success, HMD/OpenXR readiness, and deployable policy are out of scope.

## Local Check

```bash
python -m http.server 8080
```

Open `http://localhost:8080/`.
