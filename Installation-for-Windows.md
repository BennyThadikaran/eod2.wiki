EOD2 requires Python and pip version 3 preferably the latest stable version.

Git users can see instructions at the bottom. Its not the typical git clone, so read carefully.

### For Non Git Users

Download the zip file for this repository and extract the contents.

Open the project folder in `File Explorer` and press `ALT + f` and press `r` to open `PowerShell` in the project folder.

Copy-paste the below commands into `PowerShell`

Install the dependencies using pip3.

```bash
pip install -r requirements.txt
```

Run `setup.py` to download and extract the `eod2_data` folder. This folder contains all the stock data in `daily` and `delivery` folders

```bash
py setup.py
```

Run `src\init.py` to get updated with the latest data.

```bash
py src\init.py
```

### For Git users

To clone the repo and the `eod2_data` submodule

```bash
git clone --recurse-submodules https://github.com/BennyThadikaran/eod2.git
```

> If you cloned the repo without `--recurse-submodules` and the eod2_data folder is empty, run `git submodule update --init` to resolve.

Install Dependencies with pip3

```bash
pip install -r requirements.txt
```

Run `src\init.py` to get the latest data.

```bash
py src\init.py
```

`Pandas` and `Requests` are the primary dependencies. Mplfinance is optional. Only required for plotting data using plot.py

`src\eod2_data` folder contains all the stock data in `daily` and `delivery` folders

To update the latest code changes without affecting `src\eod2_data` folder, run `git pull` from the project root folder.