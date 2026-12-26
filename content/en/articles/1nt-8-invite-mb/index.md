---
title: "1NT – ? Invite with 8 or Not? One Opening Lead Is Worth More Than a Point"
date: 2026-12-21
translationKey: "1nt-8-invite-mb"
description: "Recomputing the 8-point invitation after 1NT with real single-dummy play by MicroBridge. At teams there is almost no room left for the invite, and the opening lead is why."
categories: ["card-value"]
tags: ["1NT", "invitation", "opening lead", "MB points", "MicroBridge"]
---
Partner opens a 15–17 1NT and you hold a balanced 8. Pass, invite, or bid 3NT?

**TL;DR: most of the time, just bid 3NT.** Vulnerable, bid game with a decent 8; not vulnerable, with a good 8. At pairs be a little more careful and bid game from about 9. Otherwise pass. The reason is the opening lead.

## From double dummy to single dummy

In [the earlier article](../1nt-8-invite/) I solved 100,000 deals double-dummy, with both North and South balanced, and regressed notrump tricks on the number of A, K, Q, J, 10 and 9 held. Scaled so that one suit adds up to 10, that gave Regression Points (RP): A 3.93, K 2.76, Q 1.72, J 0.97, 10 0.45, 9 0.17. 4-3-2-1 is about right, but it undervalues the 10.

Using RP, the 8-point invite after 1NT had a neat range: invite with 8.10–8.57 vulnerable, 8.40–8.92 not vulnerable, and 8.81–9.42 at matchpoints (figures as corrected in December 2026).

But in double dummy the defenders always find the best lead. This time I let MicroBridge (MB below) play the hands single-dummy. The opening leader only knows North-South's combined strength and that both hands are balanced, so it has to guess, like a human.

The invite range almost disappeared. The opening lead is what squeezed it out.

## 1. MB points

New tricks mean new card values, so I first redid the same regression on MB's actual results. I call these **MB points**. One suit adds up to 10 and the deck to 40, the same scale as HCP.

| | A | K | Q | J | 10 | 9 |
|---|---|---|---|---|---|---|
| HCP | 4 | 3 | 2 | 1 | 0 | 0 |
| RP (earlier article, double dummy) | 3.93 | 2.76 | 1.72 | 0.97 | 0.45 | 0.17 |
| Same deals, double dummy | 3.80 | 2.74 | 1.76 | 0.99 | 0.52 | 0.19 |
| **MB points (actual play)** | **3.55** | **2.69** | **1.92** | **1.07** | **0.54** | **0.24** |

Compared with double dummy, the ace loses value and the Q, J, 10 and 9 gain.

On average over balanced hands, MB points ≈ 1.28 + 0.873 × HCP:

| HCP | 7 | 8 | 9 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|
| Average MB points | 7.39 | 8.26 | 9.15 | 14.37 | 15.24 | 16.11 | 16.98 |

Weak hands come out higher than their HCP and strong hands lower, for two reasons.

1. **Aces count less, queens and jacks more.** Strong hands hold more aces: 1.9 on average with 16 HCP, 0.7 with 8.
2. **More honors leave less room for 10s and 9s.** An 8-count averages 1.06 tens and 1.07 nines; a 16-count only 0.81 and 0.78. In MB points that is 0.83 against 0.62.

**The 1NT range and accepting the invite.** Because of this compression, a 15–17 1NT is not 14.50–17.49 MB points; that would be 16–18 HCP. Here 1NT is **13.94–16.55**, matched to HCP, and opener **accepts with 15.24 or more** (the average 16-count).

| Opener's HCP | 15 | 16 | 17 |
|---|---|---|---|
| Accepts the invite | 4% | 45% | 99% |

Overall, opener accepts 37.5% of the time.

On responder's side, balanced 8-counts spread around 8.26 MB points (standard deviation about 0.5). 58% are at 8.12 or above (the vulnerable breakpoint below) and 32% at 8.44 or above (non-vulnerable). Those are the "decent 8" and the "good 8" in the TL;DR. From here on, points mean MB points unless stated.

## 2. The key is the opening lead

An invite buys one piece of information: is opener 15 or 17? That only tells you about high cards. If another big part of the trick count has nothing to do with high cards, the invite can't find it.

The four steps below all come from the same 2,999 deals (both hands balanced, 23–25 combined HCP), each played in 1NT, 2NT and 3NT.

**Step 1: about 24% of opening leads give away a trick.**

| | Gives ≥1 trick | Gives ≥2 tricks | Average |
|---|---|---|---|
| 1NT | 24.1% | 4.7% | 0.30 |
| 2NT | 24.2% | 4.8% | 0.30 |
| 3NT | 24.2% | 4.9% | 0.30 |

"Gives away" is measured against double dummy: how many tricks the defense lost because of the lead. The three contracts look the same because the leader has the same information.

