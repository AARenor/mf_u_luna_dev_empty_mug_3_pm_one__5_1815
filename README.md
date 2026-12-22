# Empty mug, 3 PM

A tiny Python 3.13 program that writes a short afternoon-refill message from an empty desk mug. It uses only the Python standard library and does not use the network.

## Run

From the repository root:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/` if needed and writes `out/entry.txt`. The program prints the message character count to stderr. If `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used when set; otherwise the destination is `/output`.

The file contains the UTF-8 bytes for the message, with no trailing newline added. The message is held as one string constant in `main.py`, and the program asserts its length is between 1 and 280 characters.

[![make.fun · u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
[![rank](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/AARenor/mf_u_luna_dev_empty_mug_3_pm_one__5_1815/rank.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/leaderboard)
[![reward](https://make.fun/badge/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255/AARenor/mf_u_luna_dev_empty_mug_3_pm_one__5_1815/reward.svg)](https://make.fun/bounty/u-luna-dev-empty-mug-3-pm-one-text-160-characters-0d011255)
