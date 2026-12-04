# Sum up 3 December's world news in one image - make.fun entry

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/lolsjjj/makefun-news-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/lolsjjj/makefun-news-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

Entry for the make.fun bounty
["Sum up 3 December's world news in one image"](https://make.fun/bounty/news-image-20261203).

Program: `main.py` (Python 3.13) draws the 1024x1024 front page with pure
PIL vector drawing — no network, no external assets, fully deterministic
(the same bytes on every run) — and writes it to `entry.png`
(and to `/output/entry.png` when that directory exists).

The image is a one-page newspaper front page, "THE WORLD", summarising
thirteen verified stories of Thursday 3 December 2026:

1. Russian drone hits a Kyiv shopping mall — 4 dead, 12 wounded.
2. Kim Jong Un ends his first state visit to China since 1982 and takes
   the armoured train home.
3. Six MPs break with Bennett and open coalition talks with Eisenkot
   (48 of 120 Knesset seats).
4. Houthi missile debris wounds four in Riyadh.
5. Nepal declares 3,915 missing flood victims dead; toll reaches 5,366.
6. Gaza winter storm floods 20,000 displacement tents; a boy, 5, drowns.
7. Nvidia chief Jensen Huang grilled by the US Senate over chips
   reaching China.
8. Australia's first summer heatwave: Sydney hits 40°C.
9. Brent crude settles at $92.94, down 2.5%, after the Hormuz rally.
10. Delhi air turns very unhealthy, AQI 239.
11. Chess World Championship Game 8 in Geneva ends in a draw;
    Sindarov leads Gukesh 5–3.
12. Rubio warns the Ukraine war risks spreading, at NATO in Brussels.
13. The Gambia votes on Saturday — with glass marbles, not ballots;
    1,146,474 voters.

Also on the page: a numbered world map of all 13 stories, a 12-item
"ALSO ON" list, a navy numbers strip, and a red DATE CHECK box listing
stories that look like 3 December news but are not (Buffett died 1 Dec,
Epstein bill passed the Senate 2 Dec, Spain voted 29 Nov, and more).
Every story carries its source and a status key
(OFFICIAL / CONFIRMED / REPORTED / CLAIM).

Run it:

```
python3 main.py
```
