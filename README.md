<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/logo/reflex-logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/logo/reflex-logo-light.svg" />
  <img alt="Meridian REFLEX logo" src="./docs/logo/reflex-logo-light.svg" width="88" />
</picture>

# Meridian REFLEX

**Stop Repeating the Same Mock Mistakes.**

An adaptive post-mock cognitive error engine for CAT 2026 aspirants — helping students diagnose recurring distractor traps before reading solutions and turn mistakes into focused recovery plans.

<p>
  <a href="https://meridian-reflex.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-meridian--reflex.vercel.app-0EA5E9?style=for-the-badge" alt="Live Demo" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Top_30-Ace_the_Case_2026-D97706?style=flat-square" alt="Top 30 — Ace the Case 2026" />
  <img src="https://img.shields.io/badge/HTML5-Single_Bundle-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/JavaScript-Vanilla_ES6-323330?style=flat-square&logo=javascript&logoColor=F7DF1E" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CAT_2026-Prototype-0B2545?style=flat-square" alt="CAT 2026 Prototype" />
  <img src="https://img.shields.io/badge/Vercel-Deployed-060D1B?style=flat-square&logo=vercel&logoColor=white" alt="Vercel Deployed" />
</p>

<p>
  <a href="https://meridian-reflex.vercel.app"><strong>Launch Live Prototype →</strong></a>
  &nbsp;·&nbsp;
  <a href="#overview">Overview</a>
  &nbsp;·&nbsp;
  <a href="#key-features">Features</a>
  &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a>
  &nbsp;·&nbsp;
  <a href="#tech-stack--context">Context</a>
</p>

</div>

---

## Overview

Students often check mock solutions immediately after a test, creating a false sense of mastery while repeating the exact same cognitive errors on the next mock.

**Meridian REFLEX** enforces a blind re-attempt loop before revealing explanations, attributes each miss to a cataloged distractor trap, and builds a daily study-hour-capped recovery schedule.

> **Prototype scope:** Client-side browser prototype stored in `index.html` using `localStorage` persistence and curated sample CAT 2026 sets. Every module is explicitly tagged **`Working`**, **`Simulated`**, or **`Planned`**, with no live backend or authentication server.

---

## Key Features

| Module | What it does |
| --- | --- |
| **1. Log Mock Result** | Rapid 20-second error logger and percentile check synced directly into the shared Unified Error Log. |
| **2. Cognitive Error Autopsy** | Forced blind re-attempt before solution reveal across original VARC, DILR, and Quant items, paired with confidence calibration and trap attribution. |
| **3. Cognitive Trap Profile** | Aggregates recurring distractor patterns (e.g., *Extreme Overstatement*, *Sunk Cost Time-Sink*, *Calculation Slip*) into a privacy-safe shareable card. |
| **4. Tomorrow's Recovery Plan** | Generates a 72-hour remediation schedule capped by daily study hours with visible cognitive trigger rules, alongside evidence, status, and facilitator modules. |

---

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/01-overview.png" alt="Meridian REFLEX Overview" width="100%" />
      <br /><sub><strong>Overview</strong> — problem summary, method loop, and research metrics</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/02-autopsy.png" alt="Cognitive Error Autopsy" width="100%" />
      <br /><sub><strong>Cognitive Error Autopsy</strong> — blind re-attempt and distractor diagnosis</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="./docs/screenshots/03-trap-profile.png" alt="Cognitive Trap Profile" width="100%" />
      <br /><sub><strong>Cognitive Trap Profile</strong> — empirical error breakdown and card export</sub>
    </td>
    <td width="50%" align="center">
      <img src="./docs/screenshots/04-recovery-plan.png" alt="Tomorrow's Recovery Plan" width="100%" />
      <br /><sub><strong>Recovery Plan</strong> — study-hour-capped sprint schedule with trigger rules</sub>
    </td>
  </tr>
</table>

---

## Tech Stack & Context

- **Stack:** Self-contained HTML5, CSS3, and modular ES6 JavaScript (`localStorage` persistence), hosted cleanly on Vercel (`vercel.json`).
- **Competition Context:** **Top 30** in **Ace the Case 2026**, hosted by **NMIMS SummIT × AceMBA** (*Meridian Learning* client case).
- **Credits:** Built by Team Eclipse ([@ayato737](https://github.com/ayato737) and teammates).