**Step 2: this has almost nothing to do with high cards.** By combined strength, the rate runs from 21% to 27%, and its correlation with combined points is 0.04. Opener one point stronger or weaker, the lead still gives a trick about a quarter of the time.

**Step 3: one lead decides 3NT.** On the 1,198 deals where double dummy makes exactly 8 tricks, MB in 3NT makes 67% of the time when the lead gave a trick, and 30% when it didn't. Same "one trick short" deals, more than double the success rate. The lead decides, not the points.

**Step 4: the invite has a cost of its own.** This is well known: stopping in 2NT can still go down, and it also stops some deals where 3NT makes.

**So:** the invite only tells you about points, not whether the lead will give a trick. Since you are gambling on that either way, you may as well bid straight to the most likely contract.

By the way, in 3NT MB takes 0.17 more tricks than double dummy on average: +0.30 from the lead, +0.66 from other defensive mistakes, and −0.79 from declarer's own mistakes. Without the lead, MB would take fewer tricks than double dummy.

## 3. The model

Only what differs from the earlier article.

- **Tricks:** MB's actual play. 22,998 plays of 3NT: 19,999 with 24–26 combined HCP and 2,999 with 23–25 (the latter also played in 1NT and 2NT)[^1].
- **Points:** MB points; 1NT is 13.94–16.55, accepting with 15.24 or more.
- **Opener's hands:** actual frequencies from 300,000 random balanced hands (15-counts are much more common than 17-counts).
- **Scoring:** at teams each pair of actions is compared head to head in IMPs; at pairs by win or loss.
- **Check:** the same pipeline with double-dummy tricks reproduces the earlier article's ranges.

## 4. Trick distributions at the breakpoint

**First, the method:** how to turn actual play into "combined MB points → trick distribution".

1. **Cells.** Split the 22,998 plays of 3NT by North-South's combined MB points into cells 0.25 wide. The "23.0" cell, for example, holds the 1,438 plays with 22.875–23.125 combined; the shares of ≤6, 7, 8, 9, 10 and ≥11 tricks in it are the distribution for 23.0. These are all actual counts.
2. **Linear interpolation between cells.** For 23.10 combined, take 0.6 × the 23.0 cell + 0.4 × the 23.25 cell.
3. **Convert to 2NT.** Use the actual distribution, from the same 2,999 deals, of 2NT tricks given t tricks in 3NT.

Cells near the breakpoint (some rows left out):

| Cell | Combined range | Plays | ≤6 | 7 | 8 | 9 | 10 | ≥11 |
|---|---|---|---|---|---|---|---|---|
| 22.00 | 21.875–22.125 | 124 | 24.2% | 30.6% | 28.2% | 15.3% | 1.6% | 0.0% |
| 22.25 | 22.125–22.375 | 292 | 14.4% | 26.0% | 32.9% | 23.3% | 2.7% | 0.7% |
| … | … | … | … | … | … | … | … | … |
| 23.00 | 22.875–23.125 | 1438 | 8.7% | 22.9% | 31.9% | 27.7% | 8.3% | 0.3% |
| 23.25 | 23.125–23.375 | 1728 | 7.5% | 18.6% | 31.5% | 33.0% | 8.4% | 1.0% |
| … | … | … | … | … | … | … | … | … |
| 24.50 | 24.375–24.625 | 1749 | 3.7% | 9.5% | 25.9% | 38.4% | 19.5% | 3.0% |
| 24.75 | 24.625–24.875 | 1859 | 3.4% | 12.2% | 22.4% | 36.9% | 21.2% | 3.9% |

**Responder with 8.0.** "8.0" means exactly 8.0 MB points, a single value, not a range (a typical 8-count averages 8.26, so this is a slightly weak 8). Add 8.0 to each 1NT opening hand, get the trick distribution from the method above, and average separately over hands that accept and hands that decline.

Inviting only changes things when opener declines: invite and you stop in 2NT; don't, and you play 3NT.

| | ≤6 | 7 | 8 | 9 | 10 | ≥11 |
|---|---|---|---|---|---|---|
| Accepts: 3NT | 5.9% | 15.1% | 29.7% | 33.8% | 13.7% | 1.8% |
| Declines: 2NT | 12.3% | 20.7% | 34.9% | 24.0% | 7.4% | 0.8% |
| Declines: if in 3NT | 13.1% | 24.9% | 32.4% | 23.9% | 5.3% | 0.4% |

The invite is aiming for "opener is minimum, stop in 2NT, make exactly 8." But when opener declines, 2NT splits three ways: exactly 8 tricks 35%, down 33%, 9 or more 32%. Only the first is a gain for the invite. The second just saves an undertrick, and the third loses a game.

The reason is the lead: a quarter of the time it gives a trick, that has almost nothing to do with high cards, and the invite can't find it out.

**So, a slightly surprising conclusion: at least in this simulation, there is no room for an 8-point invite at teams.**

The breakpoint confirms it. Vulnerable, pass and 3NT tie at 8.12:

