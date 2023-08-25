_**25th Aug 2023: Sleeker Datetime ticker. Hovering over bars displays a nicely formatted OHCLV data in top right corner of Chart.**_

**_19th Aug 2023: Major update to `plot.py` and `dget.py`, minor changes in `init.py`_**
   - Rewrite of `plot.py` with improved chart features, indicators, and multiple options and configurations.
   - A new delivery mode is available in `plot.py` to visualize the NSE delivery data.
   - `dget.py` and `lookup.py` rolled into a single script with updated options.
   - **_mplfinance_** dependency is updated to version `0.12.10b0` (support for legend labels).
   - Wiki updated with the latest documentation..

_**22nd Jul 2023: Major changes to folder structure, centralized configuration, and code improvements.**_
   - All EOD2 python code moved into the `src` folder. It provides separation of core python code from other files. Also useful for those using python venv within the project root.
   - EOD2 configuration located in defs/Config.py. To override the config, create a user.json in the defs folder. See [the wiki on configuration](Configuration).

_**10th Jul 2023: Added an optional feature to format bhavcopy in Amibroker format.**_
   - ~~To enable this feature, edit `Config.py` and set `AMIBROKER = True`.~~ See [wiki on configuration](https://github.com/BennyThadikaran/eod2/wiki/Usage#configuration).
   - On the first run, 365 days of bhavcopy data is downloaded and formatted into eod2_data/amibroker folder.
   - ~~Executing `py defs.py` will now print the script version and configuration info.~~. Use `py init.py -v` for version and `py init.py -c` for configuration.

_**23rd May 2023: Major rework on the code and newly added features**_
  - **New Rollback feature:** Any errors during the data sync process can result in partially updated files and is a mess to resolve. With the updated code, changes are rolled back to the last updated date without any manual intervention.
  - All the data files have moved into a submodule, separated from the actual code. ([see eod2_data](https://github.com/BennyThadikaran/eod2_data)). Commit logs will now be much cleaner.
  - Repo downloads are much faster.

_**13th Jan 2022: EOD2 now uses the _pathlib_ module for handling file paths. It resolves file path errors on the Windows platform.**_