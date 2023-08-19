This is part 3 of the 4 part series on Plot.py. If you haven't read the previous parts, please use the links below:
- [Plot.py - Basic Usage](Plot.py-‐-Basic-Usage)
- [Plot.py - Watchlists and Presets](Plot.py-‐-Watchlists-and-Presets)
- [Delivery Analysis - Using plot.py and dget.py](Delivery-Analysis-using-Plot.py-and-Dget.py)
- [Configuration](Configuration)

## Delivery Data

When you purchase a share and hold it for the next day or for an indefinite period, we call it a delivery trade.

This is different from intra day trades where you buy and sell shares the same day.

You buy and hold a share in anticipation that the share price will rise tomorrow or in the near future. This is the basis of **delivery analysis**.

When lots of buyers are taking delivery it indicates a bullish sentiment on the stock.

We can track the delivery data, looking for spikes in delivery volumes to indicate this bullish sentiment.

To do this, you take the moving average of the delivery data over x days and look for above average delivery.

## Quantity Per Trade

We have 2 broad categories of players in the market: Retailers and Institutions.

Retailers are the small players like me and you. We purchase in small quantities like a few hundred to thousand shares.

Institutions are the big players. To gain an understanding of the quantities they trade, have a look at the bulk and block deals on NSE's Daily report. I took an average of the 'Quantity Traded' on 17th Aug 2023 bulk deals report. It was 10 lakh shares!

**Institutional Money (IM)** is what drives the market. We can track the presence of **IM** by looking at the quantity per trade.

**Quantity per trade** is calculated by dividing the 'Total Traded Quantity' by 'No of Trades'

We take the moving average of Quantity per trade and look for spikes above average.

> Note: Going forward i will refer to:
> - Institutional Money as **IM**
> - Delivery Quantity as **DQ**
> - Units per trade as **TQ**

Now that we covered the basics, let proceed to the fun portion. 

## Delivery mode

Use the `--dlv` option to plot delivery data on a chart

`py plot.py --sym glenmark --date 2023-05-23 --period 115 --dlv`

Above i have called for Glenmark delivery chart upto 23rd May 2023 and plotting 115 candles (so we can see the finer details :sunglasses:)

![Glenmark Delivery mode chart 23 May 2023](https://res.cloudinary.com/doyu4uovr/image/upload/s--knbRWhva--/c_scale,f_auto,w_800/v1692361362/EOD2/glenmark-delivery-mode_n2zd3o.png)

[Click here for a larger image](https://res.cloudinary.com/doyu4uovr/image/upload/s--X2WCfMIa--/f_auto/v1692361362/EOD2/glenmark-delivery-mode_n2zd3o.png)

Dividing the delivery data with its moving average (Default 60) give us a multiple of the average.
A delivery multiple above 1 is above average delivery and vice versa.

The chart above show 4 different colored candles.

- ![Red](https://placehold.co/15x15/ff0000/ff0000.png) `2x delivery`
- ![DarkOrange](https://placehold.co/15x15/ff8c00/ff8c00.png) `1.5x delivery`
- ![Blue](https://placehold.co/15x15/4961e9/4961e9.png) `> 1x delivery`
- ![Grey](https://placehold.co/15x15/a9a9a9/a9a9a9.png) `Below average delivery`

Candles with both `DQ` and `TQ` greater than 1.2x signals the presence of `IM`. These are marked with a **Dark blue star**.

## Analysing the chart

Studying delivery chart in isolation is not useful. High DQ days do not guarantee profitable outcomes.

DQ and IM days show the importance attributed by the market at the price level. The high and low price can be treated as a demand zone.

Once you take note of these zones look for confluence from other sources:
- Volume and price behavior around the level.
- Presence of other support and resistance levels
- Presence of important Moving averages

This will increase the probabilities in your favor when planning your trades.

I've personally like to combine volume, support resistance lines along with 50 and 200 SMA like below:

`py plot.py --sym glenmark --dlv --date 2023-05-23 --period 130 -v --snr --sma 50 200`

Going back to Glenmark chart from 23rd May 2023; i added volume, support & resistance lines and sma.

![Glenmark chart from 23 May 2023 with volume, sma and suport & resistance](https://res.cloudinary.com/doyu4uovr/image/upload/s--N6dFaMJX--/c_scale,f_auto,w_800/v1692369947/EOD2/glenmark-vol-sma-snr-dlv_y2fakt.png)

[Click here for larger image](https://res.cloudinary.com/doyu4uovr/image/upload/s--BLR2iKL9--/f_auto/v1692369947/EOD2/glenmark-vol-sma-snr-dlv_y2fakt.png)

## Dget.py

Plot.py provides a visual representation of the data. Its useful to occasionally look at the numbers. Dget.py provides the delivery and volume numbers for deeper analysis. It has similar options to plot.py.

You can provide a list of symbols with `--sym`

`py dget.py --sym tcs hcltech apltld hdfcbank pnb`

or create a watchlist and pass it using `--watch`

`py dget.py --watch mywatchlist`

The data below is shown in multiples on their average. Values > 1 is above average and < 1 is below average. Volume is a multiple of average volume over 30 days.

![Output of dget.py](https://res.cloudinary.com/doyu4uovr/image/upload/s--GnF_QXFT--/c_scale,f_auto,w_749/v1692426345/EOD2/dget-basic_cy2bsp.png)

To lookup data on individual stocks for the past several days, use `-l` or `--lookup` passing the symbol name.

`py dget.py -l hindunilvr`

![output of py dget.py --lookup hindunilvr](https://res.cloudinary.com/doyu4uovr/image/upload/s--RMntAPd5--/f_auto/v1692426345/EOD2/dget-lookup-hindunilvr_storph.png)

## Adding and removing watchlists with Dget.py
Adding and removing watchlists works exactly the same as the options in plot.py

To add a new watchlist, use `--watch-add` passing a watchlist name and filename. (File must exist in the `src/data` folder.)

`py dget.py --watch-add mywatchlist mywatchlist.csv`

To remove a watchlist, use `--watch-rm` passing the watchlist name.

`py dget.py --watch-add mywatchlist`

In the next section, I'll show you how to [configure and customise EOD2](Configuration)