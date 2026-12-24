# Installation & Operation

The MICADAS AMS simulator is a small Python web application (FastAPI +
uvicorn). It has no database and no build step — install Python, install two
packages, start the server, open a browser.

**Requirements:** Python 3.9 or newer, ~50 MB disk space, any modern browser
(Chrome, Edge, Firefox, Safari). No GPU needed.

---

## macOS (workstation or server)

Python 3 ships with macOS / the Xcode command-line tools. Then:

```bash
# 1. Copy or clone the AMS-Simulation folder onto the machine, e.g.:
cd ~/Apps
git clone <your-repo-url> AMS-Simulation   # or just copy the folder

# 2. Start (first run creates a virtual environment and installs packages):
cd AMS-Simulation
./run.sh
```

Open **http://127.0.0.1:8550** in a browser. Stop with `Ctrl+C`.

If `./run.sh` is not executable after copying: `chmod +x run.sh`.

## Windows (workstation or server)

1. Install Python 3 from <https://www.python.org/downloads/> —
   during setup, tick **"Add python.exe to PATH"**.
   (On Windows Server you can also use `winget install Python.Python.3.12`.)
2. Copy or clone the `AMS-Simulation` folder onto the machine.
3. Double-click **`run.bat`** (or run it in a terminal — note that
   PowerShell requires the path prefix: `.\run.bat`; plain `run.bat` only
   works in `cmd`). The first run creates a virtual environment in `.venv`
   and installs the packages; afterwards the server starts immediately.

Open **http://127.0.0.1:8550** in a browser. Stop with `Ctrl+C`
(or by closing the window).

---

## Using the app with a virtual environment

The app always runs inside a Python **virtual environment** (`.venv`, a
private folder with its own Python and packages) so that nothing is installed
into the system Python. `run.sh` / `run.bat` create and use it automatically —
you normally never have to think about it. For manual control:

**Create the environment and install the dependencies (one-time):**

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

```bat
:: Windows
py -3 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**Run the app from the activated environment:**

```bash
uvicorn server.main:app --host 0.0.0.0 --port 8550
```

Leave the environment with `deactivate`. You can also skip activation and
call the environment's interpreter directly — this is exactly what the start
scripts do:

```bash
./.venv/bin/python -m uvicorn server.main:app --host 0.0.0.0 --port 8550   # macOS / Linux
.venv\Scripts\python -m uvicorn server.main:app --host 0.0.0.0 --port 8550 # Windows
```

Good to know:

- The `.venv` folder is disposable: delete it and the next `run.sh` /
  `run.bat` rebuilds it from `requirements.txt`. This is also the fix of
  choice for a broken environment or after a Python upgrade.
- The environment belongs to the machine it was created on — when copying
  the app to another computer, copy it **without** `.venv` and let the start
  script recreate it there.

---

## Serving the simulator to other computers (LAN)

The start scripts bind to **all interfaces by default**, so the app is
immediately reachable from other computers — e.g. a classroom or exhibition
setup: just open `http://<server-ip>:8550` from any device on the network
(find the server's IP with `ipconfig` on Windows, `ifconfig`/System Settings
on macOS; e.g. `http://192.168.123.144:8550`).

For a private, localhost-only instance instead:

```bash
./run.sh --host 127.0.0.1        # macOS / Linux
run.bat --host 127.0.0.1         # Windows
```

Notes:
- Allow inbound TCP port 8550 in the firewall
  (Windows: Defender Firewall → Inbound Rules; macOS: System Settings →
  Network → Firewall, or it will simply prompt you on first start).
- A different port: append `--port 8080` to the same commands.
- The app is stateless — any number of browsers can watch their own
  independent simulation at the same time (the physics runs client-side).

## Keeping it running unattended

- **macOS:** `nohup ./run.sh > micadas.log 2>&1 &`
  (or create a `launchd` LaunchAgent for start-at-boot).
- **Windows:** use the Task Scheduler as described in the next section.

