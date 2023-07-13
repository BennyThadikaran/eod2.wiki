From your Windows Desktop,

Press `WIN` + `x` to open an options menu and type `i` to open `PowerShell`

### Get Python3 executable path

The default path should be `C:\Windows\py.exe` unless you installed differently. Type `Get-Command py` and copy the path under `Source`.

![Get-Command py output on PowerShell](https://res.cloudinary.com/doyu4uovr/image/upload/s--SosqXecG--/f_auto/v1689259036/EOD2/Get-Command_lgcrds.png)

### Create some variables.

Make sure the $LOG_FILE is a file on the Desktop, so you know when the script has executed.
```bash
$PY_EXE = 'C:\Windows\py.exe'  # path from above command
$PY_SCRIPT = '<path to EOD2/init.py' # path to EOD2 init.py
$LOG_FILE = 'C:\Users\Tony\Desktop\task.log' # Output of script will be logged to this file
```

### Create a task with [ScheduledTasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/?view=windowsserver2022-ps)

You can just copy paste the next commands into the PowerShell.

This will execute `init.py` and append all output including errors to $LOG_FILE i.e task.log
```bash
$ACTION = New-ScheduledTaskAction -Execute $PY_EXE -Argument "$PY_SCRIPT >> $LOG_FILE 2>&1"
```

This will schedule the task for 7:15pm from Monday to Friday.
```bash
$TRIGGER = New-ScheduledTaskTrigger -Weekly -At 19:15 -DaysOfWeek Monday,Tuesday,Wednesday,Thursday,Friday
```

Finally we register the Scheduled Task with the task name `EOD2`
```bash
Register-ScheduledTask -Action $ACTION -Trigger $TRIGGER -TaskPath 'Benny' -TaskName 'EOD2' -Description 'EOD2 Market data sync'
```
![Register-ScheduledTask output](https://res.cloudinary.com/doyu4uovr/image/upload/s--AQVyWuIo--/f_auto/v1689259037/EOD2/tasksch_eoj0ml.png)

If everything went well you should see the above output.

If you wish to remove the task, open PowerShell and type `Unregister-ScheduledTask -TaskName 'EOD2'` and press enter.

You can read more about [Windows Scheduled tasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/?view=windowsserver2022-ps)