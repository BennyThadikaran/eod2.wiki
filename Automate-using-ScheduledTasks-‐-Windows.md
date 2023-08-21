**Copy below lines and save it as `eod.ps1` in the project folder.**
```bash
$LOG_FILE = "$([Environment]::GetFolderPath('Desktop'))\tasks.log"

py init.py >> "$LOG_FILE" 2>&1
```
The above script will run `py init.py` and save all output to `tasks.log` on your Desktop.

### Create a task with [ScheduledTasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/?view=windowsserver2022-ps).

Open the project folder in **` File Explorer `.** Press `ALT + f` to open the file menu. Press `r` to open **` PowerShell `** in the project folder.

Copy-paste the below commands into `PowerShell` and press enter. 
```bash
$ACTION = New-ScheduledTaskAction -Execute "powershell.exe" -Argument ".\eod.ps1" -WorkingDirectory (Get-Location).path

$TRIGGER = New-ScheduledTaskTrigger -Weekly -At 19:15 -DaysOfWeek Monday,Tuesday,Wednesday,Thursday,Friday

Register-ScheduledTask -Action $ACTION -Trigger $TRIGGER -TaskPath "$env:UserName" -TaskName 'EOD2' -Description 'EOD2 Market data sync'
```

1. The First line creates a task to execute `eod.ps1` from the project folder.
1. The Task will run at 7:15 pm from Monday to Friday.
2. The last line will register the Scheduled Task with the task name `EOD2`.

If you wish to remove the task, open PowerShell and type `Unregister-ScheduledTask -TaskName 'EOD2'` and press enter.

You can read more about [Windows Scheduled tasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/?view=windowsserver2022-ps).

**NSE Daily reports get updated after 7 pm, so preferably schedule script execution post 7 pm only.**