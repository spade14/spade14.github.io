---
title: "A Tiny Bidding Game: Why Bid When You Know You'll Go Three Down?"
date: 2026-12-13
translationKey: "bidding-equilibrium"
description: "A small two-side, two-suit model of competitive bidding. When both sides play optimally, some hands bid on knowing they will go three down."
categories: ["bidding-games"]
tags: ["competitive bidding", "equilibrium", "bluff"]
---
Most quantitative work on bridge is about card play: double-dummy analysis, probabilities and safety plays have been worked out in detail. Bidding has no shortage of systems and theory either, but most of it answers "what should I bid with this hand?" Hardly anyone puts both sides at the table and solves the auction as a game. Bidding trees get huge very fast, so nobody wants to jump in first.

So here is a very small model of competitive bidding to test the water: two sides, two suits, imperfect information, both sides playing optimally, and the Nash equilibrium solved exactly with linear programming. The model is serious. The results, less so.

Guess who is stubborn enough to bid on, knowing they'll go three down?

## The problem

```
          ♠ side (A)       ♥ side (B)
   ♠    AKQJ109876       5432
   ♥    5432             AKQJ109876
   ♦    765432           AKQJ1098
   ♣    AKQJ1098         765432
```

Each side has a 9-card fit, holding the cards above. Both sides know which cards belong to which side. What they don't know is how those 26 cards are split between the two hands: you know your own split, but not your opponents'.

