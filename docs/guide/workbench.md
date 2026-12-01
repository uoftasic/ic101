# The workbench in VS Code

> You open the workbench in [Lab 03](../labs/lab-03-launch-the-workbench-overview.md), Parts 2
> and 3. This page explains what those steps do. If a step fails, see
> [Troubleshooting](../reference/troubleshooting.md).

The workbench is a container started from
[IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS), a toolchain image that IIC-JKU
maintains. You don't start it yourself: VS Code's Dev Containers extension starts it and then runs
VS Code inside it. The VS Code window stays on your laptop, but it works through a part of VS Code
installed in the container, the VS Code server, so VS Code's terminals, Python and Jupyter all run
in the container, next to the EDA tools. The container also runs a Linux desktop, where tools with
windows of their own, such as XSchem, KLayout and Magic, open. The UofT ASIC Workbench extension
shows that desktop in a VS Code tab, the **EDA Desktop**.

## The workspace repo

You clone the `workspace` repo once, into a folder named `workspace`, and keep that clone for
every later course. These are the parts IC101 uses:

| Path in `workspace` | Purpose |
|---------------------|---------|
| `.devcontainer/devcontainer.json` | Tells VS Code how to start the container: the image, where your folder goes inside it, and which VS Code extensions and settings to use there |
| `scripts/smoke_test.sh` | Checks that the tools inside the container work |
| `common/.designinit` | Sets up the environment and SKY130 in each terminal |
| `modules/ic101_setup/` | Scratch space for this course |
| `pdk/` | `volare.lock`, which records the PDK version the team uses. The PDK itself ships inside the image, at `/foss/pdks/sky130A`. |

Later courses add their own folders under `modules/` with `mod add <course>`, a command described in
[What the smoke test checks](../guide/smoke-test.md#course-modules-and-mod).

## What Reopen in Container does

When you open your `workspace` folder in VS Code, Dev Containers finds
`.devcontainer/devcontainer.json` and offers to reopen the folder in a container. When you click
**Reopen in Container**, it:

1. Pulls the image, `hpretl/iic-osic-tools-devcontainer:2026.08`, if it isn't on your computer
   yet. The download is about 3.8 GB (3.6 GB on an Apple silicon Mac), and the image takes about
   12 GB on disk.
2. Creates the container, with your `workspace` folder mounted at `/foss/designs`, and starts the
   Linux desktop in it.
3. Installs the VS Code server in the container, with the extensions that `devcontainer.json`
   lists: Python, Jupyter and the UofT ASIC Workbench. It then reconnects the window to the
   container.
4. Runs the workspace's start-up script, `scripts/devcontainer/post_start.sh`, in a terminal
   panel. It puts the tool icons and the UofT ASIC wallpaper on the desktop, and it runs every
   time the container starts.

From then on the window works inside the container. Its bottom-left corner says
**Dev Container: UofT ASIC Workbench**, the Explorer shows the files under `/foss/designs`, and a
terminal you open in VS Code is a Linux shell in the container that has loaded `.designinit`.

## Closing, reopening and rebuilding

- When you close VS Code, Dev Containers stops the container. When you open the folder again, VS
  Code starts the same container and reconnects to it, so everything in it is as you left it.
- **Dev Containers: Rebuild Container**, from the Command Palette, removes the container and
  creates a new one from the image. Only your files under `/foss/designs` carry over, because they
  live in your `workspace` folder on your laptop, not in the container.

Lab 03, Part 5 has you try both.

## Your files on your laptop and in the container

Mounting the folder means the container uses your `workspace` folder where it is, on your
laptop's disk, and doesn't copy it. Each file exists once: a file you save in VS Code is in your
`workspace` folder on your laptop, and the tools on the desktop see it at the same path under
`/foss/designs`. The table shows the same two folders from each side:

| | Your `workspace` folder | AD101's Lab 01 folder, once you've added AD101 |
|---|---|---|
| On your laptop | Inside the folder where you ran `git clone` in Lab 03, Part 1 | `workspace/modules/ad101/labs/lab-01-signal-explorer` |
| In the container: VS Code's Explorer and terminals, and the EDA Desktop | `/foss/designs` | `/foss/designs/modules/ad101/labs/lab-01-signal-explorer` |

Each course you add with `mod add <course>` gets its own folder, `modules/<course>`, inside
`workspace`, as AD101's does in the table.

The workspace turns on VS Code's **Auto Save** in the container: VS Code saves a file you've changed
about a second after you stop typing, so the tools on the desktop, the terminals and the course
checkers read your changes without you pressing Ctrl+S.

Windows and Linux end lines of text differently, Windows with CRLF and Linux with LF, and a Linux
shell script with Windows line endings fails. The workspace takes care of this, even on Windows: it
tells git to check its files out with LF, VS Code in the container saves new files with LF, and
each time the container starts, the start-up script converts the workspace's shell scripts and
tool configuration files to LF if an editor on your laptop has saved them with CRLF.

On Windows, Docker Desktop runs containers in WSL2, a Linux system inside Windows, and it can
mount a folder from your Windows drive. The labs have you clone `workspace` into your Windows user
folder, which is all IC101 needs. VS Code's documentation adds that a project kept in WSL2's own
file system runs faster in a container than one on the Windows drive; keeping it there needs a
Linux distribution installed in WSL2 and VS Code's WSL extension.

## The EDA Desktop

**UofT ASIC: Open EDA Desktop**, from the Command Palette, opens the container's Linux desktop in a
VS Code tab. It has the UofT ASIC wallpaper and a column of icons, including **Terminal**,
**XSchem**, **KLayout** and **Magic**. The tools run in the container, and the tab shows their
windows. You can drag the tab next to an editor, as you would any other VS Code tab.

The desktop's **Terminal** and a VS Code terminal are two ways into the same container: both are
Linux shells that see your files at `/foss/designs` and have loaded `.designinit`. Later courses
say which one a step uses.

## Copy and paste

The EDA Desktop tab passes text between your laptop's clipboard and the desktop's:

- To paste into a terminal on the desktop, copy the text on your laptop as usual, click in the
  terminal, and press **Ctrl+Shift+V**, with the Control key on a Mac too. Plain Ctrl+V doesn't
  paste in a terminal.
- Text you copy in the desktop, for example with **Ctrl+Shift+C** in a desktop terminal, goes to
  your laptop's clipboard, and the tab shows `Copied from EDA desktop to laptop clipboard`.
  Selecting text on the desktop without copying it leaves your laptop's clipboard as it was.

Both work while the tab's toolbar button reads **Clipboard: Auto**, as it does when the tab opens.

In VS Code's editor, copy and paste work as in any other app. To paste into a VS Code terminal,
press **Ctrl+Shift+V** (**Cmd+V** on a Mac).

## Without VS Code

`scripts/start_vnc.sh` in the workspace starts the same tools and desktop without VS Code, and you
use the desktop in a browser tab. [The workbench in a browser](../reference/browser-desktop.md)
describes it. The labs don't use it.

Next: [What the smoke test checks](../guide/smoke-test.md).
