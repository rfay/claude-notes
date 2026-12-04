# Claude self-hosted runner on Windows

`rfay-lenovo` is a Windows 11 Home laptop that runs `claude self-hosted-runner`
for the `win-claude` self-hosted environment. Its sessions test DDEV on Windows:
the installer, WSL2, and the `ddev-gui` app. Sessions need the user's real
desktop for those tests, so the runner runs in the logged-in `testbot` desktop
session, not as a service.

## Setup used here

* User `testbot`, logged in at the console.
* Claude Code from winget. The runner is
  `...\WinGet\Packages\Anthropic.ClaudeCode_...\claude.exe self-hosted-runner`.
* `C:\Users\testbot\runner-setup\run-runner-loop.ps1` starts a runner with
  `--capacity 1 --base-dir ...\workspace --log-file ...\runner.log --log-file-no-follow`.
  At capacity 1 a runner exits when its session ends, so the script loops. It
  waits 60 s before restarting a runner that died within a minute.
* The scheduled task **Claude self-hosted runner** starts the loop at logon as
  `testbot`, with the Interactive logon type. Don't use "Run whether user is
  logged on or not": that runs it in session 0, where sessions can't see or
  drive the desktop.
* `C:\Users\testbot\runner-setup\CHEAT-SHEET.md` on the machine lists the
  start, stop and health commands.

## The runner's console showed up as a Windows Terminal tab

The task first ran:

```text
powershell.exe -NoProfile -WindowStyle Hidden -ExecutionPolicy Bypass -File C:\Users\testbot\runner-setup\run-runner-loop.ps1
```

A Windows Terminal window still appeared, showing the runner's output: every
session ID it picked up and the account email. The window showed up in
sessions' screenshots of the desktop, and a session could bring it to the front
by mistake.

Why: on Windows 11 the default terminal is "Let Windows decide", which is
Windows Terminal. A console program started from Task Scheduler gets a
`conhost`, and `conhost` hands the console to Windows Terminal (the
`OpenConsole.exe -Embedding` process that starts in the same second).
Windows Terminal ignores `-WindowStyle Hidden`.

Fix: start the loop through `conhost.exe --headless`. That gives PowerShell a
console with no window and nothing to hand to Windows Terminal. In a side by
side test, the `-WindowStyle Hidden` form started a new `OpenConsole.exe` and
the `--headless` form didn't; both ran their command. The runner already writes
everything to `runner.log`, so the console output isn't needed.

Change the task's action from an elevated or `testbot` PowerShell. Claude's
auto mode refused to edit the scheduled task itself:

```powershell
$a = New-ScheduledTaskAction -Execute 'C:\Windows\System32\conhost.exe' -Argument '--headless powershell.exe -NoProfile -ExecutionPolicy Bypass -File "C:\Users\testbot\runner-setup\run-runner-loop.ps1"'
Set-ScheduledTask -TaskName 'Claude self-hosted runner' -Action $a
```

The running loop keeps its old window until the task restarts. Restarting ends
the current runner and its session:

```powershell
Stop-ScheduledTask  'Claude self-hosted runner'
Start-ScheduledTask 'Claude self-hosted runner'
```

Then check that no runner window is open and that `runner.log` shows a new
`Registered: runner_id=...`. Setting the default terminal to Windows Console
Host also stops the handoff, but for every console program on the machine.

Applied on 2026-12-04, and it worked. After the restart, the process tree is
`svchost` → `conhost.exe --headless` → `powershell.exe` (loop) → `claude.exe`,
with no `OpenConsole.exe -Embedding` and no runner tab in Windows Terminal.
`runner.log` shows the new runner registering, and the conversation that was
running went on in a session on the new runner.

## Git and tools

* Git uses Git Credential Manager (`credential.helper manager`). Until someone
  ran `git credential-manager github login` as `testbot`, a session's
  `git push` opened a "Connect to GitHub" window on the desktop and hung. Sign
  in once from the console or a remote desktop session.
* `testbot`'s git config signs commits with 1Password's `op-ssh-sign`, which
  isn't installed here, so `git commit` fails. Sessions commit with
  `-c commit.gpgsign=false`; signing isn't needed on this machine.
* Install `gh` and `jq` with winget (`GitHub.cli`, `jqlang.jq`); sessions
  expect both.
* Git Bash converts arguments that look like paths. Set `MSYS_NO_PATHCONV=1`
  for `reg.exe` and for `wsl.exe` commands with Linux paths.

## Driving the desktop

Sessions take screenshots with `System.Drawing` and click with
`SetCursorPos` and `mouse_event` from PowerShell. Windows' foreground lock often
blocks `SetForegroundWindow` and `AppActivate` from a background process, so
keystrokes can land in the wrong window. Click the target's taskbar button or
window first, and check `GetForegroundWindow` before sending keys. Don't set
`ForegroundLockTimeout` to 0 to get around this: it hides focus bugs that the
tests are meant to catch.
