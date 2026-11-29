---
title: "Word Sort - Block Puzzle — Solo Developer & Tech Lead"
excerpt: "Designed, built and shipped a hybrid-casual puzzle game on iOS and Android on my own: modular VContainer architecture, custom paper shaders, UGS backend, LiveOps meta systems, 17 languages, CI, and an AI-assisted production pipeline."
header:
  teaser: /assets/images/word-sort/icon-main.jpg
categories:
  - Portfolio
tags:
  - Unity 6
  - C#
  - Mobile
  - Hybrid-casual
  - Architecture
  - UGS
  - Editor Tools
  - AI Pipeline
---

> **Tech:** Unity 6 (URP), C#, VContainer, UniTask, Addressables, Unity Localization, Unity IAP, Unity Gaming Services (Auth, Cloud Save, Leaderboards, Cloud Code), AdMob mediation, Firebase, GameAnalytics, Meta SDK, GitLab CI, Python, Remotion

## TL;DR

<div class="tldr" markdown="1">
**What:** A hybrid-casual word-sorting puzzle I designed, built and shipped alone on iOS and Android.

- **Scope:** ~106k lines of C#, 150 levels, 193 word categories, 17 languages, a full meta layer, a backend, ads and IAP.
- **Architecture:** VContainer scopes, a builder pipeline for levels, and online services that can each be swapped or removed with a local fallback. The codebase was later split into 6 reusable packages.
- **Highlights:** a [fully data-driven architecture]({{ '/portfolio/data-driven-content-architecture/' | relative_url }}) (all-Addressables content, dynamic IDs, config-driven gameplay and LiveOps), saves that survive level reorders, leaderboard boards created on demand by Cloud Code, and CI on a self-hosted Mac.
</div>

## Project Overview

<img src="{{ '/assets/images/word-sort/01_sort.jpg' | relative_url }}" alt="Word Sort gameplay: sort paper sheets into their category tubes" width="32%"> <img src="{{ '/assets/images/word-sort/04_twists.jpg' | relative_url }}" alt="Level mechanics" width="32%"> <img src="{{ '/assets/images/word-sort/05_powerups.jpg' | relative_url }}" alt="Power-ups" width="32%">

**Studio:** Independent (self-published)<br>
**Team Size:** 1, plus an AI-assisted pipeline<br>
**Role:** Everything: product, design, engineering, content, store and UA<br>
**Platforms:** iOS & Android<br>
**Store Page:** <a href="{{ '/wordsort/' | relative_url }}" target="_blank">Word Sort - Block Puzzle</a>

*Word Sort - Block Puzzle* is a hybrid-casual sorting puzzle. Paper sheets carrying words and pictures are stacked on sliding blocks, and the player drags blocks so each sheet reaches the tube of its category before the timer runs out. I took it from the first prototype to a live product. This page covers the engineering. The product side (market analysis, economy design, UA tests and what the data said) is written up separately.

**At a glance**

| | |
|---|---|
| Game code | ~106k lines of C# (78k runtime, 28k editor tooling) |
| Modules | 22 assembly definitions, later split into 6 reusable UPM packages |
| Tests | 338 EditMode test cases |
| Content | 150 levels, 193 word categories, 20 world areas |
| Localization | 17 languages, including RTL Arabic and CJK |
| Live systems | Hearts, streaks, season pass, leaderboards, teams, shop & IAP, rewarded/interstitial ads |

## My Role

- Owned the whole technical stack: architecture, gameplay, rendering, backend services, monetization SDKs, analytics, build and release.
- Built the production tools that let one person produce the content: level and category editors, a level-curve solver and checker, a localization toolkit, a store-screenshot compositor and an ad-creative capture pipeline.
- Designed the codebase to be **removable and swappable at module level**: every online service has a local fallback, and the game can be stripped back to a pure offline build without code changes.
- Built an [AI-assisted production pipeline]({{ '/portfolio/ai-game-production-pipeline/' | relative_url }}) around the project, so feature work and new prototypes move at the speed of a small team.

<video autoplay playsinline muted loop preload="metadata" width="45%">
  <source src="{{ '/assets/videos/word-sort/gameplay-level12.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>
<video autoplay playsinline muted loop preload="metadata" width="45%">
  <source src="{{ '/assets/videos/word-sort/gameplay-level100.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Architecture: Scopes, Services and a Builder Pipeline

