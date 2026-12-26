---
title: "1NT – ? Invite with 8 Points or Not? A Regression Answer"
date: 2026-12-15T09:52:00+09:00
translationKey: "1nt-8-invite"
description: "Regress double-dummy tricks on 100,000 deals to get a fair value for each honor (Regression Points, RP), then use it to decide whether 8 points should invite after partner's 1NT."
categories: ["card-value"]
tags: ["1NT", "invitation", "regression points", "double-dummy simulation"]
---
Partner opens a 15–17 1NT and you hold 8 HCP. Invite or not? It's an old question. Here I answer it with regression: deal many hands, compute double-dummy tricks, and let the data say what each card is worth in 3NT.

## Regression Points

I used Redeal[^1] to generate 100,000 deals where North and South are both 4333 or 4432 with 23–27 HCP combined, and computed double-dummy notrump tricks. Then I regressed tricks on the honors held. For easy comparison, the values are scaled so each suit's honors still add up to 10 points[^2]:

| Card | A | K | Q | J | 10 | 9 |
|---|---|---|---|---|---|---|
| RP | 3.93 | 2.76 | 1.72 | 0.97 | 0.45 | 0.17 |

Since these come from regression, I call them RP (Regression Points), and keep HCP for the usual 4-3-2-1 count.

- 4-3-2-1 is about right overall. Its **largest error is underestimating the 10**.
- RP may slightly underestimate the Q: under double-dummy, a two-way finesse for the Q always works.

## RP and the success rate of 3NT

| Combined RP | 3NT makes |
|---|---|
| 23.25–23.74 | 26.9% |
| 23.75–24.24 | 37.3% |
| 24.25–24.74 | 48.2% |
| 24.75–25.24 | 58.1% |
| 25.25–25.74 | 68.3% |

At 24.00 RP, 3NT makes about 37%, worth bidding when vulnerable. Near the borderline, each extra RP adds about 20% to the success rate.

## When to invite

Take a natural 1NT as 14.50–17.49 RP, with opener accepting at 16.00 RP or more. Ignoring 4-4 major fits and computing expected IMPs[^3], responder should invite with:

| Condition | Invite with |
|---|---|
| Vulnerable | 8.10–8.57 RP |
| Not vulnerable | 8.40–8.92 RP |
| Matchpoints | 8.81–9.42 RP |

(Corrected December 2026: the original calculation had the opener's range shifted by half a bin. Recomputed with the actual distribution of balanced openers, the ranges move down slightly; the conclusion is unchanged.)

Below the range, pass; above it, bid 3NT.

For example, with ♠94 ♥T96 ♦AK95 ♣J754:

$$3.93 + 2.76 + 0.97 + 0.45 + 0.17 \times 3 = 8.62\ \text{RP}$$

That is inside the non-vulnerable range, so invite.

## A simpler rule

The numbers are hard to remember. On average each player holds one 10, so an 8-count with no 10 is worth about 0.4 less: a bad 8.

- **8 HCP with no 10:** bad 8
- **8 HCP with one 10:** normal 8
- **8 HCP with two 10s:** good 8
- **8 HCP with three 10s:** 9

1NT – ?, holding 8 HCP:

- **Vulnerable:** invite with at least one 10.
- **Not vulnerable:** invite with at least two 10s.
- **Matchpoints:** 8 never, 9 ever. (Pass with 8; invite with 9.)

Since 4-4 major fits were ignored, a hand that plays well in a 4-card major can invite with less, for example ♠Axxx ♥KJ10x ♦xxx ♣xx.

---

*An earlier English version of this study appeared on [BridgeWinners](https://bridgewinners.com/article/view/1nt-invite-with-8-point-or-notusing-regression/) (2023). Thanks to the author of Redeal.*

[^1]: Redeal, an open-source deal generator with a double-dummy solver: search for it on GitHub.
[^2]: Based on double-dummy results, for reference only.
[^3]: The calculation includes results such as 2NT−1 and 3NT−2.
