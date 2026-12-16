---
layout: post
title: "RoW Semi-Final: Eleven Draws Against the Masters"
description: "RoW Championship 2024, Semi-Final 4: the lowest-rated player in a field of CCMs and IMs, 5½ out of 12."
image: '/images/KingQueen.jpg'
date: 2027-01-15
tags: [RoW, ICCF, ChessBase, game-analysis]
featured: false
---
<small>Photo by <a href="https://unsplash.com/@sniv?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash">Shirly Niv Marton</a> on <a href="https://unsplash.com/photos/queen-and-king-chess-pieces-on-board-EvGwPnK6apM?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash">Unsplash</a></small>

---

A little entertainment before the chess. On 10 November 2026, ChessBase finally came to the Mac. Good news, you'd think. The catch: you don't buy it, you rent it. Oh, here we are again, SaaS — another subscription to squeeze out some money: €9.95 a month, or €99.95 a year.

Then I read the feature list. "Stockfish from the cloud, without taxing your Mac." "Analyse with up to 128 cores on a remote machine."

Now where have I heard that before? Right here. Stockfish on a laptop drains the battery, so I built a [remote Stockfish cluster](https://github.com/Egbert-Azure/stockfish-cluster) and sent the concept and a draft architecture to Matthias Wüllenweber himself — after hitting a brick wall with his support and developer teams, who neither understood the concept nor bothered to listen.

I shared the architecture, the code, the concept, the why and the how — everything. I published it on GitHub under GPL-3.0, including extensive test scenarios and performance checks.

What came back was:

> [!NOTE]
> Thanks for this detailed material! I find it fascinating, and it will certainly help us as we try things out. We are absolutely swamped until the release of CB17 in mid-November, but we’ll take a look after that. This would also make for an interesting topic for the website. Thanks and best regards, Matthias

I never heard back ([What's next?](https://chess.myvortexcloud.com/whats-next), March 2024). In November 2024, ChessBase 18 offered a remote engine with two cores, and more power for rent in Ducats ([Tools and Weapons](https://chess.myvortexcloud.com/tools-and-weapons)). Now it's up to 128 cores, and they didn't even dress it up: their own Mac page describes my idea in nearly my words.

There is, however, a more serious point here. I published the project under GPL-3.0, deliberately choosing a licence that protects the openness of derivative works. Commercial use is permitted; that's part of open source. I wasn't looking for royalties, nor do I claim ownership of the underlying idea.

But there is a difference between contributing work to an open-source community and seeing a commercial vendor turn the same concept into a subscription product after having received the architecture, implementation and technical documentation directly from you. No acknowledgement, no follow-up, not even a mention of where the idea originated.

Perhaps that's entirely legitimate. The GPL certainly allows commercial use within its terms. But legal permission and community spirit are two different things.

I no longer maintain the project proactivly, and I have no intention of turning this into a dispute. The code remains available, the licence remains GPL-3.0, and the contribution is there for anyone to examine.
And this isn't the first time ChessBase has run into trouble with open-source licensing. In November 2022, ChessBase settled a dispute with the Stockfish developers after admitting that it had used Stockfish in violation of its licence in Fat Fritz 2 and Houdini 6. The settlement required corrections, restrictions on distribution and the appointment of a Free Software Compliance Officer. The Stockfish developers received no financial compensation, not even their legal fees ([Settlement Reached in Stockfish v ChessBase](https://lichess.org/@/lichess/blog/settlement-reached-in-stockfish-v-chessbase/Y3u1mRAA)).

Different circumstances, certainly, but it does put my own experience into a somewhat broader context. Open source is built on trust and respect for the work of others. A licence establishes the legal conditions; it cannot enforce the spirit of the community.

I'll take it as a compliment — a late one. Does it hurt? Maybe the community — and my ego (which doesn't matter at all, because... there is no ego).

Either way, I left ChessBase for HIARCS in April 2026 ([Back on the Board](https://chess.myvortexcloud.com/Back-on-the-Board)), and the Mac version won't bring me back. Now, to the chess.

## The tournament

RoW Championship 2024, Semi-Final 4, ICCF. Engines allowed. Thirteen players, twelve games each, 10 moves in 50 days. It started on 30 September 2024. The strongest field I have played: eight CCMs, three IMs and one more CCE, average rating 2384. I started at 2165, the lowest in the field. [more about the format](https://chess.myvortexcloud.com/RoW-SemiFinals)

## My result

5½ out of 12: eleven draws and one loss, against CCM Pancho Amor Simplina (Philippines). Shared 11th with Johnny Owens and Eisque Nezuka. Shared first: Simon Jenkinson, Giraldo Menéndez Rodríguez and Pancho Amor Simplina.

In April I wrote: “just competing at that level and drawing against opponents like IM Allyne Smith, CCM Unes Hassim, and IM James Ellis is its own reward.”

## My opponent

Eisque Nezuka, Brazil, CCM, rated 2369. Our first game.

## The game

I had Black. Pirc Defence again, this time the 150 Attack: 1.e4 d6 2.d4 Nf6 3.Nc3 g6 4.Be3 c6 5.h3 Bg7 6.f4. For forty moves White kept the small edge the engine shows, about half a pawn (1). On move 37 he took a pawn, 37.Qxb6, and my counterplay started: 37...Qb2+ 38.Kh3 Rff7 39.Qe3 g5. By move 41 the engine showed 0.00, and it stayed there (2). From move 47 his queen went back and forth between g3 and e5 until I exchanged queens, 52...Qxe5. The draw came at move 68 (3). {% comment %}Your part: what did you see when he took on b6?{% endcomment %}

<figure>
<svg viewBox="0 0 640 200" width="100%" role="img" aria-label="Engine score from my side, move by move" style="background:#efe2cc;border-radius:6px"><text x="28" y="16" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">+5 for me</text><text x="28" y="182" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">−5</text><line x1="28" x2="612" y1="100.0" y2="100.0" stroke="#7a6a55" stroke-dasharray="3 3"/><polygon points="28.0,100.0 28.0,106.2 32.3,105.8 36.7,110.3 41.0,110.0 45.3,109.6 49.6,110.0 54.0,112.0 58.3,114.1 62.6,112.0 66.9,111.2 71.3,113.6 75.6,114.4 79.9,115.5 84.2,114.3 88.6,116.3 92.9,115.1 97.2,115.1 101.5,115.1 105.9,115.3 110.2,113.9 114.5,115.1 118.8,112.9 123.2,114.1 127.5,112.6 131.8,114.1 136.1,113.6 140.5,114.1 144.8,112.9 149.1,113.6 153.5,111.5 157.8,112.4 162.1,112.6 166.4,115.0 170.8,114.4 175.1,114.8 179.4,111.0 183.7,106.0 188.1,108.6 192.4,112.4 196.7,112.9 201.0,111.4 205.4,109.6 209.7,110.1 214.0,108.1 218.3,112.9 222.7,111.2 227.0,109.8 231.3,112.0 235.6,112.9 240.0,110.0 244.3,108.6 248.6,110.7 252.9,110.1 257.3,108.4 261.6,108.3 265.9,108.6 270.3,111.0 274.6,105.7 278.9,113.1 283.2,111.0 287.6,111.5 291.9,109.1 296.2,112.7 300.5,111.0 304.9,110.8 309.2,107.4 313.5,107.6 317.8,106.4 322.2,108.4 326.5,107.2 330.8,111.9 335.1,111.0 339.5,111.0 343.8,112.9 348.1,111.9 352.4,108.4 356.8,106.0 361.1,106.4 365.4,107.4 369.7,104.1 374.1,100.5 378.4,100.5 382.7,102.6 387.1,100.9 391.4,100.0 395.7,100.0 400.0,100.0 404.4,100.0 408.7,101.2 413.0,100.0 417.3,100.0 421.7,100.0 426.0,100.0 430.3,100.0 434.6,100.0 439.0,100.0 443.3,100.0 447.6,100.0 451.9,100.0 456.3,100.0 460.6,100.0 464.9,100.0 469.2,100.0 473.6,100.0 477.9,100.0 482.2,100.0 486.5,100.0 490.9,100.0 495.2,100.5 499.5,101.0 503.9,100.5 508.2,100.7 512.5,100.2 516.8,100.0 521.2,100.0 525.5,100.0 529.8,100.0 534.1,100.5 538.5,100.7 542.8,100.5 547.1,100.0 551.4,100.3 555.8,100.3 560.1,100.0 564.4,100.0 568.7,100.2 573.1,100.2 577.4,100.2 581.7,100.0 586.0,100.0 590.4,100.0 594.7,100.0 599.0,100.0 603.3,100.0 607.7,100.0 612.0,100.0 612.0,100.0" fill="#8a3f12" fill-opacity="0.14"/><polyline points="28.0,106.2 32.3,105.8 36.7,110.3 41.0,110.0 45.3,109.6 49.6,110.0 54.0,112.0 58.3,114.1 62.6,112.0 66.9,111.2 71.3,113.6 75.6,114.4 79.9,115.5 84.2,114.3 88.6,116.3 92.9,115.1 97.2,115.1 101.5,115.1 105.9,115.3 110.2,113.9 114.5,115.1 118.8,112.9 123.2,114.1 127.5,112.6 131.8,114.1 136.1,113.6 140.5,114.1 144.8,112.9 149.1,113.6 153.5,111.5 157.8,112.4 162.1,112.6 166.4,115.0 170.8,114.4 175.1,114.8 179.4,111.0 183.7,106.0 188.1,108.6 192.4,112.4 196.7,112.9 201.0,111.4 205.4,109.6 209.7,110.1 214.0,108.1 218.3,112.9 222.7,111.2 227.0,109.8 231.3,112.0 235.6,112.9 240.0,110.0 244.3,108.6 248.6,110.7 252.9,110.1 257.3,108.4 261.6,108.3 265.9,108.6 270.3,111.0 274.6,105.7 278.9,113.1 283.2,111.0 287.6,111.5 291.9,109.1 296.2,112.7 300.5,111.0 304.9,110.8 309.2,107.4 313.5,107.6 317.8,106.4 322.2,108.4 326.5,107.2 330.8,111.9 335.1,111.0 339.5,111.0 343.8,112.9 348.1,111.9 352.4,108.4 356.8,106.0 361.1,106.4 365.4,107.4 369.7,104.1 374.1,100.5 378.4,100.5 382.7,102.6 387.1,100.9 391.4,100.0 395.7,100.0 400.0,100.0 404.4,100.0 408.7,101.2 413.0,100.0 417.3,100.0 421.7,100.0 426.0,100.0 430.3,100.0 434.6,100.0 439.0,100.0 443.3,100.0 447.6,100.0 451.9,100.0 456.3,100.0 460.6,100.0 464.9,100.0 469.2,100.0 473.6,100.0 477.9,100.0 482.2,100.0 486.5,100.0 490.9,100.0 495.2,100.5 499.5,101.0 503.9,100.5 508.2,100.7 512.5,100.2 516.8,100.0 521.2,100.0 525.5,100.0 529.8,100.0 534.1,100.5 538.5,100.7 542.8,100.5 547.1,100.0 551.4,100.3 555.8,100.3 560.1,100.0 564.4,100.0 568.7,100.2 573.1,100.2 577.4,100.2 581.7,100.0 586.0,100.0 590.4,100.0 594.7,100.0 599.0,100.0 603.3,100.0 607.7,100.0 612.0,100.0" fill="none" stroke="#8a3f12" stroke-width="2"/><text x="105.9" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">10</text><text x="192.4" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">20</text><text x="278.9" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">30</text><text x="365.4" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">40</text><text x="451.9" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">50</text><text x="538.5" y="196" fill="#7a6a55" font-size="12" font-family="Arial, sans-serif">60</text><circle cx="339.5" cy="111.0" r="5" fill="#f7f1e6" stroke="#8a3f12" stroke-width="2"/><text x="339.5" y="101.0" fill="#1f2328" font-size="13" font-weight="700" text-anchor="middle" font-family="Arial, sans-serif">1</text><circle cx="378.4" cy="100.5" r="5" fill="#f7f1e6" stroke="#8a3f12" stroke-width="2"/><text x="378.4" y="90.5" fill="#1f2328" font-size="13" font-weight="700" text-anchor="middle" font-family="Arial, sans-serif">2</text><circle cx="612.0" cy="100.0" r="5" fill="#f7f1e6" stroke="#8a3f12" stroke-width="2"/><text x="612.0" y="90.0" fill="#1f2328" font-size="13" font-weight="700" text-anchor="middle" font-family="Arial, sans-serif">3</text></svg>
<figcaption>Engine score from my side, move by move (Stockfish, clipped at ±5). The numbers mark the positions below.</figcaption>
</figure>

### Key positions

<div class="board" data-fen="5rk1/2r5/1QN1pqpp/pP1p4/4nP1P/1P4P1/P6K/4RR2 b - - 0 37" data-orientation="black"></div>

*1 · 37.Qxb6 took a pawn; 37...Qb2+ started my counterplay. Engine −0.75 for me.*

<div class="board" data-fen="6k1/2r2r2/2N1p2p/pP1p2p1/4nP1P/1Pq1Q1PK/P7/4RR2 b - - 3 41" data-orientation="black"></div>

*2 · 41.Qe3: by now the engine shows 0.00, and it never moved again.*

<div class="board" data-fen="8/R5k1/3n3p/1r1N4/5K1P/8/8/8 b - - 5 68" data-orientation="black"></div>

*3 · After 68.Ra7+: draw.*

### The full game

```pgn
[Event "RoW Championship 2024 Semi-Final 4"]
[White "Nezuka, Eisque"]
[Black "Schroeer, Egbert"]
[Result "1/2-1/2"]

1. e4 d6 2. d4 Nf6 3. Nc3 g6 4. Be3 c6 5. h3 Bg7 6. f4 O-O 7. Nf3 Nbd7 8. e5
Nd5 9. Nxd5 cxd5 10. Bd3 Qb6 11. Qc1 dxe5 12. dxe5 Qc7 13. Qd2 Nc5 14. O-O b6
15. Rac1 a5 16. Rcd1 f6 17. Bd4 Bh6 18. Kh2 Ne6 19. Be3 Nc5 20. Bb5 Be6 21. g3
Rad8 22. Qe2 Bd7 23. c4 Bxb5 24. cxb5 Bg7 25. Bd4 Rc8 26. Rc1 Qd7 27. b3 fxe5
28. Nxe5 Qe6 29. Rce1 Ne4 30. Nc6 Bxd4 31. Nxd4 Qf6 32. Nc6 e6 33. Qe3 Rce8 34.
Ne5 Rc8 35. Nc6 Rc7 36. h4 h6 37. Qxb6 Qb2+ 38. Kh3 Rff7 39. Qe3 g5 40. Qe2 Qc3
41. Qe3 Qb2 42. Re2 Qf6 43. Rg2 gxh4 44. gxh4+ Kh7 45. Qf3 Nd6 46. f5 Nxb5 47.
Qg3 Rg7 48. Qe5 Rgf7 49. Qg3 Rg7 50. Qe5 Rgf7 51. Qg3 Rg7 52. Qe5 Qxe5 53. Nxe5
Rc3+ 54. Kh2 Rxg2+ 55. Kxg2 exf5 56. Rxf5 Nd6 57. Rf6 Ne4 58. Rf7+ Kg8 59. Ra7
Rc2+ 60. Kf3 Rxa2 61. Ng6 Rf2+ 62. Ke3 Rb2 63. Ne7+ Kf8 64. Nxd5 Nd6 65. Rxa5
Rxb3+ 66. Kf4 Rb5 67. Ra8+ Kg7 68. Ra7+ 1/2-1/2
```

## Why it was a draw

Neither side made a mistake worth more than half a pawn. With engines on both sides, against a CCM, that is what holding looks like.

By the usual Elo formula, a 2165 player would be expected to score about 2.7 points against this field. I scored 5½. {% comment %}Your part: what did eleven draws against 2300s and 2400s teach you?{% endcomment %}

## Tools and weapons

Engines allowed. The tournament ran from September 2024 to April 2026, the time I left ChessBase for HIARCS Chess Explorer. [Back on the Board](https://chess.myvortexcloud.com/Back-on-the-Board) {% comment %}Your part: which tools did you use in this game?{% endcomment %}

## Rating

My ICCF rating was 2165 when the tournament started and is 2185 now, 15 points from 2200. {% comment %}Your part: how much of that came from this tournament?{% endcomment %}

Also: [on ICCF](https://www.iccf.com/game?id=1493063) · [crosstable](https://www.iccf.com/event?id=106913) · [my draws with IM Allyne Smith](https://chess.myvortexcloud.com/RoW-SemiFinals) · [CCM Unes Hassim](https://chess.myvortexcloud.com/RoW-SemiFinals-Hassim) · [IM James Ellis](https://chess.myvortexcloud.com/James-Ellis)

{% comment %}
Sources for this post (not shown on the site):
  Tournament, titles, ratings, places: ICCF crosstable, RoW Championship 2024 SF 4: https://www.iccf.com/event?id=106913
  Format and time control: “First Game Finished – RoW Semi-Finals”, November 2024: https://chess.myvortexcloud.com/RoW-SemiFinals
  Your words: “Back on the Board”, April 2026: https://chess.myvortexcloud.com/Back-on-the-Board
  Expected score: Elo formula 1/(1+10^((R_opp−2165)/400)) over the twelve opponents' ratings: https://www.iccf.com/event?id=106913
  Opening name: Lichess opening list (B07): https://github.com/lichess-org/chess-openings
{% endcomment %}
