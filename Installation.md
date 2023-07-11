## Installation

To clone the repo and the `eod2_data` submodule

```
git clone --recurse-submodules https://github.com/BennyThadikaran

pip install requests pandas mplfinance
```

Mplfinance is optional. Only required for plotting data using plot.py

`eod2_data` folder contains all the csv data files.

Run `$ py init.py` to get the latest data.

> If you cloned the repo without `--recurse-submodules` and the eod2_data folder is empty, run `git submodule update` to resolve.

To update the latest code changes without affecting eod2_data, run `git pull` from the project root folder.

**For Non Git Users**

Download the zip file for this repository and extract the contents.

Install the dependencies.
`$ pip install requests pandas mplfinance`

Run `$ py setup.py` from the project directory to download and extract the eod2_data.

Run `$ py init.py` to get the latest data.

Ideally run `init.py` daily or atleast weekly after 7pm India Time to keep your data in sync.