# 3-Minute Setup Guide (Windows 10 & Windows 11)

Follow these steps to automatically run the market data sync every weekday after the NSE daily reports are published.

## Step 1: Create the script

In your project folder, create a new file named **`eod.ps1`**.

Copy and paste the following into the file:

```powershell
$LOG_FILE = "$([Environment]::GetFolderPath('Desktop'))\tasks.log"

py init.py >> "$LOG_FILE" 2>&1
```

Save the file.

Above script runs  `init.py` file and saves all output (including errors) to a log file named `tasks.log` on your Desktop. This helps you track what happened each time the script runs.

---

## Step 2: Open PowerShell in the project folder

Open your project folder in **File Explorer**.

Then do one of the following:

* **Recommended:** Right-click inside the folder and choose **Open in Terminal**.
* **Or:** Click the address bar, type `powershell`, and press **Enter**.

A PowerShell window will open in your project folder.

---

## Step 3: Create the scheduled task

Copy and paste the following into PowerShell and press **Enter**.

```powershell
$SCRIPT = Join-Path (Get-Location) "eod.ps1"

$ACTION = New-ScheduledTaskAction `
    -Execute "powershell.exe" `
    -Argument "-ExecutionPolicy Bypass -File `"$SCRIPT`"" `
    -WorkingDirectory (Get-Location).Path

$TRIGGER = New-ScheduledTaskTrigger `
    -Weekly `
    -At 19:15 `
    -DaysOfWeek Monday,Tuesday,Wednesday,Thursday,Friday

Register-ScheduledTask `
    -Action $ACTION `
    -Trigger $TRIGGER `
    -TaskPath "$env:UserName" `
    -TaskName "EOD2" `
    -Description "EOD2 Market data sync"
```

That's it. Your computer will now automatically run the script **every Monday to Friday at 7:15 PM**.

The script's output is saved to **`tasks.log`** on your Desktop.

> **Why 7:15 PM?** NSE daily reports are typically updated after **7:00 PM**, so scheduling the task for **7:15 PM or later** ensures the latest data is available.

## Remove the scheduled task

If you want to stop the automatic execution, open PowerShell and run:

```powershell
Unregister-ScheduledTask -TaskName "EOD2"
```

## Troubleshooting

* **The task did not run**

  * Open **Task Scheduler** and check that the **EOD2** task was created successfully.
  * Review **`tasks.log`** on your Desktop for any error messages.

- **The task did not run**

  * Open **Task Scheduler** by pressing the **Start** button, typing **Task Scheduler**, and selecting it from the results. In the left panel, expand **Task Scheduler Library**, then look for your username folder (if present) and locate the **EOD2** task. Confirm that the task exists and check its status and last run result.
  * Review **`tasks.log`** on your Desktop for any error messages.
