---
title: "Hook & Hold: Playability Heuristics for Hyper-Casual Games (MA Thesis)"
excerpt: "My Game Design MA thesis: an 11-point playability scorecard that catches design problems before a game spends money on user acquisition, tested on Race Master 3D, Build A Queen and Pizza Ready!."
permalink: /research/
header:
  teaser: /assets/images/thesis/teaser.jpg
categories:
  - Portfolio
tags:
  - Game Design
  - Product
  - UX Research
  - Mobile
  - Hyper-casual
  - Hybrid-casual
  - Monetization
---

> **Methods:** Expert heuristic evaluation, MDHD heuristic derivation, 0–4 severity rating, two-session protocol (first 15 minutes + day 3), cross-case comparison of three top-chart games

<style>
.hc-tldr{border-left:3px solid #f21368;background:rgba(242,19,104,.08);padding:.9em 1.1em;border-radius:4px;margin:0 0 1.5em}
.hc-tldr ul{margin:.4em 0 0;padding-left:1.2em}
.hc-tldr li{margin-bottom:.35em}
.hc-stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:.7em;margin:1.2em 0 1.6em}
.hc-stat{border:1px solid #3d3537;border-radius:8px;padding:.8em .9em;background:#1b1617}
.hc-stat b{display:block;font-size:1.55em;line-height:1.15;color:#ff4d8d}
.hc-stat span{display:block;font-size:.8em;color:#e3d8de;margin-top:.25em}
.hc-stat small{display:block;font-size:.68em;color:#a8999f;margin-top:.35em}
.hc-domain{font-size:.95em;margin:1.4em 0 .5em;color:#fff6fb}
.hc-cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:.6em;margin-bottom:.6em}
.hc-card{border:1px solid #3d3537;border-radius:8px;padding:.7em .85em;background:#1b1617;font-size:.82em;line-height:1.45}
.hc-card p{margin:.35em 0 0;color:#d9ced3}
.hc-card strong{color:#fff6fb}
.hc-badge{display:inline-block;font-size:.72em;line-height:1.5;padding:0 .55em;border-radius:999px;border:1px solid;margin-left:.35em;vertical-align:.1em;letter-spacing:.04em;text-transform:uppercase;white-space:nowrap}
.hc-b-ret{color:#c9bec3;border-color:#625659}
.hc-b-spe{color:#86d4ff;border-color:#2f6f8f}
.hc-b-ext{color:#ff7aab;border-color:#b0185a}
.hc-key{font-size:.8em;color:#c9bec3;margin:.2em 0 1.2em}
.hc-key .hc-badge{margin:0 .25em 0 0}
.hc-scale{list-style:none;padding:0;margin:.6em 0 1.4em;font-size:.88em}
.hc-scale li{display:flex;gap:.7em;align-items:baseline;margin-bottom:.4em}
.hc-scale .hc-chip{flex:0 0 auto}
.hc-chip{display:inline-block;min-width:1.9em;text-align:center;border-radius:5px;font-weight:700;font-variant-numeric:tabular-nums;padding:.1em .3em}
.hc-sessions{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:.7em;margin:.8em 0 1.4em}
.hc-session{border:1px solid #3d3537;border-radius:8px;padding:.85em 1em;background:#1b1617;font-size:.85em;line-height:1.5}
.hc-session h4{margin:0 0 .3em;font-size:1em;color:#ff4d8d}
.hc-session p{margin:0}
.hc-v0{background:#2a2325;color:#a8999f}
.hc-v1{background:#5c1f37;color:#fff6fb}
.hc-v2{background:#8f1d47;color:#fff6fb}
.hc-v3{background:#c8125a;color:#fff}
.hc-v4{background:#ff4d8d;color:#1b0b12}
.hc-heatwrap{overflow-x:auto;margin:1em 0 .6em}
table.hc-heat{display:table;width:100%;min-width:300px;table-layout:fixed;border-collapse:separate;border-spacing:3px;font-size:.8em;margin:0}
table.hc-heat thead{background:none;border:0}
table.hc-heat th,table.hc-heat td{border:0;padding:.45em .2em;text-align:center}
table.hc-heat thead th{font-weight:600;color:#e3d8de;font-size:.92em;line-height:1.25}
table.hc-heat thead tr:first-child th{border-bottom:2px solid #f21368}
table.hc-heat th.hc-row{text-align:left;font-weight:600;color:#fff6fb;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
table.hc-heat th.hc-row span{color:#a8999f;font-weight:400;margin-left:.35em}
table.hc-heat col.hc-c-row{width:34%}
table.hc-heat td{border-radius:4px;font-weight:700;font-variant-numeric:tabular-nums}
table.hc-heat .hc-gap{border-left:6px solid transparent}
table.hc-heat tr.hc-dom th{text-align:left;font-size:.85em;color:#a8999f;font-weight:600;padding-top:.8em;text-transform:uppercase;letter-spacing:.05em}
table.hc-heat tr.hc-total th,table.hc-heat tr.hc-total td{border-top:2px solid #3d3537;padding-top:.6em}
table.hc-heat tr.hc-total td{background:none;color:#fff6fb;font-size:1.1em}
table.hc-heat tr.hc-total td.hc-up{color:#ff4d8d}
.hc-legend{display:flex;flex-wrap:wrap;gap:.4em .9em;align-items:center;font-size:.75em;color:#c9bec3;margin:.2em 0 1.2em}
.hc-legend .hc-chip{font-size:.95em;margin-right:.3em}
.hc-jumps{font-size:.88em}
.hc-check{counter-reset:hc;list-style:none;padding:0;margin:1em 0 1.4em}
.hc-check li{counter-increment:hc;position:relative;padding:.7em .9em .7em 3em;margin-bottom:.55em;border:1px solid #3d3537;border-radius:8px;background:#1b1617;font-size:.88em;line-height:1.5}
.hc-check li::before{content:counter(hc);position:absolute;left:.85em;top:.7em;width:1.6em;height:1.6em;line-height:1.6em;text-align:center;border-radius:50%;background:#f21368;color:#fff;font-weight:700;font-size:.9em}
.hc-check li strong{color:#fff6fb}
.hc-dl{display:inline-block;padding:.55em 1em;border:1px solid #f21368;border-radius:6px;font-weight:600;text-decoration:none}
.hc-dl:hover{background:rgba(242,19,104,.12)}
@media (max-width:600px){
  table.hc-heat{font-size:.72em;border-spacing:2px}
  table.hc-heat col.hc-c-row{width:18%}
  table.hc-heat th.hc-row span{display:none}
  table.hc-heat thead th{font-size:.85em}
  .hc-check li{padding-left:2.7em}
}
</style>

## TL;DR

<div class="hc-tldr">
<strong>What:</strong> An 11-point playability scorecard built for hyper-casual and hybrid-casual mobile games, plus a two-session way to run it.
<ul>
<li><strong>Why it matters:</strong> Market tests have become expensive. Many prototypes fail them because of basic, fixable problems like unclear goals or awkward controls. The scorecard finds those problems before the ad budget is spent.</li>
<li><strong>What I found:</strong> Three top-chart games were almost frictionless in the first 15 minutes, then added friction on purpose by day 3 to drive monetization. I call this <em>hook and hold</em>. Total severity went from 2–3 in the first session to 7–9 in the second for all three games.</li>
<li><strong>How I use it:</strong> As a cheap filter before a CPI test, and as a way to make retention-phase friction a deliberate product decision.</li>
</ul>
</div>

**Degree:** MA in Game Design, Bahcesehir University (Istanbul)<br>
**Thesis:** *Adapting Playability Heuristics for the Constraints of Hyper-Casual Games: A Framework for Market-Focused Game Design*<br>
**Advisor:** Asst. Prof. Ertuğrul Süngü<br>
**Year:** 2026<br>
**Role:** Sole researcher and evaluator<br>
**Games studied:** Race Master 3D (SayGames), Build A Queen (Supersonic Studios), Pizza Ready! (Supercent)


## The Problem: Market Testing Got Expensive

Hyper-casual studios have long worked on a *fail fast* model: build many cheap prototypes, buy a few thousand installs for each, and keep the rare one whose numbers hold up. That model depended on cheap installs, and installs are no longer cheap. Since Apple's IDFA change and with a crowded market, the cost per install (CPI) has gone up. Each failed test now burns real money.

<div class="hc-stats">
<div class="hc-stat"><b>$1–2</b><span>average CPI for casual games, against a typical test target under $0.50</span><small>Liftoff, 2024</small></div>
<div class="hc-stat"><b>1 in 35</b><span>prototypes survive market testing</span><small>Supersonic, 2024</small></div>
<div class="hc-stat"><b>$2–5k</b><span>spent on a market test that fails because of a fixable playability flaw</span><small>thesis estimate</small></div>
<div class="hc-stat"><b>1:10:100</b><span>relative cost of fixing a defect at design, test and production stage</span><small>Boehm, 1981</small></div>
</div>

The waste comes from **what** kills the prototypes. Many are not bad concepts. They fail because of problems an experienced designer could have spotted at a desk, such as a goal that is unclear without text, or a control that needs two thumbs. Finding those problems through paid installs means paying the $100 price for a $1 defect.

The answer from software engineering is to **shift left**: move quality checks to the earliest, cheapest point in the pipeline. The catch was that there was no good checklist for this genre. The standard academic playability heuristics come from the PC, console and early-mobile era. They reward story, immersion and social depth, which hyper-casual games deliberately leave out, and they say nothing about ads, reward schedules or virality. Practitioners I cite in the thesis describe those lists as too vague and too heavy for fast mobile cycles.


## The Method

### Building the heuristics (MDHD)

Instead of inventing a list from scratch, I derived it with the **Methodology for Developing Heuristics for Specific Domains** (MDHD, Quiñones et al., 2018). I started from Korhonen & Koivisto's widely used mobile playability heuristics and ran three passes:

- **Retained:** universal usability basics that apply to any game, kept as they were.
- **Specified:** general heuristics rewritten for 30–60 second sessions and players who don't think of themselves as gamers.
- **Extended:** new heuristics for what the old lists miss: reward schedules, monetized failure and built-in virality.

I removed heuristics about story, help text, terminology, unit variety and multiplayer social features. Judging these games on those would mark deliberate design choices as flaws.

<p class="hc-key"><span class="hc-badge hc-b-ret">Retained</span> kept from the parent framework &nbsp; <span class="hc-badge hc-b-spe">Specified</span> adapted to the genre &nbsp; <span class="hc-badge hc-b-ext">Extended</span> new</p>

<h4 class="hc-domain">Domain 1 · Core gameplay</h4>
<div class="hc-cards">
<div class="hc-card"><strong>H1 Single-action focus</strong><span class="hc-badge hc-b-spe">Specified</span><p>The core mechanic uses one kind of input (tap, hold or drag), with no switching between inputs.</p></div>
<div class="hc-card"><strong>H2 Instant learnability</strong><span class="hc-badge hc-b-spe">Specified</span><p>The goal is clear within about 3 seconds without text. Someone waiting at a bus stop could pick it up and play.</p></div>
<div class="hc-card"><strong>H3 Touch optimization</strong><span class="hc-badge hc-b-ret">Retained</span><p>Comfortable one-thumb play, with nothing important at the hard-to-reach edges of the screen.</p></div>
<div class="hc-card"><strong>H4 Forgiving difficulty</strong><span class="hc-badge hc-b-spe">Specified</span><p>Early wins are close to guaranteed. Difficulty adapts before frustration turns into churn.</p></div>
</div>

<h4 class="hc-domain">Domain 2 · Interface &amp; feedback</h4>
<div class="hc-cards">
<div class="hc-card"><strong>H5 Immediate feedback</strong><span class="hc-badge hc-b-ret">Retained</span><p>Every input gets an instant, exaggerated audio-visual response ("juice").</p></div>
<div class="hc-card"><strong>H6 Maximalist minimalism</strong><span class="hc-badge hc-b-ret">Retained</span><p>The screen is stripped down to the core action, with no visual clutter competing for attention.</p></div>
<div class="hc-card"><strong>H7 Visibility of progress</strong><span class="hc-badge hc-b-ret">Retained</span><p>Progress toward the next short-term goal is always on screen.</p></div>
<div class="hc-card"><strong>H8 Low cognitive load</strong><span class="hc-badge hc-b-spe">Specified</span><p>Few decisions per minute, so the player can relax into the loop.</p></div>
</div>

<h4 class="hc-domain">Domain 3 · Progression &amp; appeal</h4>
<div class="hc-cards">
<div class="hc-card"><strong>H9 Variable reward loop</strong><span class="hc-badge hc-b-ext">Extended</span><p>The size or timing of rewards varies, so players keep playing in anticipation of the next payout.</p></div>
<div class="hc-card"><strong>H10 Satisfying fail state</strong><span class="hc-badge hc-b-ext">Extended</span><p>Failure is soft (a revive, a lost bit of pace, a funny ending). Progress is not throttled to force ad views.</p></div>
<div class="hc-card"><strong>H11 Shareable moments</strong><span class="hc-badge hc-b-ext">Extended</span><p>Normal play produces clip-worthy moments that are funny, spectacular or oddly satisfying. These are the raw material for ads and organic sharing.</p></div>
</div>

### Severity scale

Each problem gets a 0–4 severity, adapted from Nielsen's usability scale and tied to churn risk rather than task time:

<ul class="hc-scale">
<li><span class="hc-chip hc-v0">0</span><span><strong>No problem.</strong> The game meets the heuristic.</span></li>
<li><span class="hc-chip hc-v1">1</span><span><strong>Cosmetic.</strong> A minor irritation that doesn't interrupt the loop.</span></li>
<li><span class="hc-chip hc-v2">2</span><span><strong>Minor.</strong> Friction that slows the player down, but the session survives.</span></li>
<li><span class="hc-chip hc-v3">3</span><span><strong>Major.</strong> Likely to cause the player to abandon the session. Fix before a market test.</span></li>
<li><span class="hc-chip hc-v4">4</span><span><strong>Catastrophe.</strong> Causes immediate churn, such as a paywall before a habit forms. Must be fixed before release.</span></li>
</ul>

### Two-session protocol

One playthrough can't show how these games behave over time, because the monetization pressure is often designed not to appear on day one. So each game is evaluated twice:

<div class="hc-sessions">
<div class="hc-session"><h4>Session 1 · Acquisition</h4><p>Fresh install with all local data cleared. Exactly the first <strong>15 minutes</strong> of the first-time user experience (FTUE), played like a player who just came from an ad. Focus: H1, H2, H4. Can a new player understand the game and win right away?</p></div>
<div class="hc-session"><h4>Session 2 · Retention</h4><p>Return after a <strong>48–72 hour</strong> break (around day 3), or once the game reaches mid-game (level 10+). Focus: H9, H10, H7. What friction shows up once the player is invested: wait timers, difficulty spikes, gated rewards?</p></div>
</div>

The three games were chosen to cover the spectrum, and each had more than 10M downloads and a top-10 chart position: a pure hyper-casual racer (**Race Master 3D**), a visual "runner" built around fashion choices (**Build A Queen**), and a hybrid-casual idle arcade (**Pizza Ready!**).


## Findings

**1. Hook and hold.** Playability is not constant across the player's life. All three games were tuned to be almost frictionless in the first session (most scores 0, none above 1). By day 3 each had added deliberate friction: more clutter, gated cosmetics, slowed progress. The first session keeps acquisition cheap, and the later sessions earn the lifetime value. To someone who only plays the first 15 minutes, all three look like textbook "good usability".

**2. Friction moved from physical to economic.** The old playability problems (bad controls, confusing interfaces) have mostly disappeared from top games. Pizza Ready! has excellent controls (H3 = 0 in both sessions), but by day 3 upgrades go from seconds to hours apart and staff seem throttled unless you watch a speed-boost ad (H10 = 3). A classic usability review would rate it highly. This scorecard flags the long-term friction because it has a heuristic for it.

**3. Structural virality.** Each game creates shareable moments from its core loop instead of relying on a share button. Each one taps a different motivation: spectacle in Race Master 3D (driving into a shark's mouth or a space wormhole), humor in Build A Queen ("ugly" outfit fails), and satisfaction in Pizza Ready! (a perfectly synchronized, ASMR-like restaurant). The product lesson is to treat marketability as a game mechanic. If normal gameplay can't produce a 3-second clip, the CPI test will probably struggle.

**4. Decision fatigue is worse than reflex fatigue.** "Mindless" isn't always better, but the type of effort matters. Race Master 3D asks for constant reflexes (H8 = 1) and stays engaging. Pizza Ready! automates almost everything (H8 = 0) and works as pure relaxation. Build A Queen's repeated A-or-B outfit choices became tiring by day 3 (H8 = 2). Physical intuition or automation in the core loop holds up better than a stream of conscious decisions.

**What this study is not:** It is a single-expert, qualitative review with no access to the studios' real retention or revenue data, and it is a snapshot of the games as they were in 2024–25. The scores are structured hypotheses about churn and monetization risk, not measured outcomes. The obvious next step is to correlate scorecard results with real D1/D7 and LTV across a larger sample.


## Severity Heatmap

Scores from the three completed scorecards in the thesis appendix. Each cell is one heuristic in one session. Darker means no problem, and brighter pink means more severe.

<div class="hc-heatwrap">
<table class="hc-heat">
<caption class="sr-only">Severity 0 to 4 per heuristic for Session 1 (first 15 minutes) and Session 2 (day 3) in three games</caption>
<colgroup><col class="hc-c-row"><col><col><col><col><col><col></colgroup>
<thead>
<tr><th scope="col"></th><th scope="colgroup" colspan="2">Race Master 3D</th><th scope="colgroup" colspan="2" class="hc-gap">Build A Queen</th><th scope="colgroup" colspan="2" class="hc-gap">Pizza Ready!</th></tr>
<tr><th scope="col">Heuristic</th><th scope="col" title="Session 1">S1</th><th scope="col" title="Session 2">S2</th><th scope="col" class="hc-gap" title="Session 1">S1</th><th scope="col" title="Session 2">S2</th><th scope="col" class="hc-gap" title="Session 1">S1</th><th scope="col" title="Session 2">S2</th></tr>
</thead>
<tbody>
<tr class="hc-dom"><th colspan="7" scope="rowgroup">Core gameplay</th></tr>
<tr><th class="hc-row" scope="row" title="H1 Single-action">H1<span>Single-action</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v0" title="Race Master 3D, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v1 hc-gap" title="Pizza Ready!, Session 1: 1">1</td><td class="hc-v1" title="Pizza Ready!, Session 2: 1">1</td></tr>
<tr><th class="hc-row" scope="row" title="H2 Learnability">H2<span>Learnability</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v0" title="Race Master 3D, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr><th class="hc-row" scope="row" title="H3 Touch">H3<span>Touch</span></th><td class="hc-v1" title="Race Master 3D, Session 1: 1">1</td><td class="hc-v1" title="Race Master 3D, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr><th class="hc-row" scope="row" title="H4 Difficulty">H4<span>Difficulty</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v1" title="Race Master 3D, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr class="hc-dom"><th colspan="7" scope="rowgroup">Interface &amp; feedback</th></tr>
<tr><th class="hc-row" scope="row" title="H5 Feedback">H5<span>Feedback</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v0" title="Race Master 3D, Session 2: 0">0</td><td class="hc-v1 hc-gap" title="Build A Queen, Session 1: 1">1</td><td class="hc-v1" title="Build A Queen, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr><th class="hc-row" scope="row" title="H6 Minimalism">H6<span>Minimalism</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v2" title="Race Master 3D, Session 2: 2">2</td><td class="hc-v1 hc-gap" title="Build A Queen, Session 1: 1">1</td><td class="hc-v3" title="Build A Queen, Session 2: 3">3</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v1" title="Pizza Ready!, Session 2: 1">1</td></tr>
<tr><th class="hc-row" scope="row" title="H7 Progress">H7<span>Progress</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v0" title="Race Master 3D, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr><th class="hc-row" scope="row" title="H8 Cognitive load">H8<span>Cognitive load</span></th><td class="hc-v1" title="Race Master 3D, Session 1: 1">1</td><td class="hc-v1" title="Race Master 3D, Session 2: 1">1</td><td class="hc-v1 hc-gap" title="Build A Queen, Session 1: 1">1</td><td class="hc-v2" title="Build A Queen, Session 2: 2">2</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr class="hc-dom"><th colspan="7" scope="rowgroup">Progression &amp; appeal</th></tr>
<tr><th class="hc-row" scope="row" title="H9 Variable reward">H9<span>Variable reward</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v2" title="Race Master 3D, Session 2: 2">2</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v1" title="Build A Queen, Session 2: 1">1</td><td class="hc-v1 hc-gap" title="Pizza Ready!, Session 1: 1">1</td><td class="hc-v2" title="Pizza Ready!, Session 2: 2">2</td></tr>
<tr><th class="hc-row" scope="row" title="H10 Fail state">H10<span>Fail state</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v1" title="Race Master 3D, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v0" title="Build A Queen, Session 2: 0">0</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v3" title="Pizza Ready!, Session 2: 3">3</td></tr>
<tr><th class="hc-row" scope="row" title="H11 Shareable">H11<span>Shareable</span></th><td class="hc-v0" title="Race Master 3D, Session 1: 0">0</td><td class="hc-v1" title="Race Master 3D, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Build A Queen, Session 1: 0">0</td><td class="hc-v1" title="Build A Queen, Session 2: 1">1</td><td class="hc-v0 hc-gap" title="Pizza Ready!, Session 1: 0">0</td><td class="hc-v0" title="Pizza Ready!, Session 2: 0">0</td></tr>
<tr class="hc-total"><th class="hc-row" scope="row">Total</th><td>2</td><td class="hc-up">9</td><td class="hc-gap">3</td><td class="hc-up">8</td><td class="hc-gap">2</td><td class="hc-up">7</td></tr>
</tbody>
</table>
</div>
<div class="hc-legend"><span><span class="hc-chip hc-v0">0</span>no problem</span><span><span class="hc-chip hc-v1">1</span>cosmetic</span><span><span class="hc-chip hc-v2">2</span>minor</span><span><span class="hc-chip hc-v3">3</span>major</span><span><span class="hc-chip hc-v4">4</span>catastrophe (none observed)</span><span>S1 = first 15 minutes · S2 = day 3</span></div>

<p class="hc-jumps"><strong>Biggest jumps from session 1 to session 2:</strong> Pizza Ready! H10 0 → 3 (grinding replaces failure), Build A Queen H6 1 → 3 (ad offers crowd the screen), Race Master 3D H6 and H9 0 → 2 (icon clutter and an ad-gated cosmetic wall). Not one score improved between sessions.</p>


## How I Use This as a Product Person

Before a prototype goes to a paid CPI test, I run a short version of the scorecard. It takes an afternoon and costs nothing next to a failed test.

<ol class="hc-check">
<li><strong>Play it cold for 15 minutes.</strong> Fresh install, nobody explaining anything. Score H1, H2, H4 and H6. Anything at 3 or above gets fixed before the build goes near an ad network.</li>
<li><strong>Find the 3-second clip.</strong> Record ordinary play and look for a moment that is funny, spectacular or oddly satisfying (H11). If I can't cut one, the creative team can't either.</li>
<li><strong>Count decisions, not taps.</strong> How many conscious choices per minute does the core loop ask for (H8)? Reflexes and automation wear well over time, while constant A-or-B choices wear players out.</li>
<li><strong>Come back on day 3.</strong> Replay after 48–72 hours or past level 10. Note where the economy slows down (H9, H10) and how crowded the home screen and the start button area have become (H6, H3).</li>
<li><strong>Make the friction a decision.</strong> Some friction in session 2 is a monetization lever, not a bug. Write down where it sits and how strong it is. Check that players can read it as a natural result of growth rather than an arbitrary wall, and keep it away from the first session.</li>
<li><strong>Turn scores into test hypotheses.</strong> Link each flagged heuristic to the metric it should move: H2 and H11 to CPI, H4 and H7 to D1, H9 and H10 to D3/D7 and LTV. The market test then checks specific bets instead of asking "is it fun?".</li>
</ol>

The scorecard doesn't replace market data. It makes sure the money spent on market data is testing the concept and not a fixable onboarding mistake.


## Downloads

<a class="hc-dl" href="{{ '/assets/images/thesis/hyper-casual-playability-scorecard.pdf' | relative_url }}" target="_blank">Blank scorecard (PDF, 1 page)</a>

A printable A4 sheet with all 11 heuristics, a one-line check for each, S1/S2 severity columns and the severity key.

<!-- Full thesis PDF: add a link here once publication of the thesis PDF is confirmed. -->
