---
title: "Data-Driven Content Architecture — Addressables & Dynamic IDs"
excerpt: "Everything in Word Sort is data: an all-Addressables content pipeline with decoupled groups and automated atlases, a dynamic GameId system that replaces enums across packages, and ~65 ScriptableObject config types that let gameplay and LiveOps change without code."
header:
  teaser: /assets/images/word-sort/icon-data.jpg
categories:
  - Portfolio
tags:
  - Unity
  - Addressables
  - Data-Driven Design
  - ScriptableObjects
  - Editor Tools
  - Architecture
---

> **Tech:** Unity 6, Addressables, ScriptableObjects, `[SerializeReference]`, UI Toolkit editor tooling, UniTask, VContainer

## TL;DR

<div class="tldr" markdown="1">
**What:** Everything in Word Sort is data: content, identifiers, tuning and LiveOps rules.

- **Addressables:** 29 decoupled groups and 602 entries, loaded on demand and released, with automated atlases, duplicate analysis and a layout ready for remote content.
- **Dynamic IDs:** a `GameId` (category + value) replaces enums. It is safe to rename, managed in an editor window, and lets each package declare its own IDs.
- **Configuration:** ~65 ScriptableObject types drive levels, unlocks, ads, shop, season pass and tutorials, with validators and bakers guarding the data.
</div>

## Project Overview

**Project:** [Word Sort - Block Puzzle]({{ '/portfolio/word-sort-block-puzzle/' | relative_url }}), also extracted into reusable packages<br>
**Role:** Solo developer / technical lead<br>
**Focus:** Content pipeline, ID system, configuration architecture, editor tooling

In Word Sort, **content and tuning are data, not code**. Levels, panels, scenes, art, locales, IDs, economy, ads, unlocks, tutorials and LiveOps rules all live in assets that are loaded on demand and edited in tools. A designer (or I, wearing the designer hat) can change what the game does without opening a C# file, and the code stays small, generic and reusable across games.

**At a glance**

| | |
|---|---|
| Addressables | 29 groups, 602 entries, decoupled by feature and lifetime |
| Dynamic IDs | 11 categories, 114 IDs, one editor window |
| Config types | ~65 ScriptableObject types |
| Content assets | 150 levels, 200 word categories, 20 areas, 13 tutorials |

## 1. An All-Addressables Content Pipeline

Everything heavy is loaded on demand and released when it's no longer needed:

- **Levels:** the level list is a sequence of `AssetReference<LevelData>`. Only one level is held in memory at a time, and the previous one is released before the next loads.
- **Panels:** every UI panel is an Addressable prefab, instantiated when opened and released on close. Cancelling an open mid-load releases the instance instead of leaking it.
- **Scenes:** scenes are resolved by ID through a scene-loader asset that is itself Addressable.
- **Area art:** 2048 px landscapes are loaded through a **reference-counted cache**, so concurrent requests share one handle and memory is freed when the last user lets go.
- **Sprite atlases:** atlases are excluded from the build and **late-bound** from Addressables when Unity requests them, so they ship once inside the right bundle.
- **Localization:** 17 locales and their string tables are Addressable, one group per language.

```csharp
var instance = await Addressables.InstantiateAsync(reference, parent);
if (ct.IsCancellationRequested)
{
    Addressables.ReleaseInstance(instance);   // no leaked panels on cancelled opens
    ct.ThrowIfCancellationRequested();
}
```

### Decoupled groups, ready for remote content

- Groups are split **by feature and by load lifetime**: Levels, Areas, Scenes, UI-Core, UI-Modals, UI-Shared, Shaders-Shared, Configs-Loaders, and one string-table group per language.
- Shared sprites, fonts, shaders and materials are pulled into a **UI-Shared** group, so no bundle carries its own duplicate copy.
- Game groups use the **static content-update** setting with LZ4 compression. That is the structure a remote content update needs: moving levels, areas or a language pack to a CDN needs a remote load path, a remote catalog and an update check at boot, not a refactor. The current release ships the bundles locally.

### Tooling that keeps it that way

Addressables projects drift into duplicated assets and mystery bundles unless the rules are enforced. I built the enforcement into the editor:

- **Group organizer:** ordered, data-defined rules (by extension or path) assign every entry to the right group and create missing groups with the right settings. One click turns a messy default group into the intended layout.
- **Sprite-atlas automation:** scans the sprite dependencies of every UI prefab, classifies each sprite as shared, core-only or modal-only, rebuilds the three UI atlases, and moves shared assets to UI-Shared. Sprites with incompatible shaders or oversized textures are skipped automatically.
- **Addressables Helper window:** groups and bundle overview, atlas sync/pack, and a **duplicate-dependency analyzer**.
- **Build integration:** the build pipeline (in the editor and on CI) syncs atlases, builds player content, and prints a **bundle-size report** per bundle and per asset, including implicit dependencies. The core build code talks to Addressables only through a hook interface, so the same build tool still works in projects without Addressables.

