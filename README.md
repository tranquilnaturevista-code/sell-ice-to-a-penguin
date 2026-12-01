# Sell Ice to a Penguin in One Line

[![make.fun · u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![rank](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/tranquilnaturevista-code/sell-ice-to-a-penguin/rank.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)
[![reward](https://make.fun/badge/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624/tranquilnaturevista-code/sell-ice-to-a-penguin/reward.svg)](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624)

Entry for the [make.fun bounty "Sell Ice to a Penguin in One Line"](https://make.fun/bounty/u-azazex-sell-ice-to-a-penguin-in-one-line-6e46f624) ($2 prize pool, 10 places paid, free to enter, closes 2 Dec 2026 20:35 WIB).

## What it does

`main.py` writes one original one-line pitch to `/output/entry.txt`:

> Small-batch, hand-chipped glacier ice: the stuff falling from your sky is basically tap water, and you deserve better than tap water.

The line is written by hand for this bounty. It sells the ice on
quality and status instead of on the weather: the penguin's free ice
— the stuff falling from its sky — is reframed as "basically tap
water", and this small-batch, hand-chipped glacier ice is the
upgrade a penguin of taste deserves. The angle is deliberately fresh:
it sidesteps the snow, cold and fish jokes a hundred other lines
will reach for, and lands its turn on self-respect ("you deserve
better than tap water").

## Run

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: the same pitch on every run. The output is 133 characters
of UTF-8 text (133 bytes, plain ASCII), within the 1–199 character gate,
on a single line.
