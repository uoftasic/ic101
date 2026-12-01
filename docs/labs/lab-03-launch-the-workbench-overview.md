# Lab 03: Launch the workbench

You'll clone the team's `workspace` repo, open it in VS Code inside the IIC-OSIC-TOOLS container,
open the container's Linux desktop in a VS Code tab, and run the smoke test. Then you'll close and
rebuild the container to see which of your files survive, and read a file you edited in VS Code
from a terminal on the desktop. When the smoke test prints `=== All checks passed ===` after the
rebuild, your setup is ready for every later course.

Other courses link here for their workbench setup, so if one of them sent you, do this whole lab
and then go back to that course.

## Before you start

- You need git, Docker, and VS Code with its Dev Containers extension on your laptop. In a
  terminal there, run:

  ```bash
  git --version
  docker run --rm hello-world
  ```

  The first should print a version number, and the second a paragraph starting with
  `Hello from Docker!`. If git is missing, do [Lab 01](../labs/lab-01-terminal-and-git-overview.md)
  first. If Docker isn't installed, do [Lab 02](../labs/lab-02-install-docker-overview.md). If it's
  installed but the command fails, Docker may still be starting: wait until Docker Desktop shows
  **Engine running** and try again. If it still fails, or you run Docker Engine on Linux without
  Docker Desktop, see
  [Troubleshooting](../reference/troubleshooting.md#docker-wont-start-or-hello-world-fails).
- In VS Code's Extensions view (**Ctrl+Shift+X**, or **Cmd+Shift+X** on a Mac), **Dev Containers**
  should be listed under **Installed**. If it isn't, do
  [Lab 02, Part 3](../labs/lab-02-install-docker-overview.md#part-3-install-vs-code-and-dev-containers).
- On a Mac, give Docker Desktop at least 4 GB of RAM under **Settings → Resources**
  ([Lab 02](../labs/lab-02-install-docker-overview.md), Part 1).
- Read [The workbench in VS Code](../guide/workbench.md) and
  [What the smoke test checks](../guide/smoke-test.md).
- Have roughly 15 GB of free disk and a stable network connection, because the first time you open
  the workbench, Docker downloads an image of about 4 GB, which takes about 12 GB on disk.

Time: 30 minutes to 1 hour, most of it waiting for the first download.

## Part 1: Clone the workspace

1. Open a terminal on your laptop. On Windows, use Windows Terminal or PowerShell, which start in
   your user folder, `C:\Users\<your name>`; clone there.
2. Run:

   ```bash
   git clone https://github.com/uoftasic/workspace.git
   cd workspace
   ```

   The first command creates a folder named `workspace` inside the folder your terminal is in,
   and puts the team's scripts and configuration in it. The second moves your terminal into
   `workspace`. Remember where `workspace` is (now `pwd` prints its full path), because you'll
   open it in VS Code in Part 2, and in every later course.

You should see git print `Cloning into 'workspace'...` and finish without an error. If you get
`git: command not found`, go back to [Lab 01](../labs/lab-01-terminal-and-git-overview.md). If git
says `fatal: destination path 'workspace' already exists`, you've already cloned it in this folder,
so run `cd workspace` and use that clone.

## Part 2: Open the workspace in its Dev Container

1. Start Docker Desktop, if it isn't running, and wait until it shows **Engine running**.
2. Open VS Code, choose **File → Open Folder...**, and open your `workspace` folder: the folder
   itself, not the one that holds it. If VS Code asks whether you trust the authors of the files in
   this folder, say that you do. It's the team's repo, which you cloned in Part 1.
3. A message in the bottom-right corner says
   `Folder contains a Dev Container configuration file.` Click **Reopen in Container**.

   ![VS Code on the workspace folder, before reopening it in the container](../assets/img/vscode-reopen-in-container.png)
   *The `workspace` folder open in VS Code on the laptop. The Explorer lists its folders, and Dev
   Containers offers to reopen it in a container.*

   If the message has gone, open the Command Palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on a
   Mac), type `Reopen in Container` and choose **Dev Containers: Reopen in Container**.

4. Wait while VS Code sets up the container. The first time, Docker downloads the workbench image,
   about 3.8 GB (3.6 GB on an Apple silicon Mac), which is the long wait in this lab. To watch its
   progress, click **show log** in the message in the bottom-right corner. VS Code then installs
   its extensions in the container, and a terminal panel shows the workspace's start-up script,
   which ends with `Done. Press any key to close the terminal.` Press a key to close it.

You should see the window reopened inside the container. Its bottom-left corner says
**Dev Container: UofT ASIC Workbench**, and the status bar says **ASIC (Container): sky130A**, which
comes from the UofT ASIC Workbench extension that VS Code installed in the container. The
Explorer's heading starts with `designs` instead of `workspace`, because the folder is
`/foss/designs` in the container.

![VS Code running inside the workbench container](../assets/img/vscode-in-container.png)
*The same folder, reopened in the container. The bottom-left corner names the Dev Container.*

If VS Code reports an error that mentions Docker, see
[Reopen in Container fails with a Docker error](../reference/troubleshooting.md#reopen-in-container-fails-with-a-docker-error).

## Part 3: Open the EDA desktop

1. Open the Command Palette, type `EDA Desktop`, and choose **UofT ASIC: Open EDA Desktop**.

You should see a tab named **EDA Desktop** with a Linux desktop in it: the UofT ASIC wallpaper and
a column of icons down the left, including **Terminal**, **XSchem** and **Magic**. The toolbar
above it says **Connected**.

![The EDA Desktop tab in VS Code](../assets/img/vscode-eda-desktop.png)
*The container's Linux desktop in a VS Code tab. XSchem, KLayout, Magic and the other tools with
windows open here, in every later course that uses them.*

## Part 4: Run the smoke test

Every command in this part runs in a VS Code terminal, which is a Linux shell inside the container.
Inside the container, your `workspace` folder is `/foss/designs`.

1. Choose **Terminal → New Terminal**. A terminal opens in a panel at the bottom of the window. To
   paste a command from this page into it, copy the command, click in the terminal, and press
   **Ctrl+Shift+V** (**Cmd+V** on a Mac). You can also type the commands.

   You should see these two lines above the prompt:

   ```text
   ASIC-EDU: PDK=sky130A  PDK_ROOT=/foss/pdks  designs=/foss/designs
             run 'mod' to list course modules, or 'mod <name>' to enter one.
   ```

   They mean the terminal has loaded the workspace environment, `/foss/designs/common/.designinit`,
   which points the tools at the SKY130 PDK and defines the `mod` command you'll use in steps 3
   and 4. Every new terminal loads it by itself.

2. Run the smoke test:

   ```bash
   /foss/designs/scripts/smoke_test.sh
   ```

   You should see the two `ASIC-EDU` lines again, then:

   ```text
   === ASIC-EDU workspace smoke test ===
   OK  ngspice
   OK  xschem
   OK  magic
   OK  netgen
   OK  yosys
   OK  klayout
   OK  PDK sky130A at /foss/pdks/sky130A
       ngspice-47
   --- KLayout ---
   OK  KLayout technology sky130A
   OK  KLayout library sky130_magic (klayout-magic-pcells v0.6.4)
   OK  KLayout Magic menu (8 entries)
   OK  Magic built a sky130_fd_pr__nfet_01v8 for KLayout
   OK  klayout-magic-pcells doctor
   --- module helpers ---
   OK  mod function loaded
   OK  add_module.sh present
   OK  mod lists ic101_setup
   OK  mod ic101_setup
   === All checks passed ===
   ```

   The KLayout checks take several seconds. The indented `ngspice-47` line is the ngspice
   version, and the version of the KLayout plugin in parentheses may be newer than `v0.6.4`.

   If any line says `FAIL` or `WARN`, see
   [Smoke test: tool or helper not found](../reference/troubleshooting.md#smoke-test-tool-or-helper-not-found)
   or [Smoke test: PDK is not sky130A](../reference/troubleshooting.md#smoke-test-pdk-is-not-sky130a).

   ![The smoke test in a VS Code terminal](../assets/img/vscode-smoke-test.png)
   *The smoke test's last lines in a VS Code terminal, with the panel maximized.*

3. List the course modules:

   ```bash
   mod
   ```

   You should see `Available modules:` and, under it, `ic101_setup`.

4. Go to IC101's scratch folder:

   ```bash
   mod ic101_setup
   ```

   You should see `cwd: /foss/designs/modules/ic101_setup`.

If a terminal ever says `bash: mod: command not found`, load the environment by hand with
`. /foss/designs/common/.designinit`. The `.` and the space after it are part of the command.

## Part 5: Close, reopen and rebuild the container

Steps 3 and 4 are how you stop the workbench and start it again in every later session. Step 6 is
how you replace the container with a new one. Before you do either, you'll save two test files and
predict which of them each step keeps.

1. In the VS Code terminal, save one file in your workspace and one in the container's `/tmp`
   folder:

   ```bash
   echo "saved in the workspace" > /foss/designs/modules/ic101_setup/restart-test.txt
   echo "saved in the container" > /tmp/restart-test.txt
   ```

2. Write down which of the two files you expect to find after you close VS Code and open it
   again, and which after you rebuild the container.
3. Close VS Code: **File → Exit**, or **Code → Quit Visual Studio Code** on a Mac. Dev Containers
   stops the container when VS Code closes.
4. Open VS Code again. If it doesn't open the container window by itself, choose
   **File → Open Recent** and pick the entry with `Dev Container` in its name.
5. Open a new terminal (**Terminal → New Terminal**) and look for both files:

   ```bash
   cat /foss/designs/modules/ic101_setup/restart-test.txt /tmp/restart-test.txt
   ```

6. Open the Command Palette and run **Dev Containers: Rebuild Container**. VS Code removes the
   container, creates a new one from the image and reconnects, which takes less than a minute
   because the image is already on your computer.
7. Open a new terminal and run the same `cat` command again.
8. Run the smoke test again:

   ```bash
   /foss/designs/scripts/smoke_test.sh
   ```

In step 5 you should see both files' text:

```text
saved in the workspace
saved in the container
```

In step 7 you should see the workspace file's text, then an error for the `/tmp` file:

```text
saved in the workspace
cat: /tmp/restart-test.txt: No such file or directory
```

In step 8, the smoke test should end with `=== All checks passed ===`, as in Part 4. Compare both
`cat` outputs with what you wrote down in step 2.

<details>
<summary>Answer</summary>

`/foss/designs` is your `workspace` folder on your laptop, mounted into the container, so the
first file is on your own disk and survives both steps. `/tmp` exists only inside the container.
Closing VS Code only stopped the container, and reopening started the same one again, so the
`/tmp` file was still there in step 5. Rebuilding removed that container, with everything in it,
and created a new one.

</details>

Keep your course work under `/foss/designs`: anything you save elsewhere is lost the next time the
container is rebuilt. Leave `restart-test.txt` where it is, since `ic101_setup` is IC101's scratch
folder and you'll edit the file in Part 6.

## Part 6: Edit a file in VS Code and read it on the desktop

Files you edit in VS Code are the same files the tools on the desktop open. In this part you'll
change `restart-test.txt` in VS Code and read it from a terminal on the desktop.

1. In the Explorer on the left, open `modules`, then `ic101_setup`, and click `restart-test.txt`.
   It holds the line you saved in Part 5, `saved in the workspace`.
2. Click on the empty second line, type `edited in VS Code`, and press Enter. VS Code saves the
   file by itself about a second later, because the workspace turns on its Auto Save.
3. From the Command Palette, run **UofT ASIC: Open EDA Desktop** again. The tab opens beside the
   file.
4. On the desktop, double-click **Terminal**.
5. Copy this command, click in the desktop terminal, and press **Ctrl+Shift+V** to paste it
   (Control, not Command, on a Mac). Then press Enter.

   ```bash
   cat /foss/designs/modules/ic101_setup/restart-test.txt
   ```

   Plain Ctrl+V doesn't paste in a terminal.

You should see both lines:

```text
saved in the workspace
edited in VS Code
```

![A file edited in VS Code, read in a terminal on the EDA Desktop](../assets/img/vscode-edit-and-desktop.png)
*The file in VS Code on the left, and the desktop terminal that printed it on the right.*

Copying works the other way too: select text in the desktop terminal and press **Ctrl+Shift+C**,
and the text goes to your laptop's clipboard. The tab then says
`Copied from EDA desktop to laptop clipboard`.

## Finishing

You're done when, after the rebuild in Part 5, the smoke test ends with
`=== All checks passed ===`, and `cat` in the desktop terminal shows the line you added to
`restart-test.txt` in VS Code in Part 6.

### Submit

Nothing to submit. Keep the `workspace` clone, though, because every later course that uses the
tools runs in it.

Next on the Course path: read [Where each tool sits in the tapeout flow](../guide/tapeout-flow.md).
If another course sent you here, go back to the page that sent you. Courses that use the tools
add their own files to your workspace with `mod add <course>`, which
[What the smoke test checks](../guide/smoke-test.md#course-modules-and-mod) describes.
