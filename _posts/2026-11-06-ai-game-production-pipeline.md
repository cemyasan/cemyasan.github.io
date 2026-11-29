---
title: "AI-Assisted Game Production Pipeline"
excerpt: "How I shipped a team-sized mobile game alone: coding agents working inside a well-structured Unity codebase, AI content, audio and localization tools with deterministic checks, an automated ad-creative factory, and reusable packages that make new prototypes fast."
header:
  teaser: /assets/images/word-sort/icon-ai.jpg
categories:
  - Portfolio
tags:
  - AI Pipeline
  - Unity
  - Editor Tools
  - Automation
  - Localization
  - UA Creatives
---

> **Tech:** Claude Code, Gemini, Cursor, Unity CLI / MCP, Unity Editor tooling (C#), Claude / Gemini / OpenAI structured-output APIs, ComfyUI, ElevenLabs, Python, Remotion

## TL;DR

<div class="tldr" markdown="1">
**What:** The pipeline that let one developer ship a game with a small team's scope.

- **How:** coding agents with project rules and memory that drive the live Unity Editor, plus AI tools for icons, translation, sound effects, ASO and ad creatives.
- **Guardrail:** AI produces volume, deterministic tools check it (a level solver, validators, tests, review tags), and I make the decisions.
- **Payoff:** 193 illustrated categories, 17 languages and 60 ad variants, and new prototypes start from packages with the whole stack in place.
</div>

## Why a Pipeline

[Word Sort - Block Puzzle]({{ '/portfolio/word-sort-block-puzzle/' | relative_url }}) has the scope of a small-team game: 150 levels, 193 word categories with illustrated icons, 17 languages, a full meta layer, a backend, store listings in every language and a set of video ads. I built it alone. The pipeline around it had two goals:

1. **A well-engineered base that makes new features cheap**, for me and for AI coding agents.
2. **Automating the repetitive production work** (content, translation, audio, store assets, ad creatives) so that new prototypes can be built and tested quickly.

My rule throughout was simple: **AI produces volume, deterministic tools check it, and I make the decisions.**

## 1. Coding Agents in a Codebase Built for Them

- Coding agents (Claude Code, plus Gemini and Cursor) work in the project with **rules files and a persistent project memory**: architecture decisions, engine constraints and hard-won gotchas are written down once and loaded into every session, so the agents don't re-learn them or repeat the same mistakes.
- Agents drive the **live Unity Editor** through the Unity CLI and MCP: running C# in the editor, inspecting scenes, compiling per platform and reading logs. That closes the loop between writing code and checking it in the engine.
- The architecture is deliberately agent-friendly: small assembly definitions, interface-first services with local fallbacks, a README per module, and a test suite (338 EditMode cases) that acts as a guardrail. The same properties make the code easy for a human team to work in.
- I stayed the lead: I set the architecture, reviewed the changes, and decided what shipped.

## 2. Content: Categories and Icons

- Every word category is a JSON manifest: words, localization keys, and for picture entries a short prompt describing *what* the object is.
- The in-editor **Category Editor** generates the icons through a **ComfyUI** workflow. Art style comes from one shared prompt template, so all 193 categories stay visually consistent, and each kept icon's seed is written back so it can be reproduced.
- The manifests are the source of truth. The Unity assets are generated from them, never edited by hand.

<img src="{{ '/assets/images/word-sort/02_categories.jpg' | relative_url }}" alt="Word categories with generated icons" width="45%">

## 3. Localization Into 17 Languages

- Shell and Python scripts drive the open Unity Editor to **export the source strings with reference translations, import the results, and verify them**, including font glyph coverage for every locale and right-to-left handling for Arabic.
- Translations are produced by AI against a written glossary and per-language rules (formality, script, plural forms). Every machine translation is **tagged for review**, and an editor report lists exactly what still needs a native speaker. Nothing is silently passed off as reviewed.
- A shared README carries the workflow, status table and gotchas, so the work can continue on any machine, by me or by an agent.

## 4. Editor-Side AI Providers and Audio

- A small **provider layer** inside the Unity Editor talks to Claude, Gemini and OpenAI with **strict JSON-schema structured output**, retries, model listing and a connection test. API keys stay outside the project assets.
- The **SFX tool** generates sound effects with ElevenLabs, searches a sound library, and runs a DSP processing chain, so placeholder audio becomes shippable audio inside the editor.

## 5. Level Design With a Solver as the Referee

- Levels are hand-designed in a custom Level Editor, but a **Python rule engine and solver** checks them: it models the game's delivery rules, checks the design rules learned from playtests, and proves each board can be completed.
- This is the "deterministic check" half of the pipeline. Generated or edited content has to pass a validator before it is trusted.

## 6. Store Presence and Ad Creatives

- **ASO:** keyword analysis with an AI agent, turned into store listings and App Store keyword sets for 17 languages.
- **Screenshots:** an editor tool captures every device size in every language, and a Python compositor adds localized captions (with proper Arabic shaping).
- **Ad-creative factory:** an editor mode autoplays a level through the real input path (a lookahead move planner) and records it. A Remotion project then renders **5 ad concepts × 2 hooks × 2 languages × 3 aspect ratios = 60 videos**, packaged with headlines and descriptions for Google Ads App campaigns.

<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-satisfying.mp4' | relative_url }}" type="video/mp4">
</video>
<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-lvl1v100.mp4' | relative_url }}" type="video/mp4">
</video>
<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-fail.mp4' | relative_url }}" type="video/mp4">
</video>

## 7. Faster Prototypes: The Codebase as Packages

- The Word Sort codebase is split into six layered UPM packages (`tween → core → services → metagame`, plus a UGS backend package and a UI skin tool).
- A new prototype starts with save, panels, tutorials, audio, ads, analytics, IAP, auth, cloud save, leaderboards, economy, season pass and all the editor tooling already working. Only the core loop has to be built.
- The agent instructions and module READMEs travel with the packages, so the agents are productive in a new project from the first session.

## What I Learned

- **AI multiplies output only when the base is solid.** Clear module boundaries, interfaces and tests did more for agent productivity than any prompt.
- **Every AI step needs a cheap check.** A solver for levels, glyph and key checks for translations, compile checks per platform, review tags for anything a human hasn't seen.
- **Write the knowledge down.** Rules files, memory notes and READMEs turned one-off fixes into permanent improvements.

---
