* **Installation**
  * **[Linux and Mac](Installation-for-Linux-and-Mac)**
  * **[Windows](Installation-for-Windows)**
* **[Usage](Usage)**
* **[Plot.py - Basic Usage](Plot.py-‐-Basic-Usage)**
* **[Plot.py - Watchlists and presets](Plot.py-‐-Watchlists-and-Presets)**
* **[Plot.py - Drawing Trends and Trading Lines](Plot.py-‐-Drawing-Trends-and-Trading-lines)**
* **[Plot.py - Delivery Analysis using Plot.py and Dget.py](Delivery-Analysis-using-Plot.py-and-Dget.py)**
* **[Configuration](Configuration)**
* **[Automate using Crontab - Linux](Automate-using-Crontab-‐-Linux)**
* **[Automate using ScheduledTasks - Windows](Automate-using-ScheduledTasks-‐-Windows)**
***

An automated python script to download and update NSE stocks, indices, and delivery data.

Stock Data is stored as CSV files and adjusted for splits and bonus.
 - Readily usable with tools like Pandas, Backtrader etc.
 - Usable in Market analysis and technical analysis.

## Features

- Daily EOD data for over 2000 NSE stocks since 1995.
- Stores OHLCV and delivery data of individual stocks and indices in csv files.
- Automatically syncs data up to the current date while keeping track of NSE holidays.
- Makes historical adjustments for splits and bonuses.
- Keeps track of stock ISIN for changes in company/symbol code and applies changes.
- Prints colored alerts when [NIFTY PE](https://www.samco.in/knowledge-center/articles/nifty-50-pe-ratio/) is below 20 and above 25.
- Plot OHLC data with marked support and resistance levels and colored bars for high delivery days.
- Works in both Linux and Windows.

## Notes

- CSV files for OHLC and delivery data can be found in `src/eod2_data/daily` and `src/eod2_data/delivery`.
- All available indices are listed in 'sector_watchlist.csv'. Additional indices can be added by editing this file.
- **Stock data before 2005 may not be fully adjusted** as NSE does not provide adjustment data before this year.