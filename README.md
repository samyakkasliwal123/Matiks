# Matiks: Why Players Stop Coming Back

> **Product teardown** · Matiks, a competitive brain-games app from Bengaluru · December 2026

**Problem statement:** Matiks is growing fast, but only about 14% of its monthly users play on a given day. Find where players drop off, and what would bring them back.

**Outcome in one line:** The daily habit is strong until a streak breaks, and then nothing brings the player back. I propose **a welcome-back screen, a streak repair and a monthly plan**, each with an A/B test design.

📄 **[Full deck (PDF, 6 slides)](./Matiks_Teardown_Deck.pdf)**

![Cover](assets/slides/slide-01.jpg)

---

## Table of contents
1. [Product snapshot](#1-product-snapshot)
2. [Core loop](#2-core-loop)
3. [Funnel walkthrough](#3-funnel-walkthrough)
4. [Case study: how I drifted away](#4-case-study-how-i-drifted-away)
5. [Monetisation review](#5-monetisation-review)
6. [Competitor benchmark](#6-competitor-benchmark)
7. [Recommendations](#7-recommendations)
8. [Metrics plan](#8-metrics-plan)
9. [Limits and sources](#9-limits-and-sources)
10. [Skills demonstrated](#10-skills-demonstrated)

---

## 1. Product snapshot

| Item | Detail |
|---|---|
| What it is | Real-time 1-minute duels in maths, memory, puzzles and strategy, with ratings and leagues |
| Users | ~300,000 daily and 2.2 million monthly (September 2026), mostly in India |
| Funding | $10M pre-Series A led by General Catalyst (October 2026), $13.5M+ in total |
| How it earns | Matiks Pro subscription (in testing since October 2026) and in-game purchases |
| Who it is for | Competitive students and young professionals who want screen time that feels useful |

Daily users grew from 22,000 to over 300,000 during 2026. Fast growth brings in many one-time players, which also lowers the daily-to-monthly ratio, so 14% is a signal to investigate and not proof of a problem.

![The problem and the loop](assets/slides/slide-02.jpg)

## 2. Core loop

Pick a duel → play for a minute → get rewarded → come back tomorrow. The loop holds while the streak holds. After a missed day the streak returns to 0, and a lapsed player sees the same screen as an active one.

![Core loop](assets/core-loop.png)

## 3. Funnel walkthrough

| Stage | What works | Where people drop off |
|---|---|---|
| Joining | 4.6 rating, one-tap Google or Apple sign-in | No guest play on the web |
| First games | Practice against bots before real players | Not observed, as I already had an account |
| Regular play | Many modes, a rating per mode, leagues | Players can stay in 1 or 2 categories |
| **Coming back** | Streaks, 7 daily challenges, 3 daily quests, contests | **A broken streak returns to 0, with no way back** |
| Friends | Followers, messages, group play | The referral link is hidden in the footer |
| **Paying** | Every duel is free, so paying does not buy wins | **Only weekly or annual plans** |

## 4. Case study: how I drifted away

I was a regular player: **399 duels and a 12-day best streak**. My streak is now 0.

- I played mostly maths and memory, and barely touched the other two categories.
- When the streak broke, the only prompt was to start again from zero.
- 720 Pies, the in-app currency, sit unspent.
- I have 202 followers, but only 6 friends and no buddy streaks.

One account is not a dataset. This is a hypothesis to test, not a finding.

![Players and their journeys](assets/slides/slide-03.jpg)

## 5. Monetisation review

| Plan | Price (web, USD) | Cost over a year |
|---|---|---|
| Weekly | $6.99 | ~$363 |
| Annual | $47.99 first year, then $59.99 | $47.99 to $59.99 |
| Monthly | Not offered | – |

A year of weekly payments costs about six times the annual plan. Nothing fits a player who is interested but not ready to commit for a year. Pro also mostly rewards people who already play daily.

![Drop-offs, competitors and pricing](assets/slides/slide-04.jpg)

## 6. Competitor benchmark

| Capability | Matiks | Duolingo | Chess.com | Wordle |
|---|---|---|---|---|
| Daily streak | Yes, with shields | Yes, with streak freeze | Yes, for playing or learning | Yes |
| **Recover a missed day** | **Returns to 0** | Paid streak repair | Streak pauses before it ends | No |
| Play at different times | Not seen | Friend quests | Daily games | Compare results |
| One simple ritual | 10 daily tasks | One lesson | Daily puzzle | One puzzle |

## 7. Recommendations

| # | Change | Why it could work | Main measure | Watch |
|---|---|---|---|---|
| 1 | **Welcome-back screen** for players away 7+ days: an easy bot duel, a 3-day goal and a Pies bonus | Lapsed players get no fresh, easy goal | Active again within 7 days | Session length, uninstalls |
| 2 | **Streak repair** within 48 hours, by spending Pies or winning a harder daily | The reset is the moment people leave, and Pies need a use | Still playing 7 days after a break | Pies balance, shield purchases |
| 3 | **Monthly Pro plan**, priced between weekly and annual | Casual players will not commit to a year | Conversion, revenue per visitor | Annual plan share, refunds |

Each would run as an A/B test before a full rollout.

![The three solutions](assets/slides/slide-05.jpg)

**Welcome-back screen**

![Welcome-back screen](assets/wireframe-welcome-back.png)

**Streak repair**

![Streak repair](assets/wireframe-streak-repair.png)

**Monthly plan**

![Monthly plan](assets/wireframe-monthly-plan.png)

## 8. Metrics plan

**North Star Metric:** weekly active duellers who play on 3 or more days. It rewards a habit, not a visit.

![Metrics, tests and risks](assets/slides/slide-06.jpg)

**Data I would ask Matiks for**
1. Return rate after a streak breaks, by streak length
2. Return rate by number of categories played in week 1
3. Daily-to-monthly ratio by country and source
4. Unspent Pies for active and lapsed players
5. Paywall views to purchase, by plan

## 9. Limits and sources

- Based on the web version (matiks.com) on 19 December 2026. The mobile app may differ.
- Prices showed in USD. Prices in India may differ.
- The case study is my own account, and I could not see onboarding fresh.
- User and funding figures are company-reported, through the press.

**Sources:** [TechCrunch on the October 2026 funding round](https://techcrunch.com/2026/10/26/matiks-raises-10m-to-expand-its-math-and-puzzle-gaming-platform/) · [Matiks on Google Play](https://play.google.com/store/apps/details?id=com.matiks.app&hl=en_IN) · [matiks.com](https://www.matiks.com/) · [Android Authority on Duolingo streak repair](https://www.androidauthority.com/p-3673004/) · [Chess.com on streaks](https://support.chess.com/en/articles/9714718-what-are-streaks)

## 10. Skills demonstrated

`Product teardown` · `Funnel analysis` · `Retention analysis` · `Pricing review` · `Competitive benchmarking` · `Hypothesis framing` · `A/B test design` · `Wireframing` · `North Star Metric and guardrails`

---

<sub>Independent teardown, not affiliated with or endorsed by Matiks. Screenshots are of my own account and belong to their owner. Recommendations are untested ideas.</sub>
