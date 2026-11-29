---
title: "Word Sort - Block Puzzle — Product Case Study"
excerpt: "Taking a hybrid-casual puzzle from market bet to a paid UA test as the only person on the project: product decisions, monetization design, a low-budget Google Ads test in Brazil, and an honest read of the results."
permalink: /product/word-sort-block-puzzle/
hidden: true
order: 1
header:
  teaser: /assets/images/word-sort/icon-main.jpg
categories:
  - Product
tags:
  - Product Management
  - Hybrid-casual
  - Monetization
  - User Acquisition
  - Google Ads
---

> **Role:** Product owner, designer and sole developer · **Platforms:** iOS & Android · **Engineering side:** [technical case study]({{ '/portfolio/word-sort-block-puzzle/' | relative_url }})

## TL;DR

<div class="tldr" markdown="1">
**What:** I took Word Sort from a market bet to a live store release and a paid user-acquisition test, as the only person on the project.

- **The bet:** combine two genres that were both popular at the time, block puzzles and word association.
- **The test:** a small Google Ads App campaign on Android in Brazil. Installs were cheap, and the best video brought in installs at about 5 TRY each.
- **The finding:** acquisition wasn't the problem, retention was. Day-1 retention came in around 10%, far below what a casual puzzle needs. The next work belongs in the first session, not in the ads.
</div>

<img src="{{ '/assets/images/word-sort/01_sort.jpg' | relative_url }}" alt="Word Sort gameplay" width="32%"> <img src="{{ '/assets/images/word-sort/05_powerups.jpg' | relative_url }}" alt="Power-ups" width="32%"> <img src="{{ '/assets/images/word-sort/06_areas.jpg' | relative_url }}" alt="World areas meta" width="32%">

## The Bet

Block puzzles and word-association games were both popular categories. Block puzzles bring a relaxing, spatial core loop; word games bring a "train your brain" feel. Word Sort combines the two: sheets of paper carrying words and pictures sit on sliding blocks, and the player drags blocks so every sheet reaches the tube of its category.

## Product Decisions

| Decision | Why |
|---|---|
| **The timer is the only way to fail.** No move limit, no score. | Free movement makes the game less punishing: players can experiment and try again without being counted down per move. |
| **IAP-led monetization.** Interstitials only from level 15, with a 180-second cooldown; no banners; rewarded ads for extras. | Follows the modern hybrid-casual puzzle model. Interstitials exist just enough to show that ads are there, not to carry revenue. Revenue is aimed at IAP, and the IAP bundles remove ads. |
| **One-time premium season pass**, alongside coin packs and bundles. | Gives committed players a clear, permanent purchase instead of a recurring one. |
| **Paced unlocks.** Power-ups at levels 10, 16, 19 and 25; streak at 30, leaderboards at 35, season pass at 40, teams at 50. | "There is always something coming": every few levels the player gets a new tool or system to look forward to. |
| **Difficulty from the board, not the clock.** | Playtests drove many level adjustments. When the difficulty curve calls for a hard level, the challenge comes from the puzzle itself; the time limit doesn't have to be tight as well. |
| **17 languages at launch**, with localized store listings and keyword sets. | Cheap reach for a game whose content is words: one build, many markets. ASO keyword analysis was done with an AI agent. |

### Thesis principles in practice

The design follows the playability framework from my [master's thesis]({{ '/research/' | relative_url }}):

- **Instant learnability (H2):** the first level teaches the game through a guided drag with an animated hand.
- **Satisfying fail state (H10):** running out of time offers a continue with extra time or a retry, rather than a dead end, and free movement means players are never stuck.
- **Shareable moments (H11):** the game was built so that ad footage comes straight out of gameplay. The ad pipeline records real levels automatically.

## Go-to-Market Test

**Why Android in Brazil:** installs there are cheap, Brazilian player behaviour is a reasonable proxy for US players, and the main goal was to get real player data early, before spending more.

- **Campaign:** Google Ads App campaign optimized for installs, on a budget of about $100 ($10 a day).
- **Creatives:** raw gameplay videos with popular hook labels on them, plus static image ads, all in Portuguese. Before making them, I had an AI agent search the ad libraries for long-running ads of similar games and used those as inspiration.
- **Text assets:** five Portuguese headlines and five descriptions, each testing a different angle (brain training, challenge, relaxation, the category mechanic, playing offline).

<img src="{{ '/assets/images/word-sort/ad-iq-pt-1x1.jpg' | relative_url }}" alt="Image ad: Can you clear this board?" width="40%"> <img src="{{ '/assets/images/word-sort/ad-hard-pt-1x1.jpg' | relative_url }}" alt="Image ad: Can you beat this very hard level?" width="40%">

<video autoplay playsinline muted loop preload="metadata" width="32%">
  <source src="{{ '/assets/videos/word-sort/ad-lvl1v100.mp4' | relative_url }}" type="video/mp4">
</video>

*Image ads from the test, and an example video concept (English version).*

## Results

From the Google Ads asset report. Costs are in Turkish lira, the ad account's currency. An install is credited to every asset in the ad that served it, so the rows don't add up to campaign totals.

**Video:** Google put almost all video delivery behind one video, which it rated *Best*: about 14,000 impressions, 1.3% CTR, **172 installs at 5.05 TRY each**. The other videos got only a few hundred impressions each and were rated *Low*.

**Headlines**

| Headline (English) | Rating | CTR | Installs | Cost / install |
|---|---|---|---|---|
| *Treine seu cérebro* (Train your brain) | Best | 6.65% | 27 | 9.48 |
| *Organize palavras e vença* (Sort words and win) | Good | 6.12% | 19 | 6.74 |
| *Relaxe organizando palavras* (Relax by sorting words) | Good | 5.48% | 22 | 6.84 |
| *Quebra-cabeça de palavras* (Word puzzle) | Good | 3.25% | 12 | 5.93 |
| *Você passa do nível 100?* (Can you beat level 100?) | Good | 3.21% | 11 | 10.30 |

**Descriptions**

| Description (English) | CTR | Installs | Cost / install |
|---|---|---|---|
| Lots of levels, from easy to very hard. How far can you get? | 5.45% | 20 | **4.23** |
| Months, animals, foods and more: sort every word before time runs out. | 4.24% | 7 | 12.75 |
| Drag the word blocks to the right category and clear the board. Play free. | 4.11% | 13 | 6.99 |
| Play offline whenever you want. No Wi-Fi? No problem. | 3.78% | 13 | 6.11 |
| Relax and exercise your mind with an easy-to-learn, hard-to-master word game. | 3.42% | 12 | 8.18 |

**Images:** static images had very high click-through (20–56% CTR) on small volume. The best one brought 16 installs at 6.94 TRY each.

**Retention:** day-1 retention was about **10%**.

## Reading the Numbers

- **Acquisition was cheap enough.** The test bought installs at a few lira each, so cost of acquisition was not what held the game back.
- **Challenge and brain-training angles won.** "How far can you get?" was the cheapest description per install, and "Train your brain" was the only headline rated *Best*. Explaining the category mechanic in the ad text did worse.
- **One video took nearly all the delivery.** App campaigns concentrate spend on an early winner, so the other video concepts never got a fair test. A proper creative test needs separate ad groups or a creative-testing setup.
- **No in-app actions were reported**, so the campaign could only optimize for installs, not for players who keep playing. Connecting a level-progress conversion is a prerequisite for the next test.
- **Retention is the real constraint.** At around 10% D1, most players don't come back after the first day, so better ads would only buy more players who leave. The next step is in the first session: onboarding, the first few levels, and how quickly the core loop becomes satisfying.

---
