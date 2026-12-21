---
title: "1NT – ? Where Is the Line for Game in a Major?"
date: 2026-12-15T09:53:00+09:00
translationKey: "1nt-4m-game"
description: "Extending Regression Points to suit contracts: what trump and side-suit honors are worth, how much to deduct for 4333 and doubleton Qx, whether to use Stayman with a 4333 four-card major, and Stayman with shapely hands."
categories: ["card-value"]
tags: ["1NT", "Stayman", "suit contracts", "regression points", "double-dummy simulation"]
---
In [the previous article](../1nt-8-invite/) I used regression on double-dummy results to value honors in 3NT between two balanced hands. In short:

- In 3NT, a 10 is worth about 0.4 points. If each player holds one 10 on average, deduct 0.4 with no 10 and add about 0.4 for each extra 10.
- With 24 HCP combined, two 10s is about the line for bidding 3NT vulnerable; not vulnerable, you need about one more.

The natural next question: how should we value honors in a suit contract?

Suit contracts add shape, which is hard to ignore. Good shape is worth something in itself, and long suits, shortness and especially voids can move the value of honors a lot. With no limits on shape, I'd expect a result close to 4-3-2-1 that fits no situation well. With tight limits, every situation gets its own count, and nobody can remember "count 1" to "count N". So rather than lists of numbers, I'll try to draw general rules.

## Honor values in a suit contract

To keep shape out of it, North and South again hold 4333 or 4432 with 23–27 HCP combined. Regressing double-dummy tricks in a 4-level major contract on the honors held:

| Card | A | K | Q | J | 10 | 9 |
|---|---|---|---|---|---|---|
| Trump suit | 4.16 | 2.85 | 1.71 | 1.10 | 0.51 | 0.24 |
| Side suit | 4.23 | 2.93 | 1.48 | 0.73 | 0.32 | 0.09 |

Compared with notrump:

- **Aces and kings** gain value in suit contracts.
- **Trump Q, J, 10 and 9** gain value.
- **Side-suit Q, J, 10 and 9** lose value.

When we look at controls on a borderline hand, we are partly correcting for aces and kings being undervalued.

Double-dummy probably undervalues the Q a little, especially the trump Q, because the two-way finesse for a missing Q always works[^1]. In some positions, missing the trump Q at the table costs about as much as missing both Q and 10 does double-dummy, where you can only finesse one way.

Below, "points" means these computed values[^2], and HCP means the usual count.

## Points needed for game, and shape

At 24.0 points, 4M makes only 30.4% of the time, well below 37.0% for 3NT. Do suit contracts really need that much more? If so, there'd be little reason to look for a major fit, and Stayman would hardly matter. What's going on?

I couldn't remove shape from the picture. Unlike notrump, shape matters in a suit contract even when both hands are only 4333 or 4432:

- **One hand 4-3-3-3:** deduct about 0.7 points.
- **4333 opposite 4333 mirror:** deduct 0.7 × 2 and about 1.1 more.
- **Both hands 4432:** at 24.0 points, 4M makes about 35.6%.

## Doubleton Qx, and the losing trick count

How much does a doubleton Qx cost? Under the same conditions, **deduct about 0.3 points**. Qx only occurs in 4432, which is still better than 4333. So the Q in Qx is worth only about 1.18 points, while a normal Q gains a little. Since the Q is already overvalued by HCP, counting a doubleton Q as 1 HCP in a suit contract is about right.

After deducting for 4-3-3-3 and for Qx in 4-4-3-2, 4M at 24.0 points makes 36.0%, about the same as 3NT. Stayman stays.

The losing trick count (LTC) gives the Q in Qx no value at all and credits the doubleton itself. As I see it, LTC is essentially:

| Card | A | K | Q |
|---|---|---|---|
| Points | 4.44 | 3.33 | 2.22 |

plus a set of shape adjustments. One loser is worth about 3.33 points, so the 1.18 points of a doubleton Q gets rounded to 0. That much rounding makes LTC error-prone, though some of its conclusions are worth keeping.