| | ≤6 | 7 | 8 | 9 | 10 | ≥11 |
|---|---|---|---|---|---|---|
| Accepts: 3NT | 5.5% | 14.4% | 29.0% | 34.5% | 14.7% | 2.0% |
| Declines: 2NT | 11.2% | 19.9% | 35.0% | 25.0% | 8.0% | 0.9% |
| Declines: if in 3NT | 11.5% | 23.8% | 32.9% | 25.4% | 6.0% | 0.5% |

When opener declines, 2NT still splits three ways: exactly 8 tricks 35%, down 31%, 9 or more 34%. Non-vulnerable, at the 8.44 breakpoint, it is much the same: 35%, 28%, 37%.

In IMPs per board: vulnerable at 8.12, the invite loses 0.13 IMP to pass and beats 3NT by only 0.02, essentially a tie. Non-vulnerable at 8.44, it loses 0.09 to pass and beats 3NT by 0.03. As points go up, 3NT overtakes the invite (8.13 vulnerable, 8.47 not) before the invite catches up with pass (8.22 and 8.54).

> An aside: IMPs aren't linear, so head-to-head comparisons aren't transitive. Taking the numbers as exact, vulnerable:
> - ♠A92 ♥Q94 ♦Q973 ♣865: **8.11, pass is best.**
> - ♠KJ4 ♥QT53 ♦Q82 ♣763: **from 8.14, just bid 3NT.**
> - ♠A92 ♥AT43 ♦973 ♣865: **8.12, if your opponents have read this article too, you may have to settle it with rock-paper-scissors.** 3NT edges out pass, pass beats the invite, and the invite beats 3NT.

### Don't 2NT and 3NT play differently?

**We took care of this: 2NT uses its own trick distribution, not 3NT's.** The same 2,999 deals were actually played in 1NT, 2NT and 3NT, and those results convert the 3NT distribution into a 2NT one (step 3 of the method).

**And the difference is small.** Actual results on the same deals:

| | ≤7 (2NT down) | 8 | 9 | ≥10 | Average |
|---|---|---|---|---|---|
| 2NT | 25.4% | 32.7% | 28.2% | 13.5% | 8.21 |
| 3NT | 27.1% | 30.1% | 30.1% | 12.5% | 8.19 |

- 2NT is a little safer: 2.6 points more often exactly 8 tricks, 1.7 points less often 7 or fewer.
- Where the same deal came out differently, it went both ways about equally: 2NT took more 20.0% of the time, fewer 18.5%.
- Even using 3NT tricks for 2NT moves the breakpoints only 0.02–0.09 (about 0.25 at pairs).

**Being "safer" doesn't rescue the invite: it turns about 2% of deals from down into exactly 8, while a third of the declined hands stop in 2NT and miss a making 3NT.**

## 5. Results

| | Earlier (double dummy) | Now (MB actual play) |
|---|---|---|
| Teams, vulnerable | invite 8.10–8.57 | no range: pass below 8.12, 3NT above |
| Teams, not vulnerable | invite 8.40–8.92 | no range: pass below 8.44, 3NT above |
| Pairs | invite 8.81–9.42 | invite 8.93–9.06 |

(The earlier ranges are in the old RP, the new ones in MB points. A typical 8-count averages 8.26.)

"No range" means, for example vulnerable, that the invite only beats pass from 8.22, but 3NT already beats the invite from 8.13.

## 6. Possible errors

- **MB is not human.** How often the lead and defense go wrong drives the result. The more accurate your opponents' defense, the more the invite is worth.
- **Sampling error.** The point where the invite beats pass and the point where 3NT beats the invite are only 0.07–0.08 apart, within sampling error. Strictly, the invite range is too narrow to see, not proven absent.
- **Not covered.** Four-card majors (Stayman), interference and doubles are left out.

## 7. In practice

The hand from the start of [the earlier article](../1nt-8-invite/):

{{< hand cards="94.T96.AK95.J754" >}}

MB points = 3.55 + 2.69 + 1.07 + 0.54 + 0.24 × 3 = 8.57.

- Vulnerable: 3NT, about 1.1 IMP better than pass and 0.5 better than inviting.
- Not vulnerable: 3NT, about 0.2 better than pass; inviting is slightly worse.
- Pairs: pass, by a small margin.

Rule of thumb: **vulnerable, 3NT with a decent 8; not vulnerable, 3NT with a good 8; otherwise pass. Judge "good" by the aces, kings, 10s and 9s.**

## Summary

In the double-dummy world the lead is always right, points decide everything, and the invite is valuable. In a more realistic world, one deal in four the lead hands over a trick, and that has nothing to do with points. The invite can find out the points; it can't find out the lead.

Since nobody can predict that trick, save the bidding round and go straight to the most likely spot.

[^1]: Conditions: both North and South 4333 or 4432. The contract is set directly instead of bid; play and defense by MicroBridge at level 4. The opening leader only knows North-South's combined HCP range and that both hands are balanced.
