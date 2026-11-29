---
title: "Editor Tooling & Build Automation"
excerpt: "The tools behind Word Sort: a validating Level Editor for hand-tuning levels, a one-click Pipeline Build Manager (atlases, Addressables, player, signing, size analysis), and batch-mode build entry points that make full CI automation on GitLab or GitHub possible."
header:
  teaser: /assets/images/word-sort/icon-tooling.jpg
categories:
  - Portfolio
tags:
  - Unity
  - Editor Tools
  - UI Toolkit
  - Build Pipeline
  - CI/CD
  - Addressables
---

> **Tech:** Unity Editor scripting (UI Toolkit, UXML/USS), C#, Addressables build API, BuildPipeline / BuildReport, Xcode project API, GitLab CI (self-hosted macOS runner), GameCI-ready batch mode

## TL;DR

<div class="tldr" markdown="1">
**What:** The tools that turned a solo project into a repeatable production line.

- **Level Editor:** hand-tune any level with a live validator that catches broken or unwinnable boards before they ship.
- **Pipeline Build Manager:** one click for atlases → Addressables → player, plus signing, artifact naming, versioning and size analysis.
- **CI:** the same pipeline runs headless through `-executeMethod` and environment variables, on GitLab with a self-hosted Mac today and portable to GitHub Actions or GameCI.
</div>

## Project Overview

**Project:** [Word Sort - Block Puzzle]({{ '/portfolio/word-sort-block-puzzle/' | relative_url }})<br>
**Role:** Solo developer / technical lead<br>
**Focus:** Content tools, build pipeline, release automation

With no team to hand work to, every repeated step had to become a tool. This page covers the two that mattered most: the **Level Editor**, used when a level needs to be built or tuned by hand, and the **Pipeline Build Manager**, which turns a release into one click locally and one command on CI. Both read and write the same [data-driven assets]({{ '/portfolio/data-driven-content-architecture/' | relative_url }}) the game runs on.

## Level Editor

<img src="{{ '/assets/images/tooling/level-editor.jpg' | relative_url }}" alt="Level Editor window: grid view, category slots, drop zones and validation log" width="100%">

Most levels start from the design rules and a Python solver, but the final pass is always by hand. The Level Editor (a UI Toolkit window) is where that happens:

- **Grid view:** paint the board, place blocks and obstacles, and see each category's tubes drawn on the edges of the board in the category's colour. Selecting a cell shows its details in a side panel.
- **Categories and drop zones:** assign word categories to slots, then define each tube by edge, start offset and length. Tubes can queue follow-up categories, and zones and blocks can carry level mechanics (frozen, axis-locked, layered papers and so on).
- **Level navigation and preview:** step through the level sequence, **spawn the level into the scene** with the real level builders to see it in-engine, and jump to the underlying asset.
- **Live validation log:** every edit re-runs the validator, which catches the mistakes that would otherwise ship as broken or unwinnable levels:
  - blocks, obstacles and tubes that go out of bounds, overlap each other or sit on void cells;
  - invalid or duplicated category and paper assignments, and follow-up tubes that reuse a category or have no papers to deliver;
  - axis-locked blocks that can never reach a tube on their axis;
  - frozen blocks and frozen zones that can't be broken with the papers available;
  - zone follow-up chains that conflict with other zones;
  - mechanics used in a level without a matching unlock definition;
  - a category reused in another level (as a warning, with the level named).
- **Stale data detection:** when the level sequence changes, the editor flags that the baked mechanic-unlock map is out of date and offers a one-click re-bake, so feature unlock announcements never point at the wrong level.

## Pipeline Build Manager

<img src="{{ '/assets/images/tooling/pipeline-build-window.jpg' | relative_url }}" alt="Pipeline Build Manager window with pipeline actions, platform output, Android signing, artifact naming and versioning" width="80%">

One editor window owns the whole release build:

- **Pipeline actions:** *Run Full Pipeline* syncs the sprite atlases, builds Addressables content, then builds the player. Each stage can also run on its own, and *Clean Artifacts* resets the build caches.
- **Platform and output:** target platform, Android App Bundle (`.aab`) for Google Play or an APK that can be installed straight to a connected device, and the output location.
- **Signing without friction:** the Android keystore can be registered and unlocked from the window, with status checks (file found, alias set, passwords in memory) and an optional local password cache. Passwords are cleared from Player Settings after the build. iOS builds get the team ID and automatic signing applied.
- **Artifact naming:** a configurable naming scheme (app name, version, build number, development/release suffix) with a live preview, so every build file is traceable to its version.
- **Versioning:** version name and build number in one place, with optional auto-increment after a successful build.
- **Build options:** development build, profiler autoconnect, deep profiling.
- **Size Analysis tab:** reads the player build report and the Addressables build layout to break down size **per bundle and per asset, including implicit dependencies**, cached so it survives script reloads. This is how oversized textures and duplicated assets get caught before they reach the store.

### iOS post-processing

A post-build processor makes the generated Xcode project build cleanly without manual edits: it patches the CocoaPods `Podfile` deployment target, sets signing and Swift build properties, adds the required capabilities, declares encryption exemption in `Info.plist` (no TestFlight compliance prompt), and writes the SKAdNetwork IDs.

## Full Automation Through CI

The window is a front-end over plain static build methods, so the **exact same pipeline runs headless**:

```bash
Unity -quit -batchmode -projectPath . \
      -executeMethod BuildCommand.BuildAndroid -logFile build-android.log
```

- **`BuildAndroid` / `BuildIOS`** build Addressables first (with atlas sync) and abort with a non-zero exit code if content fails, then build the player.
- **Configuration comes from environment variables:** `BUILD_NUMBER`, `BUILD_APP_BUNDLE`, `IOS_TEAM_ID`, `IOS_BUILD_PATH`, and the Android signing variables. The keystore can be passed as a **Base64 CI secret**, decoded to a temporary file at build time, so no signing material lives in the repository. Without credentials the build falls back to a debug keystore instead of failing.
- **GitLab CI** runs Android and iOS jobs on a **self-hosted macOS runner** (one machine builds both platforms at no cloud-minute cost) and keeps the `.aab`, the Xcode project and the logs as artifacts.
- Because the entry points are just `-executeMethod` calls with environment variables, the same pipeline drops into **GitHub Actions** or **GameCI** containers unchanged. Only the runner definition differs.

## Other Tools in the Kit

- **Game ID Editor** for the [dynamic ID system]({{ '/portfolio/data-driven-content-architecture/' | relative_url }}).
- **Category Editor** that generates category assets and AI icons from JSON manifests.
- **Addressables Helper** with group organizing, atlas automation and a duplicate-dependency analyzer.
- **Screenshot Taker** for every store device size and language, plus a caption compositor.
- **SFX tool** with AI sound generation, library search and a DSP chain.
- **Tutorial validator**, **Panel Spawner**, toolbar shortcuts, and an in-game **debug menu** usable on device builds.
- **Ad Capture**, which autoplays and records levels for [ad creatives]({{ '/portfolio/ai-game-production-pipeline/' | relative_url }}).

All of these now live in shared packages, so the next game starts with the full tool kit.

---
