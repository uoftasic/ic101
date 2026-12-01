---
aliases:
  - ../guide/launch-novnc.html
---

# The workbench in a browser (noVNC)

The labs open the workbench in VS Code
([Lab 03](../labs/lab-03-launch-the-workbench-overview.md)). This page is for working without VS
Code: a script in your `workspace` starts the same IIC-OSIC-TOOLS container, and **noVNC** shows
the container's Linux desktop in your browser. You get the same tools, the same PDK and your
`workspace` folder at `/foss/designs`, but no VS Code inside the container: you work in the
desktop's terminal, its text editor and its tools, and in any editor on your laptop.

## What `start_vnc` does

`scripts/start_vnc.sh` (macOS and Linux) and `scripts/start_vnc.bat` (Windows) in your `workspace`
do the same three things:

1. Pull the image `hpretl/iic-osic-tools:2026.08`. The first run downloads several GB, which can
   take several minutes, and later runs reuse the copy already on your computer. If you've opened
   the workspace in VS Code before, Docker already has almost all of it, because the Dev
   Container's image is this one with one small layer added.
2. Run the container, named `asic-edu-osic`, with your `workspace` folder mounted at
   `/foss/designs`. Anything you save under `/foss/designs` is a file in your `workspace` folder
   on your laptop, so it survives when the container is stopped or removed. Each run first
   removes any `asic-edu-osic` container that's already there, so every launch gives you a fresh
   container.
3. Expose the desktop at <http://localhost/>, on port 80 by default.

## Start the desktop

