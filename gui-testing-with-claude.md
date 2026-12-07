# GUI testing with Claude

Claude Code can't see a screen. It runs commands and reads files, and image
files count. So a GUI test comes down to three questions:

1. Is there a display for the app to draw on?
2. Can a command capture that display to an image file?
3. Can a command send clicks and keystrokes, if the test needs them?

Where Claude runs doesn't change the answers. Claude on your own computer
working over ssh reads a screenshot after an `scp`; Claude on the test machine
reads it in place. The deciding factor is the test machine's platform.

## A plan that works for most GUI tests

1. **Check what you can without the screen first.** This is more reliable than
   a picture:
   * the app's full command line, `pgrep -fa <name>`
   * its logs and exit status
   * files it writes, such as saved connections or settings
   * the other end of the connection, for example
     `ddev mysql -e 'SHOW PROCESSLIST'` to see whether a database client
     connected
2. **Use screenshots to confirm,** for example that a window opened or an error
   dialog appeared. Shrink them first (`convert shot.png -resize 50% small.png`)
   so they're quick to read.
3. **Script interaction only when you need it.** Prefer keyboard shortcuts to
   clicking at coordinates, and wait for a window by its title instead of
   sleeping. Coordinates break as soon as the layout changes.
4. **Hand the hard parts to a person.** Claude prepares the state and a short
   checklist, you click through over remote desktop, and Claude checks the
   results afterwards.
5. **Test browser UIs in a browser.** Playwright headless with screenshots runs
   on any platform, and Claude in Chrome can drive a real browser on your own
   computer.

## By platform

| Platform | Display | Screenshot | Clicks and keys | Main obstacle |
| --- | --- | --- | --- | --- |
| Linux | Xvfb, or the real desktop | `import -window root`, `xwd` | `xdotool` | None; works over plain ssh |
| macOS | A logged-in desktop session | `screencapture` | `osascript` (System Events), `cliclick` | Screen Recording and Accessibility permissions, granted once in the GUI |
| Windows | The logged-in user's desktop | PowerShell screen capture | AutoHotkey, UI Automation | Programs started over ssh run in a session with no desktop |
| WSL2 | WSLg for Linux apps, or Xvfb | `import` on Xvfb | `xdotool` on Xvfb | Windows `.exe` files started from WSL appear on the Windows desktop |

### Linux

The easy case. Xvfb gives a virtual display that needs no login and survives
the ssh session if it runs as a transient systemd unit:

```bash
sudo systemd-run --uid=$USER --unit=xvfb99 /usr/bin/Xvfb :99 -screen 0 1920x1080x24 -nolisten tcp
export DISPLAY=:99
ddev dbeaver
import -window root ~/tmp/screen.png
pgrep -fa dbeaver
sudo systemctl stop xvfb99
```

`xdotool search --sync --name '<title>'` waits for a window, and
`xdotool key ctrl+s` or `xdotool type` drive it. For a person to watch or
click, install a desktop and xrdp and connect over Tailscale.

### macOS

There's no virtual display, so the test needs a real logged-in session. A
machine with automatic login, like a CI runner, works. Over ssh, `open -a` and
`screencapture` reach that session, but only after two permissions are
granted once in System Settings → Privacy & Security, to whatever runs the
commands (sshd, or a terminal app):

* **Screen Recording**, or `screencapture` silently captures only the desktop
  background
* **Accessibility**, for `osascript -e 'tell application "System Events" ...'`
  keystrokes and clicks, or for `cliclick`

Granting them needs the GUI, so plan one remote-desktop visit per machine.

### Windows

A program started over ssh runs in a non-interactive session. Its windows
exist, but no desktop shows them and a screenshot sees nothing. Start it in the
logged-in user's session instead:

* a scheduled task set to "Run only when user is logged on", started with
  `schtasks /run`
* `psexec -i 1 <program>`

Screenshots and input have to run in that session as well: a PowerShell
`System.Drawing` capture, AutoHotkey, or UI Automation, each started the same
way. This is the most setup of the four; a small helper that runs any command
in the user's session pays off quickly.

### WSL2

Linux GUI apps work as on Linux. Use Xvfb rather than WSLg when Claude needs
screenshots, since `import` can capture Xvfb's display reliably. A Windows
program started from WSL, such as a `.exe` database client, opens on the
Windows desktop, so checking it needs the Windows tools above.

## Example: a DDEV PR that finds database clients

[ddev/ddev#9222](https://github.com/ddev/ddev/pull/9222) changed how DDEV finds
GUI database clients. Claude tested it on an Ubuntu EC2 instance over ssh, with
Xvfb, comparing the released DDEV against the PR build for each way of
installing DBeaver: `.deb`, snap, system and user Flatpak, and a tarball
linked from `/usr/local/bin`.

* The proof for each case was DBeaver's full command line, which showed the
  `-con` connection argument DDEV passed. The screenshots only confirmed that
  a window opened.
* A screenshot did find a bug the command line missed: HeidiSQL started with
  the right arguments, then showed an error dialog with no text. Running it by
  hand with and without two empty arguments, and comparing screenshots, found
  the cause, [ddev/ddev#9305](https://github.com/ddev/ddev/issues/9305).
* The comparison against the release mattered. The HeidiSQL failure happened
  in both versions, so it wasn't the PR's fault.

## Things that went wrong

**`pkill -f` killed its own shell.** Over ssh, the whole remote command line is
one shell process. `pkill -f /usr/bin/heidisql` matched that shell because the
pattern was in it, and the session died. Put the test steps in a script file,
use `pkill -x <name>`, or write the pattern so it can't match itself, such as
`[/]usr/bin/heidisql`.

**Process names change.** `pgrep -x tmux` missed a running tmux server, because
the server renames itself `tmux: server`. Check a pattern against `pgrep -l`
output before relying on it.

**`scp` dropped the execute bit** when it overwrote a script copied earlier.
Run scripts as `bash script.sh`, or `chmod +x` after each copy.

**First-run dialogs** appear in the first screenshot of almost any app. They
show the app started, but they hide its main window. Close them once by hand,
or check the command line instead.

**Kill both the launcher and the app.** Killing only DBeaver's Java process left
its launcher showing a "JVM terminated" dialog, which then appeared in every
later screenshot. Stop everything the app started between test cases, or
restart Xvfb.
