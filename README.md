# Wednesday 25 November 2026

[![news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/SUNJIAN709/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/SUNJIAN709/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125)

A Python program that draws Wednesday 25 November 2026 as one 1024×1024 news page and writes it to `entry.png`. The picture is deterministic: the same source produces the same PNG bytes on every run. It was built for the [make.fun](https://make.fun/bounty/news-image-20261125) coding bounty `news-image-20261125`.

![One day of world news, 25 November 2026](preview/entry.png)

The copy is fixed in `main.py`. The masthead reads **25 / Wednesday / November 2026 / One day of world news**, and the footer repeats the date.

## Features

- Draws a newspaper page: a navy masthead, a red rule, two lead stories, six smaller cards, and a navy footer.
- Gives each story a section label, a headline, a short deck, a color bar, and a pixel icon (station, bar chart, lightning, drone, skyline, tanker, cricket bat, or sun).
- Renders type with a built-in 5×7 bitmap font. Text is drawn in uppercase.
- Encodes the canvas as an 8-bit RGB PNG inside the program.
- Writes the same `entry.png` on every run. `preview/entry.png` is that image.

## Stories on the page

| Section | Headline | Deck |
| --- | --- | --- |
| Asia / Science | Ali reaches Tiangong | First foreign astronaut. Ali, 40, docked 06:35 GMT with Tang Hongbo and Wu Yi, launched from Jiuquan. |
| Americas / Economy | New tariffs, S&P off 2.7% | 14 partners at 20-40%, capped by trade deals. Nasdaq -4.1%, Dow -2%. Late morning PCE 3.3%. |
| Europe / War | Russia cuts Ukraine power | Five regions in the dark. Two killed in Odesa. |
| Africa / War | Drones kill 19 in Blue Nile | Emergency lawyers said RSF drones killed them. |
| Mideast / War | Abuelouf killed with his family | Wife and two children. IDF: military operatives. |
| Mideast / Energy | Two tankers burn, Hormuz Strait | IRGC: mines set fires. Houthis claim Ras Tanura. |
| Asia / Sport | 52-ball List A double century | Sooryavanshi, age 15. 28 sixes, UAE beaten. |
| World / Climate | Pope Leo XIV faults COP31 | No clear commitments. He calls it troubling. |

## Tech stack

- **Python 3.13**, standard library only (`os`, `struct`, `zlib`)
- A canvas with pixels, filled rectangles, circles, rings, thick lines, and scaled glyphs
- A 5×7 font for `A`–`Z`, digits, and ` . , : - / + % & ' ( ) ! `. Any other character is drawn as a blank
- A PNG writer that emits `IHDR`, a zlib-compressed `IDAT` (level 9), and `IEND`

There is no package to install.

## Install and run

Use Python 3.13, then run `main.py` from the repository root:

```bash
git clone https://github.com/SUNJIAN709/news-image-20261125.git
cd news-image-20261125
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The script writes `out/entry.png`. The `out/` directory is listed in `.gitignore`.

`MAKEFUN_OUTPUT_DIR` chooses the output directory. When it is unset, the file is written to `/output/entry.png`. The program creates the directory if it is missing. The file name is always `entry.png`.

## make.fun bounty

This project was built for the make.fun coding bounty [`news-image-20261125`](https://make.fun/bounty/news-image-20261125). The entry point is `main.py`. It writes `entry.png` under `$MAKEFUN_OUTPUT_DIR`, or under `/output` when that variable is unset.

## License

[MIT](LICENSE). Copyright (c) 2026 SUN JIAN.