The rules:
- The ♠ side bids first, then the sides alternate. The ♠ side bids only spades, the ♥ side only hearts.
- Bidding starts at the 3 level. Jumps are allowed.
- The auction ends on a pass or a double (except the ♠ side's opening pass). No redoubles.
- Neither side vulnerable, total-point scoring. Defensive ruffs and blockages are ignored.

The trump suit and the long side suit never lose a trick. Losers come only from the other two suits, and each of those loses as many tricks as the shorter hand has cards. So you know your own trick count from your hands, but only the odds of your opponents':

| Tricks | 8 | 9 | 10 | 11 | 12 | 13 |
|---|---|---|---|---|---|---|
| Probability | 14.8% | 37.4% | 32.7% | 12.4% | 2.5% | 0.2% |

(Counted exactly over every possible split, not by random dealing.)

For example, with North-South as the ♠ side and East-West as the ♥ side:

{{< deal n="AJ97.532.7542.Q9" e="42.KJ86.QT8.7532" s="KQT86.4.63.AKJT8" w="53.AQT97.AKJ9.64" dealer="N" vul="None" title="One possible split" >}}

Here the ♠ side takes 10 tricks and the ♥ side 9, but each side knows only its own count.

**Question: what is the optimal bidding for both sides?**

## The equilibrium

We treat the auction as a two-player zero-sum game and solve for the Nash equilibrium: neither side can gain by changing its bidding on its own. The bidding tree has 233 decision points. It is written as one linear program and solved in one go, then checked by letting each side search the whole tree for a best response (which gains at most about 1 point).

The ♠ side averages **+78 points** per board. Here is the trunk of the tree ([ ] is the share of auctions that reach that point):

```
A 4♠ [96%]  8–11 tricks
├ B pass        8–9 tricks
└ B 5♥          mostly 10+ tricks
   ├ A pass/dbl    8–9 tricks
   └ A 5♠          10–11 tricks  …
A 6♠ [4%]   12 tricks 59%, 9 tricks 41%   ← here
├ B double      8–9 tricks
└ B 7♥          10+ tricks, A doubles
```

The first part is ordinary. With 8 to 11 tricks the ♠ side almost always preempts with 4♠. 4♠ makes less than half the time, but the opponents can't tell which, so **doubling 4♠ actually loses**. Even when it fails, it's only one or two down, which beats letting them make 4♥. The textbook nods along.

The last three lines are not ordinary: **41% of 6♠ openings have only 9 tricks.**

Look at the 9-trick hands alone: 95% open 4♠, and **5% jump straight to 6♠, about once in 20, knowing they'll be doubled and go three down.** **Why 9 tricks? With 10, 4♠ makes and the bluff would be a waste; with 8, the penalty is too big.** The textbook frowns.

## Why three down costs nothing

Fix the opponents' equilibrium strategy and compare the ♠ side's score for opening 4♠ and 6♠ at each trick count:

| ♠ tricks | Open 4♠ | Open 6♠ |
|---|---|---|
| 8 | −92 | −228 |
| **9** | **−70** | **−69** |
| 10 | +150 | +37 |
| 11 | +363 | +143 |

**Only at 9 tricks do the two tie.** With 9 tricks there's no game anyway, so there's nothing to lose.

In detail: doubled, 6♠ goes three down for −500. But almost half the time the opponents fear a real slam and sacrifice in 7♥, which the ♠ side doubles for +415:

$$
0.53 \times (-500) + 0.47 \times 415 \approx -70
$$

Not a point different from an honest 4♠ opening.

## Why the opponents double

Doubling 6♠ loses 230 against a real slam and gains 350 against a bluff, so once bluffs make up more than about 40%, doubling pays. **The equilibrium bluff rate sits right on that line (41%)**, so the opponents suffer equally whether they double or not.

## The bluff protects the real slam

This is the heart of it.

> **If the ♠ side opened 6♠ only with 12 tricks, the opponents would know every 6♠ is real, and with 9 or more tricks they would happily sacrifice in 7♥. A 1210-point slam would shrink to a penalty of a few hundred.**

With bluffs in the mix, the opponents' 9-trick hands can't afford to sacrifice and have to double. Against a real slam, it makes doubled for 1210. The bluff itself breaks even; **all of its value lands on the real slam.** It takes one for the team.

Conversely, if the opponents always passed, the 9-trick bluff would be free money and the ♠ side would bluff every time, and then the opponents should double. So the bluff rate settles around 40% on its own.

Of course, this bluff is worth less than 1 point per board, and real opponents mostly just double, so don't try this at the table. The interesting part is that **the optimal strategy has lying built in.**

## A rule: openings must be linear

### The constraint

In the equilibrium above, 6♠ openings come from {9, 12} tricks, with a gap in between. Call such a bid **non-linear**: the level of the bid doesn't rise steadily with the strength of the hand. Natural bidding in practice is roughly **linear**: each bid covers a continuous range of trick counts, and higher bids mean more tricks.

So let's impose a rule and see whether the equilibrium holds up:

$$
\text{open } 6\spadesuit,\ 7\spadesuit \ \Rightarrow\ t_A \ge 11,
$$

that is, 6♠ and 7♠ openings need 11 to 13 tricks, which makes the opening linear. The rule covers the opening only; everything else stays the same, and we solve again.

### Results

Two conclusions first:

> **1. 11 tricks never open 6♠ anyway.** If 4♠ makes, why bid a 6♠ that goes one down? So the rule really bans only the 9-trick bluff.
>
> **2. As a result, a 12-trick slam opens neither 6♠ nor 4♠, but 3♠, and takes it slowly.**

The cost to the ♠ side is tiny:

| ♠ side average | No rule | Linear rule |
|---|---|---|
| Per board | 78.14 | 77.41 |

**Less than 1 point per board**, the same size as the equilibrium check (a one-sided change gains at most about 1 point). Giving up the opening bluff costs almost nothing, and natural linear bidding is already close to optimal in this model, which also fits experience at the table. A bargain.

The openings do change, though:

| ♠ tricks | No rule | Linear rule |
|---|---|---|
| 8 | 4♠ | 4♠ |
| 9 | 4♠, sometimes 6♠ | 3♠ or 4♠ |
| 10–11 | 4♠ | mostly 4♠, sometimes 3♠ |
| **12** | **6♠** | **3♠** |
| 13 | 7♠ | 7♠ |

### Why 12 tricks go slowly

- **Not 6♠**: under the rule, 6♠ can only be a real slam, so the opponents sacrifice in 7♥ without a worry. Honesty doesn't pay.
- **Not 4♠**: after 4♠, opponents with 8 or 9 tricks usually pass, and the slam is stuck in 4♠. After 3♠, they almost always compete with 4♥, which gives the ♠ side another turn to bid 6♠.

Forcing every 12-trick hand to open 4♠ costs **about 3 points per board**, four times the cost of the whole linear rule. So 3♠ isn't a cute trick; the equilibrium needs it.

Now look at the 3♠ range: 9 to 12 tricks. That's a continuous range, so the rule is obeyed. But it holds the two ends: 9-trick hands use it to preempt, 12-trick hands use it to hide, and the 10s and 11s in between mostly open 4♠. The 6♠ on the next round picks out both ends. **Force the opening to be linear, and the equilibrium still splits the range into two extremes.** Every rule has its workaround.

### The bluff comes back a round later

What happens after a 3♠ opening?

```
A 3♠
├ B pass        8 tricks
└ B 4♥
   ├ A 4♠          … then an ordinary competitive auction
   └ A 6♠          12 tricks 58%, 9 tricks 42%   ← here
      ├ B double
      └ B 7♥        A doubles
```

**3♠–4♥–6♠: 58% real slams, 42% 9-trick bluffs. Almost exactly the 59/41 of the unrestricted 6♠ opening.**

The rule covers only the opening, so the bluff hides in 3♠ for a round and bids 6♠ on the next, at almost the same ratio. The opening is linear; the auction as a whole is not.

Go further and ban 6♠ with 9 or fewer tricks at any point. The ♠ side loses a little over 3 points per board, and 3♠–4♥–6♠ becomes 56% 12-trick hands and **44% 10-trick hands. The bluffer is now the 10-trick hand (two down), and the structure doesn't budge.**

> Plug one hole, and the "lie" that protects the real slam comes out of another. Bluffing isn't about character. It's what hiding information requires.

## Same story for the ♥ side

When the ♠ side opens 4♠, the ♥ side's 12-trick hands mostly bid 5♥ first and rarely jump to 6♥. The two score about the same.

Jump to 6♥, and the ♠ side's 10- and 11-trick hands sacrifice in 6♠. Bid 5♥ first, and those hands compete with 5♠, and now 6♥ makes even when doubled. **Here too, the real slam hides inside an "ordinary 5♥".** Great minds think alike.

## Odds and ends

Changing the vulnerability doesn't change the picture: mostly 4♠, a little 6♠, and 30–40% of those 6♠ bids are bluffs. When the ♠ side is vulnerable, the bigger game bonus lifts its average from about +78 to +112–116.

I also tried a variant where the ♠ side's trumps lack the QJ109. If only the ♥ side knows how the trumps split, the ♠ side averages −52; if nobody knows, −32. **Those 20 points are the price of the opponents knowing your trumps are bad.**

A final caveat: this is an idealized toy model. At the table you can't see partner's cards, but here each side is assumed to know both of its hands, and complex play is ignored. Take the percentages as rough; the average scores are reliable. The trick-count formula agrees with double-dummy about 94% of the time.
