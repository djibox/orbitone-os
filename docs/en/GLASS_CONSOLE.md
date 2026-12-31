> [Manuals](_index.md) · Use · **Development preview** · [Français](../GLASS_CONSOLE.md)

# Console, local apps and battery

**Preview as of December 31, 2026.** These features are in development. The December 28 public alpha images do not include this revision. Check the [release notes](RELEASE_NOTES.md) before following these steps.

## Try the console without running a command

Press **F1**, then **F4** to maximize the window. Type `nginx st`. Three choices appear. `status` checks the server, `start` starts it and `stop` stops it. Use the arrow keys to choose `status` and press **Enter**. Review the line before running it.

| Task | Action |
| --- | --- |
| List all 60 Glass commands | **Ctrl+Space** on an empty line |
| Filter commands and correct a typo | Type `ng`, then continue to `nginxx` |
| Browse choices | **↑**, **↓**, **Shift+Tab** or the scroll wheel |
| Insert a suggestion | **Tab** or click a row |
| Close the list and keep your text | **Esc** while the list is visible |
| Complete a path | **Ctrl+Space** or **Tab** after `cat /etc/` |
| Accept the dimmed text | **→** at the end of the line |
| Recall a command | **Ctrl+R**, type a word, then **Enter** to restore the line |
| Clear the display and keep history | **Ctrl+L** |

**Enter** inserts the choice after you open the list explicitly or navigate through it. Press it again to run the command. If the list appeared as you typed and you did not select a row, **Enter** runs your text. Completion works offline for commands, arguments and paths. It does not analyze Python source.

## Install and verify the apps

Sign in as administrator, press **F7**, type `app` and confirm. In App Center, select **Install** and then **Launch**. Both apps ship in the image. To install them from the keyboard and verify the files, run each line separately in **F1**.

```text
app install nginx
app status nginx
app install python
app status python
```

If the VFS manifest cannot be written, record the full message and check free space with `df`. Check that the application volume is writable. Retry installation of the affected app and check its status. Persistence across restarts depends on the Data volume. Back up edited files before leaving a live USB session.

## Test a local site with Nginx

```text
nginx -t
nginx start
nginx get /
nginx status
```

Expect **HTTP 200**. In Oweb, open `about:nginx` to view the last home page retrieved. To edit the site, open `/var/www/html/index.html` in Files with **F3** and save with **Ctrl+S**. Run `nginx get /` again.

- `nginx config` displays the configuration. Save a copy before editing `/etc/nginx/nginx.conf`. Run `nginx -t` before `nginx reload`. Use `nginx stop` to stop the server.
- Keep `listen 127.0.0.1:8080`, `root /var/www/html` and `index index.html`. The configuration limit is 8 KiB and each web file can hold up to 48 KiB.

## Check Nginx over TCP in R7

Run these commands in an administrator session after starting Nginx.

```text
nginx check
nginx network
```

The first command should show `TCP 127.0.0.1:8080 · HTTP/1.1 200 OK`. This works offline. The second lists listeners. The initial configuration uses loopback. Saved settings may expose a listener after a restart. Test virtual hosts, HTTPS and reverse proxy features only in an isolated lab. Use `nginx listen off` and `nginx https off` to close external listeners. Use `nginx disable` to cancel automatic startup and `nginx stop` to stop the running service.

## Run a script with MicroPython

```text
python --version
python -c "print(6*7)"
python /opt/apps/python/hello.py
python default
```

The calculation prints **42**. To set the script used by **Launch**, run `python default /opt/apps/python/hello.py` or specify the absolute path to your own file. Running `python` without arguments launches the selected script. Use the editor for multiline scripts.

This MicroPython 1.25.0 port accepts UTF-8 scripts up to 32 KiB. It does not support pip, CPython extensions, external imports or floating point.

## Read battery and power status

Click the battery or press **F8** then **E**. Compare the panel with `power status`. Wait ten seconds after plugging or unplugging the charger before checking again.

| Display | Meaning |
| --- | --- |
| Green bolt and percentage | Actively charging |
| On battery | Running without external power. Orange at 20% and red at 10% |
| Plugged in | External power without active charging, including a full battery |
| UEFI or At startup | Initial reading only. Glass hides the percentage if no reliable level is available |

## Isolate a hardware issue

In **F1**, run `hardware l14` and then `hardware touchpad`. Compare the counters before and after using only the touchpad for five seconds. Repeat with the TrackPoint alone. Record whether the pointer follows your finger. An increase in `ps2_motion` alone cannot confirm touchpad input.

For radio issues, record `wifi status`, `wifi probe --json` and `bluetooth status --json`. A detected adapter can lack an active driver. A boot-time network list does not establish a connection. On the tested L14, the TrackPoint worked while the touchpad, Wi-Fi and Bluetooth remained unavailable. Test your system from USB before installing. Reinstalling the same image will not add a driver.

**R7 on a live USB drive.** Boot the ISO in UEFI mode. Run `hardware l14 test` as administrator. Move one finger on the touchpad and run `hardware touchpad`. Check that the cursor follows the finger and that `i2c_motion` increases. If a Bluetooth adapter appears, run `bluetooth on` and then `bluetooth status`. An Intel controller requesting SFI firmware cannot start with this build. The optional `wifi clock` command briefly requests the AX211 MAC clock. The Wi-Fi firmware is external. Native association remains unavailable.

[Return to the Glass desktop](ORBIT_WORKSPACE.md) · [Compare test results](QUALIFICATION_ORBITONE.md) · [Troubleshooting](FIELD_GUIDE.md)
