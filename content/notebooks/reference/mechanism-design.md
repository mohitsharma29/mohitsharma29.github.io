---
title: "Mechanism design (Dummy post)"
description: "Choosing the rules of a game so that self-interested players reveal what they know. So far: single-item auctions."
date: 2026-12-11
stage: seedling
confidence: likely
tags: ["math", "mechanism-design"]
requires: []
related: []
toc: true
draft: true   # Sample written by Claude to show the format. Read it, rewrite it, then set this to false.
---

Game theory takes the rules as given and asks how people will play. Mechanism design runs the other way: fix the outcome you want, then look for rules under which self-interested players produce it. The catch is that the designer does not know what the players know, so the rules have to make telling the truth worth their while.

## Single-item auctions

> [!prototype]
> The second-price auction: the highest bidder wins and pays the second-highest bid.

One item is for sale to $n$ bidders. Bidder $i$ has a private value $v_i \ge 0$ for it. Each bidder submits a sealed bid $b_i \ge 0$. Write $b = (b_1, \dots, b_n)$ for all the bids and $b_{-i}$ for the bids of everyone except $i$.

> [!definition] Sealed-bid auction
> A sealed-bid auction is an allocation rule $x$ and a payment rule $p$. For each bid vector $b$, the allocation $x(b) \in \set{0,1}^n$ says who gets the item, with $\sum_i x_i(b) \le 1$, and $p_i(b) \ge 0$ is what bidder $i$ pays. Bidder $i$'s utility is
>
> $$u_i(b) = v_i \, x_i(b) - p_i(b).$$

> [!definition] Second-price auction
> The highest bidder wins, with ties broken by a fixed rule, and pays the highest of the other bids, $\max_{j \ne i} b_j$. Everyone else pays nothing.

> [!definition] DSIC
> An auction is dominant-strategy incentive compatible (DSIC) if bidding one's true value is a dominant strategy: for every bidder $i$, every value $v_i$, every bid $b_i$ and every $b_{-i}$,
>
> $$u_i(v_i, b_{-i}) \ge u_i(b_i, b_{-i}).$$

> [!theorem] Vickrey
> The second-price auction is DSIC, and a truthful bidder never ends up with negative utility.

> [!proof]
> Fix a bidder $i$, a value $v_i$ and the other bids $b_{-i}$, and let $B = \max_{j \ne i} b_j$. Whatever $i$ bids, only two outcomes are possible: $i$ loses and gets $0$, or $i$ wins, pays $B$ and gets $v_i - B$. The bid does not change the price, only which of the two outcomes happens. So no bid can do better than
>
> $$\max \set{0,\; v_i - B}.$$
>
> Bidding $v_i$ achieves this in every case:
>
> - if $v_i > B$, the truthful bid wins and earns $v_i - B > 0$;
> - if $v_i < B$, it loses and earns $0$, which beats the negative $v_i - B$;
> - if $v_i = B$, winning and losing both earn $0$.
>
> The maximum is never negative, which gives the second claim.

> [!moral]
> Your bid decides whether you win, never what you pay. Once the price is out of your hands, there is nothing to gain from misreporting.

> [!example] The first-price auction is not DSIC
> Suppose the winner pays their own bid instead. A truthful winner earns $v_i - v_i = 0$. Take $v_i = 10$ and let the highest other bid be $6$: bidding $7$ still wins and earns $10 - 7 = 3 > 0$. Truthful bidding is not a dominant strategy, and the best bid now depends on what the others do.

> [!question]
> In a second-price auction, find bids $b_{-i}$ for which bidding above your value is strictly worse than bidding your value.

> [!solution]
> Any $b_{-i}$ with $v_i < B < b_i$. The overbid wins and pays $B$, earning $v_i - B < 0$; the truthful bid loses and earns $0$.

The same argument should go through for $k$ identical items when each bidder wants one: the top $k$ bidders win and each pays the $(k+1)$-th highest bid. {{< ep likely >}}

### Problems

> [!problem] Third price
> With $n \ge 3$ bidders, the highest bidder wins and pays the third-highest bid. Is this auction DSIC?

> [!problem] Collusion
> Show that two bidders who can coordinate their bids in a second-price auction can sometimes both do at least as well as bidding truthfully, with one of them strictly better off.

## Log

### 2026-12-11: Planted

Started with the second-price auction, because every later result I know of in this area is compared against it.

## Reading

- Tim Roughgarden, *Twenty Lectures on Algorithmic Game Theory* (Cambridge University Press, 2016), Lecture 2, "Mechanism Design Basics".
- William Vickrey, "Counterspeculation, Auctions, and Competitive Sealed Tenders", *The Journal of Finance* 16(1), 1961, pp. 8–37.
- Evan Chen, [An Infinitely Large Napkin](https://web.evanchen.cc/napkin.html): the model for how these pages are laid out, with a prototypical example first, precise statements, and problems at the end of each chapter.
