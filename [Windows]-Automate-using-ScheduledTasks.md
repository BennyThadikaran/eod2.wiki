From your Windows Desktop,

Press `WIN` + `x` to open an options menu and type `i` to open `PowerShell`

### 1. Get Python3 executable path

The default path should be `C:\Windows\py.exe` unless you installed differently. Type `Get-Command py` and copy the path under `Source`.

![Get-Command py output on PowerShell](https://res.cloudinary.com/doyu4uovr/image/upload/s--SosqXecG--/f_auto/v1689259036/EOD2/Get-Command_lgcrds.png)

### 2. Create some variables.
`$PY_EXE` is the python executable path. This is from Step 1.
```bash
$PY_EXE = 'C:\Windows\py.exe'
```

Replace the `<init.py-path>` below with the full path to `init.py` in the project folder.
```bash
$PY_SCRIPT = '<init.py-path>'
```

`$LOG_FILE` is the path to log the output of the script. So you know if the script ran or if any errors occurred. I prefer this file on my Desktop, so whenever the file appears on my Desktop, i can read and delete it.

Don't forget to replace `<userName>` with your Windows user name.
```bash
$LOG_FILE = 'C:\Users\<userName>\Desktop\task.log'
```

### 3. Create a task with [ScheduledTasks](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/?view=windowsserver2022-ps)

Now that the variables are defined, you can just copy paste the next commands into the PowerShell and press enter.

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

**NSE Daily reports are updated after 7 pm, so ideally schedule script execution post 7 pm only.**