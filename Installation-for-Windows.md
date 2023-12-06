EOD2 requires Python 3 (version 3.7 or greater) and pip3.

Git users can see instructions at the bottom. It's not the typical git clone, so read carefully.

`src/eod2_data` folder contains all the stock data in `daily` and `delivery` folders.

**IMPORTANT**: _Make sure to read the wiki on Usage. Please raise an issue if you have any difficulty installing or using my scripts. I respond to all issues and questions_ :relaxed:

## For Non-Git Users ([Git instructions below](#for-git-users))

### 1. Download the zip file for this repository and extract the contents.

Open the project folder in `File Explorer` and press `ALT + f` to open the file menu and press `r` to open `PowerShell` in the project folder.

Copy-paste the below commands into `PowerShell`

### 2. Install the dependencies using pip3.

```bash
pip install -r requirements.txt
```

### 3. Download eod2_data

Run `setup.py` to download and extract the `eod2_data` folder. This folder contains all the stock data in `daily` and `delivery` folders

```bash
py setup.py
```

### 4. Sync the latest Stock data

Switch to the `src` folder and run `init.py` to get updated with the latest data.

```bash
cd src\
py init.py
```

## For Git users

### 1. To clone the repo and the `eod2_data` submodule

```bash
git clone --recurse-submodules https://github.com/BennyThadikaran/eod2.git
```

> If you cloned the repo without `--recurse-submodules` and the eod2_data folder is empty, run `git submodule update --init` to resolve.

### 2. Install Dependencies with pip3

```bash
pip install -r requirements.txt
```

### 3. Sync the latest Stock data

Switch to the `src` folder and run `init.py` to get the latest data.

```bash
cd src\
py init.py
```

## Updating the GIT repo

New features, bugfixes and code improvements are regularly posted to the repo. 

1. `cd` into your eod2 folder.
2. Run `git pull` to update your code.
3. Install all dependencies with `pip install -r requirements.txt`.

This will not update `src/eod2_data` folder.

## Update `eod2_data` folder

`cd` into your `src/eod2_data` folder and run the below commands.

```bash
git reset --hard HEAD
git clean -f
git pull
```

Finally run `init.py` to sync the data.