## A 4333 hand with a 4-card major

Partner opens 1NT. What do you do with this?

{{< hand cards="QTxx.KTx.Axx.xxx" >}}

1. Bid Stayman, looking for a spade fit.
2. Bid 3NT directly.
3. Something else.

If partner opens 1NT only with 4333, 4432 or 5332, the double-dummy optimum may surprise you. Options 1 and 2 score almost the same in IMPs. The narrow winner is:

3. Bid Stayman, then bid 3NT whatever partner answers.

Even if partner shows four spades, 3NT avoids playing 4♠ in a 4333-4333 mirror. But if partner answers 2♥ and holds both majors, you can play 4♠ without the mirror, and the controls are good, so it comes out slightly ahead of 3NT.

That is a spherical chicken in a vacuum[^3]. When I added 5422 hands with a 5-card minor to the 1NT opening, Stayman started to come out ahead.

Back in the real world, with expected IMPs this close, I recommend option 2, bidding 3NT directly:

- 1NT – 3NT tells the opponents nothing about opener's shape.
- They can't make a lead-directing double.
- Some studies suggest leading a major against 1NT – 3NT. A natural counter is to put hands that don't fear a major lead into 1NT – 3NT.

After all, bridge isn't played double-dummy.

The same idea applies to opener:

{{< hand cards="xxxx.AQx.KQT.KQT" >}}

| N | E | S | W |
|---|---|---|---|
| 1NT | Pass | 2♣ | Pass |
| ? | | | |

If you are behind and need a swing, with points in the side suits and only average controls, you might answer 2♦ (no major). But partner may not be balanced[^4], so you could miss 4♠ or even 6♠. And if partner then bids 3♠, showing five hearts and four spades, a jump to 4♠ from you may confuse them. Usually, don't make life hard for partner.

## Shapely hands

Sometimes you hold:

{{< hand cards="Kxxx.xxxx.x.Axxx" >}}

Partner opens 1NT. Your choices:

1. Pass 1NT.
2. Stayman, then invite with 2NT or 3M.
3. Stayman, bid game with a fit, invite with 2NT without one.

Simulating again, with 1NT including 4333, 4432, 5332 and 5422 with a 5-card minor, and ignoring 6322:

Without a fit, a hand like this is worth only a bad 7, so 2NT or 3NT is too much. With a fit, it's worth about a good 8. Vulnerable, the hand above is about the line between options 1 and 2.

The line between options 2 and 3 is about:

{{< hand cards="KTxx.Txxx.x.Axxx" >}}

Both beat passing 1NT.

With 4441 and a singleton club, you can pass partner's 2♦, so you can be a little more aggressive. Bidding Stayman with

{{< hand cards="QJxx.Qxxx.Qxxx.x" >}}

is just about acceptable.

With a singleton in a major, the chance of a fit drops a lot, so be more careful. With a singleton spade, the line for Stayman is about:

{{< hand cards="x.Q9xx.Axxx.Qxxx" >}}

Bid 4♥ with a heart fit and pass 2♦. That is slightly better than inviting with 2NT.

## Summary

- In a suit contract between balanced hands, A, K and trump Q, J, 10, 9 gain value; side-suit Q, J, 10, 9 lose value.
- Deduct about 0.7 points for 4333 and 0.3 for a doubleton Qx; in a suit contract a Q is usually worth less than 2.
- After those deductions, balanced hands need about the same points for game in a major as in 3NT.
- With a 4333 four-card major, bidding 3NT directly instead of Stayman is reasonable.
- With shapely hands, especially both majors, lower your standard for Stayman.

[^1]: For the same reason, a singleton trump K usually doesn't take a trick, which may be why the trump K is worth slightly less than a side-suit K.
[^2]: All "points" in this article estimate card values, but not always computed the same way.
[^3]: A theory whose assumptions are too idealized to match reality.
[^4]: I haven't checked this. The 2♣ response includes many unbalanced hands, which are hard to simulate.