You need Docker running and a clone of the `workspace` repo
([Lab 03, Part 1](../labs/lab-03-launch-the-workbench-overview.md#part-1-clone-the-workspace)).

1. From inside your `workspace` folder, start the container. On macOS or Linux:

   ```bash
   ./scripts/start_vnc.sh
   ```

   On Windows, run it from Windows Terminal or PowerShell:

   ```bat
   scripts\start_vnc.bat
   ```

   You can also double-click `scripts/start_vnc.bat` in File Explorer, but the window may close
   when the script ends, before you can read what it printed. The script ends with a block that
   starts `=== Open in your browser ===`, followed by the desktop's address and password.

2. In Chrome, Firefox or Edge, go to <http://localhost/>, or `http://localhost:<HOST_PORT>/` if
   you set a port (see [Settings you can change](#settings-you-can-change)).

   ![The noVNC password prompt](../assets/img/novnc-password-prompt.png)
   *The address bar shows plain `localhost`, which means the default port, 80. With
   `HOST_PORT=8080` it would show `localhost:8080`.*

3. Enter the password the script printed: `abc123`, unless you changed it with `VNC_PW`.

You should see a Linux desktop with a column of icons down the left, including **Terminal**,
**XSchem** and **Magic**.

![The workbench desktop, loaded](../assets/img/novnc-desktop.png)
*The desktop, running inside the browser tab. `Connected to ...` in the top bar means the VNC
session is live.*

To check the tools, open **Terminal** from the icons and run
`/foss/designs/scripts/smoke_test.sh`. A new terminal on the desktop loads
`/foss/designs/common/.designinit` by itself, and the smoke test ends with
`=== All checks passed ===` when everything works.

## Stopping and starting again

Running `docker rm -f asic-edu-osic` in a terminal on your laptop stops and removes the container,
and it prints the name when the container is gone. Running `start_vnc` again brings up a new one.
Because every launch starts from a fresh container, anything you saved outside `/foss/designs` is
lost, so keep your course work there.

## Your files

The mount works as it does in VS Code:
[Your files on your laptop and in the container](../guide/workbench.md#your-files-on-your-laptop-and-in-the-container)
has the table of paths on each side. You can edit course files in an editor on your laptop and use
the desktop for its terminal and the GUI tools.

On Windows, an editor on your laptop may save new files with Windows line endings (CRLF). Python
files run either way, but a shell script saved like that fails in the desktop with
`/usr/bin/env: ‘bash\r’: No such file or directory`. To fix it, run
`/foss/designs/scripts/fix_line_endings.sh` in a desktop terminal, which converts every `.sh`,
`.designinit`, `.magicrc` and `xschemrc` file under `/foss/designs` to Linux line endings (LF).

## Settings you can change

The script reads the environment variables below. You won't need any of them unless something else
on your laptop is already using port 80.

| Variable | Default | What it changes |
|----------|---------|-----------------|
| `HOST_PORT` | `80` | The port on your laptop. With `HOST_PORT=8080` the desktop is at `http://localhost:8080/`. Use it when something else is already using port 80. |
| `VNC_PW` | `abc123` | The desktop password |
| `VNC_RESOLUTION` | `1280x800` | The desktop size, for example `1920x1080` |
| `DOCKER_TAG` | `2026.08` | Which image tag to pull |

On macOS and Linux you set them by putting them in front of the command, for example
`VNC_PW='your-password' HOST_PORT=8080 ./scripts/start_vnc.sh`.

## Copy and paste

The desktop has its own clipboard, and noVNC can't read your laptop's, so a paste key pressed in
the desktop doesn't paste what you copied on your laptop. You hand text to the desktop through the
clipboard panel in the noVNC sidebar instead:

1. Copy the text on your laptop.
2. Click the small tab with an arrow, halfway down the left edge of the noVNC page, to open the
   sidebar, and click the clipboard icon. The panel stays open when you click back in the
   desktop. Click in the box that opens, press Ctrl+A to select any text already in it, then
   press Ctrl+V to paste your text over it (Cmd+A and Cmd+V on a Mac). The desktop gets
   everything in the box, so old text left in it would be pasted too.
3. Click back in the desktop, which sends the text to the desktop's clipboard. Then press
   **Ctrl+Shift+V** to paste it in a terminal, or **Ctrl+V** to paste it in gedit. Plain Ctrl+V
   doesn't paste in a terminal, and Ctrl+Shift+V doesn't paste in gedit. On a Mac, use the
   Control key for these. Cmd+V doesn't paste in the desktop.

Text you copy in the desktop appears in the panel's box, and you can copy it from there on your
laptop. Selecting text in the desktop, with the mouse or the keyboard, also puts it on the
desktop's clipboard and in the box in place of what was there. Once you've clicked back in the
desktop in step 3, paste before you select anything there.

If your desktop is in the TigerVNC viewer instead of a browser tab, as with
[Apple's container](apple-container.md), you don't need the panel: copy the text on your laptop,
click in a desktop terminal, and press **Ctrl+Shift+V** (Control, not Command, on a Mac).
[Copy and paste](apple-container.md#copy-and-paste) on that page has the key that pastes in gedit
and what selecting text does.

## X11 instead of noVNC

On Linux, or on macOS with XQuartz, `./scripts/start_x.sh` shows the tools in windows on your own
desktop over X11, which can be faster than streaming a whole desktop to the browser.

## Common problems

### Port 80 already in use

`start_vnc` fails, or the browser won't load `http://localhost/`, because another program on your
computer, often a web server, is already listening on port 80. Only one program can listen on a
port at a time. Start the workbench on a different port instead:

```bash
HOST_PORT=8080 ./scripts/start_vnc.sh
```

Then open `http://localhost:8080/`.

### The browser page is blank

`start_vnc` finishes without errors, but `http://localhost/` shows a blank page or won't connect.
The script exits before the desktop inside the container has finished starting, so for a short
while there's nothing for the browser to show.

- Wait about 30–60 s after the first pull or start for the services to come up, then reload the
  page.
- Run `docker ps` and check that it lists a container named `asic-edu-osic`.
- Read that container's logs with `docker logs asic-edu-osic`.
- Check that the address uses the port you actually set: `80` by default, or your `HOST_PORT` if
  you set one.

### Text copied on the laptop doesn't paste

A paste key pressed in the desktop pastes whatever was last copied or selected there, because
noVNC passes your laptop's text to the desktop only through its clipboard panel. Follow the steps
under [Copy and paste](#copy-and-paste).

For anything else, such as the smoke test or the `mod` command, the
[Troubleshooting](troubleshooting.md) page applies as it is.