To stop a background instance on macOS: `pkill -f "uvicorn server.main:app"`.

## Autostart on a Windows server (Task Scheduler)

Goal: the app starts about one minute after every reboot, without anyone
logging on, under a separate low-privilege account, and restarts itself if
it crashes. Only Windows tools are used. The commands below assume the app
lives in `C:\Apps\AMS-Simulation` with its `.venv` already created (run
`run.bat` once as described above). Run all commands in a PowerShell window
opened **as Administrator**.

The task runs plain Python from the virtual environment; the start command
is the one from `run.bat`, with `-u` added so that log lines are written to
the file immediately:

```
.venv\Scripts\python.exe -u -m uvicorn server.main:app --host 0.0.0.0 --port 8550 --log-config server\log_config.json
```

Because Task Scheduler cannot write program output to a file by itself, the
task starts this command through `cmd.exe /c ... >> micadas.log 2>&1`.
That is the only reason `cmd.exe` appears; the program that runs is
`python.exe`.

### 1. Create the task

Create the service account (you are asked for a password; pick a long one and
store it in your password manager, it is needed again only if you re-create
the task):

```
New-LocalUser -Name "svc-micadas" -Description "Runs the MICADAS simulator" -PasswordNeverExpires -UserMayNotChangePassword -Password (Read-Host -AsSecureString "Password for svc-micadas")
Add-LocalGroupMember -Group "Users" -Member "svc-micadas" -ErrorAction SilentlyContinue
```