- **Dependency injection with VContainer.** A persistent root scope (set as the project's root lifetime scope, so it survives single-mode scene loads) holds cross-scene services: save, scenes, audio, economy, ads, analytics, auth. Each scene adds a child scope for scene-local objects such as the camera, the grid and the level loader.
- **Inverted control for levels.** The root `LevelManager` only *selects* a level (progress, Addressables load, resolved data). The scene's entry point pulls from it and hands the data to a scene-scoped `LevelLoader`. A root singleton never needs to reach into a scene.
- **Level building as a pipeline.** `LevelLoader` is a pure orchestrator over an inspector-ordered list of builders (blocks, obstacles, walls, ground). Walls and ground run their own post-processor chains, ending in mesh merging to keep draw calls low. Adding a level mechanic means adding a builder, not editing the loader.
- **Data-driven content.** Levels, panels, scenes, art and locales load through Addressables, every identifier is a dynamic `GameId`, and gameplay and LiveOps rules live in config assets. Full write-up: [Data-Driven Content Architecture]({{ '/portfolio/data-driven-content-architecture/' | relative_url }}).
- **Async boot.** Systems implement an async-init interface and boot in order with UniTask. Nothing on the critical path waits for the network.

<div style="overflow-x:auto">
<svg viewBox="0 0 720 230" width="100%" role="img" aria-label="Root scope with services; scene scope with LevelLoader running builders" style="max-width:720px;min-width:560px;font:13px sans-serif">
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <rect x="10" y="10" width="330" height="210" rx="8"/>
    <rect x="380" y="10" width="330" height="210" rx="8"/>
    <rect x="30" y="60" width="140" height="34" rx="5"/><rect x="185" y="60" width="140" height="34" rx="5"/>
    <rect x="30" y="104" width="140" height="34" rx="5"/><rect x="185" y="104" width="140" height="34" rx="5"/>
    <rect x="30" y="148" width="295" height="34" rx="5"/>
    <rect x="400" y="60" width="290" height="34" rx="5"/>
    <rect x="400" y="120" width="65" height="44" rx="5"/><rect x="473" y="120" width="65" height="44" rx="5"/>
    <rect x="546" y="120" width="65" height="44" rx="5"/><rect x="619" y="120" width="71" height="44" rx="5"/>
    <path d="M325 165 C 360 165, 360 77, 400 77"/>
    <path d="M545 94 L545 118"/>
  </g>
  <g fill="currentColor">
    <text x="20" y="38" font-weight="bold">Root scope (persistent)</text>
    <text x="390" y="38" font-weight="bold">Game scene scope (child)</text>
    <text x="40" y="82">Save / Cloud Save</text><text x="195" y="82">Economy &amp; Meta</text>
    <text x="40" y="126">Ads / IAP</text><text x="195" y="126">Analytics / Consent</text>
    <text x="40" y="170">LevelManager — selection &amp; loading only</text>
    <text x="410" y="82">Entry point → LevelLoader (orchestrator)</text>
    <text x="410" y="146">Blocks</text><text x="481" y="146">Obstacles</text><text x="556" y="146">Walls</text><text x="628" y="146">Ground</text>
    <text x="400" y="200">builders → post-processors → mesh merge</text>
  </g>
</svg>
</div>

## Rendering: Rolling Paper That Carries Its Text

- The signature effect is a paper sheet that **curls into a spiral** as it slides into a tube. I wrote it as a vertex deformation (an exponential spiral around the sheet's width axis) added to an isolated copy of the lit OmniShade core, with normals and tangents rotated so lighting stays correct and two-sided lighting for the curled underside. The asset-store shader files stay untouched and update-safe.
- The words on the paper are TextMeshPro text. To keep glyphs glued to the sheet, the paper shader and a custom **TMP spiral shader** include the same HLSL deformation function. The position math is identical by construction, not copied by hand.
- At runtime the roll is driven by a single material property through a small scroll abstraction that works for both mesh renderers and text.

## Saves That Survive Content Changes

- Versioned save format with migrations, persisted through a generic `SaveManager<T>` with file and PlayerPrefs storage.
- **Level reorders without breaking players.** Progress is stored by position, so rebalancing the level order is safe: players keep their level number. Each level carries a GUID and a content fingerprint baked at build time, and a saved mid-level board is dropped only if it was made on a different level or an older version of it.
- **Cloud Save with merge rules.** Snapshots merge so device settings stay local while entitlements (No-Ads, premium pass, purchases) are unioned. A restore applies through an in-app soft restart that tears down and rebuilds the root scope cleanly.

## Online Services: Pluggable by Design

- **Authentication** is an interface with a local null-object default, a simulated backend for editor testing, and a UGS backend. Providers are one per store (Google Play Games on Android, Sign in with Apple on iOS), each in its own platform-gated assembly. Boot never waits on sign-in.
- **Leaderboards**: global and per-country boards ranked by highest level, top 1000 in a single call. Unity's service has no country filter, so each country gets its own board, **created on demand by a Cloud Code script** the first time someone from that country submits a score. That kept server compute inside the free tier.
- **Teams** (heart requests, weekly chest) are built on Cloud Code too.
- Every service module can be removed: delete its config and the game falls back to the local implementation.

## Monetization, Analytics & Consent

- **Ads:** AdMob with Liftoff and Unity Ads mediation. Rewarded and interstitial placements are data-driven (start level, cooldown, reset after a rewarded view), with retry-with-backoff on failed loads.
- **IAP:** Unity IAP catalog with consumable bundles, non-consumable No-Ads, and a hidden one-time premium season pass with restore support.
- **Analytics:** a provider-agnostic analytics layer fanning out to GameAnalytics (design dashboard), Firebase (Crashlytics, ad LTV, Google Ads conversions) and Meta (install campaigns). It covers progression, resource sources and sinks, ad and IAP events, and level abandon reasons.
- **Privacy:** Google UMP consent, iOS App Tracking Transparency, TCF string reading and Google Consent Mode v2, all off by default until consent. Meta events stay off in GDPR regions.

## Production Tooling

Full write-up with screenshots: [Editor Tooling & Build Automation]({{ '/portfolio/editor-tooling-build-automation/' | relative_url }}).

- **Level Editor and Category Editor** inside Unity, with validation of shape, tube and rotation rules that would otherwise produce unwinnable levels.
- **Level-curve toolkit** (Python): a rule engine, a solver and an authoring search that check every level against the engine's constraints and the design rules learned from playtests.
- **Localization toolkit**: scripts that drive the open Unity Editor from the command line to export, add, verify and re-import languages, plus glyph-coverage checks for 17 locales.
- **Store screenshot system**: an in-editor screenshot taker for every device size and language, and a Python compositor that adds localized captions, with correct Arabic shaping.
- **Ad Capture**: an editor mode that autoplays a level through the real input path (a multi-move lookahead planner) and records it with Unity Recorder, feeding a Remotion project that renders ad-creative variants.
- **Pipeline Build window and CI**: build-size analysis, signing checks and device install in the editor, plus GitLab CI jobs on a self-hosted Mac runner with automated Android keystore and iOS signing.

<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-satisfying.mp4' | relative_url }}" type="video/mp4">
</video>
<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-lvl1v100.mp4' | relative_url }}" type="video/mp4">
</video>
<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-fail.mp4' | relative_url }}" type="video/mp4">
</video>

*Ad creatives rendered from autoplayed gameplay captures.*

## Decoupling Into Reusable Packages

Once the game was live, I split the Word Sort codebase into **six embedded UPM packages** (about 84k lines), so the next game starts with the whole meta, services and tooling stack already in place and only the core loop needs building.

- **Strict layering:** `tween → core → services → metagame`. A package may only reference packages to its left, and the assembly definitions enforce it.
- **`core`**: DI bootstrapping through a single installer, save, scene routing, the panel framework, onboarding/tutorials, audio, haptics, FX, and the editor tooling (build pipeline and CI entry points, Addressables, screenshots, AI providers). It has no backend or meta dependencies.
- **`services`**: ads, analytics, auth, cloud save, leaderboards, teams, IAP, localization, notifications. Vendor backends live in a separate **`services.ugs`** package, so the backend can be swapped.
- **`metagame`**: wallet and hearts, rewards, feature unlocks, shop, season pass, streak, lucky spin, profile and cloud sync, together with their panels.
- **`tween`**: a backend-agnostic tweening API. The DOTween backend compiles only when DOTween is installed, so no other package references DOTween.
- **`uiskin`**: an editor tool that renders theme JSON into 9-slice skins and USS classes for UI Toolkit.
- The debug menu became a framework in `core`, with each package registering its own pages. It compiles only in the editor and development builds. Optional dependencies (Addressables, Localization) are gated by version defines.

<div style="overflow-x:auto">
<svg viewBox="0 0 720 90" width="100%" role="img" aria-label="Package layering: tween, core, services (+ugs), metagame, game" style="max-width:720px;min-width:560px;font:13px sans-serif">
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <rect x="5" y="20" width="100" height="40" rx="6"/><rect x="140" y="20" width="100" height="40" rx="6"/>
    <rect x="275" y="20" width="120" height="40" rx="6"/><rect x="430" y="20" width="120" height="40" rx="6"/>
    <rect x="585" y="20" width="130" height="40" rx="6" stroke-dasharray="4 3"/>
    <path d="M105 40 H138 M240 40 H273 M395 40 H428 M550 40 H583"/>
  </g>
  <g fill="currentColor" text-anchor="middle">
    <text x="55" y="45">tween</text><text x="190" y="45">core</text>
    <text x="335" y="45">services (+ugs)</text><text x="490" y="45">metagame</text><text x="650" y="45">game code</text>
    <text x="360" y="82" font-size="12">each layer depends only on the layers to its left</text>
  </g>
</svg>
</div>

## Quality

- 338 EditMode test cases covering sync policies, save locking, name filtering, teams logic, ad placement rules and UI layout helpers.
- An in-game debug menu (uGUI, since the project is Input System-only) with pages contributed by each module and a log console, usable on device builds.
- Platform-specific compile checks for each provider assembly before shipping.

*Product side of this project: [product case study →]({{ '/product/word-sort-block-puzzle/' | relative_url }})*

---
