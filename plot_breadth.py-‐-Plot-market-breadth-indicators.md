## Overview

`plot_breadth.py` is a command-line tool that plots a stock market index alongside a selected market breadth indicator. 

It helps visualize how broad or strong a market move is relative to the index price.

Before proceeding, make sure all data and indicators are up-to-date

1. Sync EOD2 data to the latest date - `py init.py`

2. Sync the breadth indicators to the latest date - `py market_breadth_sync.py`

## Basic Usage

```bash
py plot_breadth.py -ind <indicator>
```

---

## Arguments

### Required

#### `-ind` (Indicator)

Select one of the following:

| Value      | Description                    |
| ---------- | ------------------------------ |
| `sma`      | % of stocks above 50 & 200 SMA |
| `50`       | % of stocks above 50 SMA       |
| `200`      | % of stocks above 200 SMA      |
| `nethighs` | Net 52-week highs              |
| `adline`   | Advance-Decline line           |
| `osc`      | McClellan Oscillator           |

---

### Optional

#### `-i`, `--index`

- Default: `"nifty 50"`
- Specifies which index to plot

```bash
-i "nifty 500"
```

---

#### `--tf` (Timeframe)

- `D` = Daily (default)
- `W` = Weekly

```bash
--tf W
```

---

#### `--period`

- Number of data points to display
- Default: `160`

```bash
--period 300
```

---

## Examples

### Plot index with % above 50 SMA

```bash
py plot_breadth.py -ind 50
```

---

### Plot both 50 & 200 SMA breadth

```bash
py plot_breadth.py -ind sma
```

---

### Weekly chart with McClellan Oscillator

```bash
py plot_breadth.py -ind osc --tf W
```

---

### Custom index with more history

```bash
py plot_breadth.py -i "nifty 500" -ind adline --period 300
```

---

## Output

### Standard Indicators

- Single chart
- Index plotted on primary axis
- Indicator plotted on secondary axis

### McClellan Oscillator (`osc`)

- Two-panel chart:
  - Top: Index price
  - Bottom: Oscillator
    - Includes zero line
    - Positive/negative regions highlighted

---

## Summary

Use this CLI to compare index price action with internal market strength indicators, helping identify trend confirmation and potential divergences.