Give it write access to the app folder (needed for `micadas.log` and
Python's `__pycache__` folders), and check that the account can use the
Python installation: `home` in `pyvenv.cfg` must not point into
`C:\Users\<someone>\...`. If it does, Python was installed for one user
only; reinstall it "for all users", delete `.venv` and run `run.bat` once.

```
icacls C:\Apps\AMS-Simulation /grant "svc-micadas:(OI)(CI)M" /T
Get-Content C:\Apps\AMS-Simulation\.venv\pyvenv.cfg
```

Register the task (asks for the service account's password):

```
$App  = "C:\Apps\AMS-Simulation"
$Task = "MICADAS-Simulation"
$Cred = Get-Credential -UserName "$env:COMPUTERNAME\svc-micadas" -Message "Password of the service account"

$Action = New-ScheduledTaskAction -Execute "$env:SystemRoot\System32\cmd.exe" -WorkingDirectory $App -Argument "/c $App\.venv\Scripts\python.exe -u -m uvicorn server.main:app --host 0.0.0.0 --port 8550 --log-config server\log_config.json >> $App\micadas.log 2>&1"

$Trigger = New-ScheduledTaskTrigger -AtStartup
$Trigger.Delay = "PT1M"

$Settings = New-ScheduledTaskSettingsSet -MultipleInstances IgnoreNew -RestartCount 10 -RestartInterval (New-TimeSpan -Minutes 1) -ExecutionTimeLimit (New-TimeSpan -Seconds 0) -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries

Register-ScheduledTask -TaskName $Task -Description "MICADAS AMS simulator, http://<server>:8550" -Action $Action -Trigger $Trigger -Settings $Settings -User $Cred.UserName -Password $Cred.GetNetworkCredential().Password -RunLevel Limited
```

What the settings mean: `-AtStartup` + `Delay PT1M` = start one minute
after boot; `-WorkingDirectory` = the "Start in" folder; `-User/-Password`
= "Run whether user is logged on or not" as that account;
`-RestartCount 10 -RestartInterval 1 min` = restart after a failure, up to
ten times; `-ExecutionTimeLimit 0` = "Stop the task if it runs longer than"
switched off; `-MultipleInstances IgnoreNew` = never start a second copy
while one is running. If the app is started a second time by other means
(for example `run.bat`), the second copy ends immediately because port 8550
is taken; the log shows "address already in use".

Open **Task Scheduler** once and check the task's properties: on the
*Settings* tab, "Stop the task if it runs longer than" must be unticked.
Older Windows versions interpret a zero time limit differently; if it is
ticked, untick it there and click OK.

### 2. Check that it works

Start the task by hand and look at it:

```
Start-ScheduledTask -TaskName "MICADAS-Simulation"
Start-Sleep 5
Get-ScheduledTask -TaskName "MICADAS-Simulation" | Get-ScheduledTaskInfo
Get-NetTCPConnection -LocalPort 8550 -State Listen
Get-Content C:\Apps\AMS-Simulation\micadas.log -Tail 20
```

Expected: `LastTaskResult` is 267009 (task is running), a line with
`LocalPort 8550` and `State Listen`, and the log ends with the
"MICADAS AMS Simulator" banner and "Uvicorn running on
http://0.0.0.0:8550". Then open <http://localhost:8550> in a browser on the
server.

Test after a real reboot: `Restart-Computer`, wait until the logon screen is
shown plus about two minutes, and **without logging on** open
`http://<server-ip>:8550` from another PC. Then log on and run the commands
above again; `LastRunTime` should be about one minute after the boot time
(`(Get-CimInstance Win32_OperatingSystem).LastBootUpTime`).

### 3. Stop, restart, remove, update

```
Stop-ScheduledTask  -TaskName "MICADAS-Simulation"
Start-ScheduledTask -TaskName "MICADAS-Simulation"
```

Stopping the task ends the `cmd.exe` it started; check that the Python
process is gone too, and end it if it is not:

```
Get-NetTCPConnection -LocalPort 8550 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

Pause the autostart without deleting the task: `Disable-ScheduledTask` /
`Enable-ScheduledTask` with the same `-TaskName`. Remove it for good:

```
Unregister-ScheduledTask -TaskName "MICADAS-Simulation" -Confirm:$false
```

After an update of the app:

```
Stop-ScheduledTask -TaskName "MICADAS-Simulation"
cd C:\Apps\AMS-Simulation
git pull
.venv\Scripts\python.exe -m pip install -r requirements.txt
Start-ScheduledTask -TaskName "MICADAS-Simulation"
```

The `pip install` line is only needed when `requirements.txt` changed, but
it is harmless otherwise. Do not delete `.venv` on the server: the task does
not recreate it (only `run.bat` does).

### 4. Where to find error messages

- `C:\Apps\AMS-Simulation\micadas.log` holds everything the app prints
  (startup banner, requests, Python errors, "address already in use"). It
  only grows; to start fresh, stop the task, delete the file, start the
  task.
- `Get-ScheduledTaskInfo` (see section 2): `LastTaskResult` 0 = the program
  ended normally (so it is not running), 267009 = running, 267011 = has not
  run yet, 1 or another small number = Python ended with an error, see the
  log.
- Event Viewer → Applications and Services Logs → Microsoft → Windows →
  TaskScheduler → Operational shows why the Task Scheduler did or did not
  start the task (wrong password, missing "Log on as a batch job" right,
  restart attempts). If this log is empty, right-click it and choose
  "Enable Log".

### 5. Firewall rule (only if other PCs need to open the app)

```
New-NetFirewallRule -DisplayName "MICADAS-Simulation (TCP 8550)" -Direction Inbound -Protocol TCP -LocalPort 8550 -Action Allow -Profile Domain,Private
```

Remove it again with
`Remove-NetFirewallRule -DisplayName "MICADAS-Simulation (TCP 8550)"`.

## Updating

Replace the folder (or `git pull`) and restart the server. If
`requirements.txt` changed, delete the `.venv` folder once — the next start
recreates it with the new packages.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `python`/`py` not found (Windows) | Reinstall Python with "Add to PATH" ticked, or use the full path to `python.exe`. |
| Port 8550 already in use | Start with `--port 8080` (and open that port instead). |
| Page loads but stays empty | The browser cached an old version — hard-reload (`Ctrl+F5` / `⌘⇧R`). |
| Other computers can't connect | Firewall blocks inbound TCP port 8550, or the server was started with `--host 127.0.0.1`. |
