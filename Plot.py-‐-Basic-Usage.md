Plot.py has been rewritten to provide improved, customizable charts and new indicators for analysis. It adds new visual tools for delivery analysis. It works like any command line application with options.

Note: Plot.py requires the latest mplfinance version 0.12.10b0 or higher which provides support for labeling chart plots.

If you havent updated yet, run: 

```
pip install -U mplfinance
```

This tutorial divided into 4 parts
- [Plot.py - Basic Usage](Plot.py-‐-Basic-Usage)
- [Plot.py - Watchlists and Presets](Plot.py-‐-Watchlists-and-Presets)
- [Delivery Analysis - Using plot.py and dget.py](Delivery-Analysis-using-Plot.py-and-Dget.py)
- [Configuration](Configuration)

## Plotting a chart
To plot a single chart, use the `--sym` option providing the symbol name. You can also provide multiple symbols but for now lets stick to one.

```py plot.py --sym tcs```

![TCS basic chart](https://res.cloudinary.com/doyu4uovr/image/upload/s--QXtRdEkQ--/c_scale,f_auto,w_800/v1692094406/EOD2/plot-tcs-basic_h7uksp.png)

Press 'q' to quit the chart. [See Matplotlib keyboard shortcuts](https://matplotlib.org/stable/users/explain/interactive.html#navigation-keyboard-shortcuts)

By default, plot.py uses the daily timeframe. To display weekly timeframe charts, use `--tf` option passing the 'weekly' argument.

```py plot.py --sym tcs --tf weekly```

## Study Charts from specific dates
Its 17th Aug 2023 today, if i want to study charts from 17th March 2023; i can use `--date` option passing the date in ISO format (YYYY-MM-DD)

This is useful to study charts during specific periods without future bias.

```py plot.py --sym 'nifty 50' --date 2023-03-17```

![Nifty 50 chart on 17 March 2023](https://res.cloudinary.com/doyu4uovr/image/upload/s--nxsEG6N---/c_scale,f_auto,w_800/v1692262430/EOD2/nifty50-2023-03-17_g4vmch.png)

## Chart Indicators

### Volume

To add volume, use `-v` or `--volume`

```py plot.py --sym sunpharma -v```

![Sunpharma chart with volume](https://res.cloudinary.com/doyu4uovr/image/upload/s---p2xfS4d--/c_scale,f_auto,w_800/v1692094406/EOD2/plot-sunpharma-volume_vilm9x.png)

### Moving Averages

To add **Simple moving average** to the chart, use `--sma`.

```py plot.py --sym icicibank --sma 50```

To add **Exponential moving average**, use `--ema`.

```py plot.py --sym icicibank --ema 30```

> EMA is calculated exactly the same as TradingView. (Switch on adjusted prices to compare)

To add multiple moving averages, use space separated values.

```py plot.py --sym icicibank --sma 50 100 200```

![Icicibank chart with 50, 100 and 200 sma](https://res.cloudinary.com/doyu4uovr/image/upload/s--Pkmp5Ga---/c_scale,f_auto,w_800/v1692096798/EOD2/icicibank-sma_fwisjo.png)

### Dorsey Relative Strength

This is calculated by dividing the stock closing price by the index closing price. It uses 'Nifty 50' by default but can be configured to use any index.

A rising RS indicates the stock is outperforming the index and vice versa. You can read this excellent article on [Dorsey Relative Strength - chartmill.com](https://www.chartmill.com/documentation/technical-analysis/indicators/34-Dorsey-Relative-Strength) for more info.

To add this indicator to chart, use `--rs` option

```py plot.py --sym escorts --rs```

![Escorts chart with Dorsey Relative strength indicator](https://res.cloudinary.com/doyu4uovr/image/upload/s--0hay5nIL--/c_scale,f_auto,w_800/v1692094406/EOD2/escorts-rs_yvlomr.png)

### Manfeild Relative Strength

I read about this indicator in Stan Weinstein's book 'Secrets For Profiting in Bull and Bear Markets'. I highly recommend you to read the book.

The Manfeild Relative Strength (MRS) is calculated by dividing the regular RS by its 52 period moving average.

MRS = ( RS / SMA(RS, 52) - 1 ) * 100

This essentially compares the RS to its 52 period moving average. The MRS value less than 0, indicates the RS line is below the moving average and vice versa.  

> An RS line along with a moving average of RS line would display the same information as MRS.

You can read more on [Manfeild Relative Strength - chartmill.com](https://www.chartmill.com/documentation/technical-analysis/indicators/35-Mansfield-Relative-Strength). Also read Stan Weinstein's book which provides numerous examples on using this indicator.

To add this indicator to chart, use `--m-rs` option. It is best used with the weekly chart.

```py plot.py --sym 'm&m' --tf weekly --m-rs```
> Take note 'm&m' in single quotes. Stocks with '&' and \<space\> characters in the name must be quoted to avoid errors.
>
> Other examples would be 'nifty 50', 'il&fseng'.

![M&M weekly chart with Manfield relative strength indicator](https://res.cloudinary.com/doyu4uovr/image/upload/s--C4VeikN8--/c_scale,f_auto,w_800/v1692094406/EOD2/m_m-weekly-mrs_paiiq4.png)

Notice the helpful zero line (dashed line) on the indicator in the chart above.

By default, MRS uses **52 on weekly and 60 on daily to calculate moving average.** Both are configurable.

**To replicate the charts from Stan Weinstein's book, see below**

```py plot.py --sym tcs --tf weekly -v --m-rs --sma 30```

![TCS weekly chart with 30 Week MA, Manfield RS and volume](https://res.cloudinary.com/doyu4uovr/image/upload/s--8i_eMc1u--/c_scale,f_auto,w_800/v1692094407/EOD2/tcs-weekly-stan_pxs8bv.png)

### Support and Resistance
We can plot support and resistance lines on chart with the `--snr` option.

- A resistance level is marked when, 2 candles with successive highs are followed by 2 candles with successive lows.
- A support level is marked when, 2 candles with successive lows are followed by 2 candles with successive highs.

To simplify, its a 4 bar V shaped price rejection. It's not perfect but does its job reasonably well. See the chart below.

![Ratnamani weekly chart with support and resistance](https://res.cloudinary.com/doyu4uovr/image/upload/s--Q4wvVeE0--/c_scale,f_auto,w_800/v1692098752/EOD2/ratnamani-weekly-snr_qyjrxe.png)

## Limiting Number of Candles plotted

By default, plot.py will plot 160 candles on daily and 140 candles on weekly. This is configurable but you can also use the `--period` passing an integer for the number of candles.

```py plot.py --sym apollotyre --period 60```

Use it to get a larger perspective or narrow your focus on a particular region of the chart. You can combine it with the [date option](#study-charts-from-specific-dates) for better result.

## Save Charts to File
The chart window provides many features like displaying candle values, dates etc and mouse/keyboard interaction with the chart.

If you prefer to save the charts to a file, you can do so with `--save` option.

_The images are large so set your image viewer to resize to screen width._

Play around with these options and familiarize yourself. If you forget any of the options or need a reminder, use `-h` or `--help` to display the help.

`py plot.py -h`

or

`py plot.py --help`

You don't have to type all these options every time. I will show you an easier way in the next section with [watchlists and presets](Plot.py-‐-Watchlists-and-Presets).