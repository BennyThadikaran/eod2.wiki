EOD2 requires Python 3 (version 3.7 or greater) and pip3.

Git users can see instructions at the bottom. Its not the typical git clone, so read carefully.

`Pandas` and `Requests` are the primary dependencies. **Mplfinance is optional but recommended.** Mplfinance is required for running plot.py, which provides all the analysis and visualization tools to study the market data. Instruction below will setup everything for you.

`src/eod2_data` folder contains all the stock data in `daily` and `delivery` folders.

**_Important: Make sure to read the wiki on Usage. Please raise an issue if you have any difficulty is installing or using my scripts. I respond to all issues and questions_ :relaxed:**

## For Non Git Users

Download the zip file for this repository and extract the contents.

Open the project folder in `File Explorer` and press `ALT + f` to open file menu and press `r` to open `PowerShell` in the project folder.

Copy-paste the below commands into `PowerShell`

### Install the dependencies using pip3.

```bash
pip install -r requirements.txt
```

### Download eod2_data

Run `setup.py` to download and extract the `eod2_data` folder. This folder contains all the stock data in `daily` and `delivery` folders

```bash
py setup.py
```

### Sync latest Stock data

Switch to `src` folder and run `init.py` to get updated with the latest data.

```bash
cd src\
py init.py
```

## For Git users

To clone the repo and the `eod2_data` submodule

```bash
git clone --recurse-submodules https://github.com/BennyThadikaran/eod2.git
```

> If you cloned the repo without `--recurse-submodules` and the eod2_data folder is empty, run `git submodule update --init` to resolve.

### Install Dependencies with pip3

```bash
pip install -r requirements.txt
```

### Sync latest Stock data

Switch to `src` folder and run `init.py` to get the latest data.

```bash
cd src\
py init.py
```

To update the latest code changes without affecting `src\eod2_data` folder, run `git pull` from the project root folder.