## 2. A Dynamic GameId System Instead of Enums

<img src="{{ '/assets/images/data-driven/game-id-editor.jpg' | relative_url }}" alt="Game ID Editor window with categories such as Panels, Scene, Currency, FX and LevelMechanic" width="60%">

Enums are the usual way to name panels, currencies, sound effects or features, and they break down quickly: every new value is a code change, reordering an enum silently corrupts serialized data, and a shared package can't add values to a game's enum.

So every identifier in the game is a **`GameId`**: a pair of integers, *category* and *value*.

```csharp
[Serializable]
public struct GameId : IEquatable<GameId>
{
    public int categoryId;
    public int idValue;
}
```

- **Game ID Editor** (shown above): categories such as Panels, Scene, Currency, FX, LevelMechanic, PowerUp, Tutorial, Sfx, Music and MetaFeature, each with named numeric IDs. It rejects duplicates and suggests the next free value.
- **Inspector dropdowns:** any `GameId` field shows a `Category/Name` popup, and an attribute narrows it to the right category.
- **Serialization-safe:** assets store only the two integers. Renaming an ID or a category changes no serialized data, and the name database is editor-only, so the runtime never pays for it.
- **IDs are keys into data:** panel ID → Addressable prefab, scene ID → scene reference, Sfx/Music ID → audio clip, FX ID → effect pool, currency ID → economy entry, feature ID → unlock definition, power-up ID → shop product. Save data stores IDs too.

```csharp
[SerializeField, GameIdCategory("Panels")]
private SerializedDictionary<GameId, AssetReferenceGameObject> panels;
```

### Why it matters for decoupling

When the codebase was split into packages, enums would have forced one central type that every package depends on. With `GameId`, **each package declares its own IDs** inside a reserved range of a shared category: the core package reserves the Panels category, values 1–99 belong to shared packages, and 100+ belong to the game. The meta-game package can define *Settings* or *Shop* panels without knowing anything about the game that uses it.

```csharp
// metagame package: declares its own panel IDs in core's shared range
public static readonly GameId Settings = new(CorePanelId.Category, 2);
```

## 3. Gameplay and LiveOps as Configuration

About **65 ScriptableObject types** describe how the game behaves. A few examples of what changes without code:

- **Levels:** sequence, loop start and seed for endless play after the hand-made levels, difficulty and rewards.
- **Feature unlocks:** every power-up, level mechanic and meta feature is a definition asset with its ID, icon, localized texts and **unlock level**.
- **Monetization:** ad placements (interstitial on complete/fail/restart, cooldowns, reset after rewarded), the shop catalog (products, prices, badges, contents, daily free coins), the season pass (season length, points, tiers, premium product), streaks, lucky spin, welcome rewards, menu offers, hearts.
- **Economy:** currencies with IDs, icons and starting balances.
- **Tutorials:** each tutorial is a list of polymorphic triggers and steps (`[SerializeReference]`), with priority and repeat rules, so new onboarding flows are authored, not coded.
- **Backends:** auth, cloud save, leaderboards and teams backends are swappable **module assets** (local, simulated or UGS).

### Content authored outside Unity, generated in

- **Word categories** are authored as JSON manifests and generated into Unity assets by the Category Editor, including AI-generated icons with reproducible seeds. The manifests are the source of truth, so content can be reviewed and diffed as text.
- New category names are checked against existing manifests, assets and localization tables (with case, accent and plural folding) to catch duplicates.

### Validators and bakers

Data-driven systems fail silently when the data is wrong, so the data is checked:

- `OnValidate` rules on the config assets (levels, areas, features, streak, pass, spin, rewards, settings).
- A **tutorial validator** catches mistakes that would otherwise only show up at runtime.
- A **level fingerprint baker** hashes each level so a mid-level save from an older version of a level is discarded safely.
- A **mechanic-unlock baker** precomputes the first level each mechanic appears in, so the game knows unlock points without loading every Addressable level at boot.

## Outcome

- **Content changes without code changes:** new levels, categories, panels, sounds, offers and unlock pacing are data edits.
- **Bounded memory:** one level, only the open panels, and ref-counted area art in memory at a time.
- **Remote-ready content layout** with no duplicate assets between bundles.
- **Reusable across games:** the ID system, loaders and tooling moved into shared packages unchanged, and a new game only adds its own IDs and data.

---
