> [!NOTE]
> This Wiki page is generated from [docs/user-guide/14-divider-bank.md](https://github.com/napolitano/eurorack-clock-firmware/blob/2107a8f4dddf4a0970d91a5aaa9e22e4c46a50a7/docs/user-guide/14-divider-bank.md). Edit the repository source rather than the Wiki directly.

<!-- Author: Axel Napolitano | License: PolyForm-Noncommercial-1.0.0 -->

# 14 Divider Bank

Divider Bank is intentionally simple: choose one divider family and one shared gate length, then patch the eight outputs.

![Divider Bank performance screen in the PRIME family, showing eight compact output slots below the centered BPM with ×1 followed by the selected fixed prime divisions.](https://github.com/napolitano/eurorack-clock-firmware/raw/2107a8f4dddf4a0970d91a5aaa9e22e4c46a50a7/docs/manual-source/assets/performance-divider-bank-play.png)

| Family | OUT 1–8 |
| --- | --- |
| `POW2` | ×1, ÷2, ÷4, ÷8, ÷16, ÷32, ÷64, ÷128 |
| `INT` | ×1, ÷2, ÷3, ÷4, ÷5, ÷6, ÷7, ÷8 |
| `PRIME` | ×1, ÷2, ÷3, ÷5, ÷7, ÷11, ÷13, ÷17 |

There are no fake per-channel settings in this topology because the outputs are intentionally derived from one shared divider source.

<h6 align="center">From Munich with &#9829;</h6>
