`$ py init.py`

Output

```
Updating NSE actions file
Downloading Files
Starting Data Sync
EOD sync complete
Index sync complete.
Makings adjustments for splits and bonus
PDSL: face value split (sub-division) - from rs 10/- per share to rs 2/- per share
Cleaning up files
0 files deleted
26 Aug 2022: Done
```

For Linux users: **[Automate eod2 using crontab](automate.md)**

For Windows users: **[Automating Python Scripts Using Windows Task Scheduler ](https://www.shortautomaton.com/automating-python-scripts-using-windows-task-scheduler/)**

### Plotting candlesticks, delivery, and support & Resistance

`py plot.py tcs`

![plot screenshot](https://raw.githubusercontent.com/BennyThadikaran/eod2/main/images/plot.png)

Dark Blue bars represent above-average delivery and traded volume.
[See Analysing Delivery data](delivery-analysis.md).

Horizontal lines mark support and resistance.

By default:

- plot.py uses 60 days average to compare delivery and traded volume.
- 180 trading days are plotted.

To change this, plot.py takes additional integer arguments:

> plot.py \<symbolcode\> \<Average Days\> \<plot period\>

`py plot.py tcs 30 60`

### Delivery analysis

See [Analysing delivery data](delivery-analysis.md) for explanation.

> dget.py [\<symbol1\> \<symbol2\> ...]

`py dget.py hdfcbank marksans idfcfirstb`

![dget.py screenshot](https://raw.githubusercontent.com/BennyThadikaran/eod2/main/images/dget-args.png)

`py dget.py`

![dget.py screenshot](https://raw.githubusercontent.com/BennyThadikaran/eod2/main/images/dget.png)

If no symbols are specified, a default list of symbols are displayed.
To edit this list, open dget.py in a text editor and edit the symbols in the watch variable.

```
if len(argv) == 1:
    #### EDIT YOUR WATCHLIST HERE ####
    watch = ["AMARAJABAT", "APLLTD", "AUROPHARMA", "DIXON", "GODREJCP", "GODREJIND", "HCLTECH", "INFY", "LATENTVIEW", "M&M", "MARKSANS", "MOL", "TATAPOWER", "TCS"]
    # DO NOT EDIT BELOW THIS LINE
else:
    watch = argv[1:]
```