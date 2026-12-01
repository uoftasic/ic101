# Troubleshooting

This page collects common setup problems in IC101 and the shared workspace, including the ones
that come up when you load a later course with the workspace's `mod` command. Each entry gives the symptom you'll see, what causes it, and how to fix it.

## I don't know how to open a terminal

**Symptom:** A page says "run this command" and you're not sure where to type it.

**Cause:** Every lab assumes you already have a terminal window open to type commands into.

**Fix:** [Lab 01, Part 1](../labs/lab-01-terminal-and-git-overview.md#part-1-open-a-terminal) walks
you through opening one, with steps for each OS.

## git: command not found

**Symptom:** Running `git clone ...` prints `git: command not found` (on Windows,
`'git' is not recognized...`) instead of downloading anything.

**Cause:** git isn't installed yet, or, on Windows, the terminal was already open when you
installed it.

**Fix:** Follow [Lab 01, Part 2](../labs/lab-01-terminal-and-git-overview.md#part-2-install-git), then
open a new terminal window and try again. On Windows you need the new window, because a terminal
that was already open won't pick up a program you installed after it started.

## Docker won't start or hello-world fails

**Symptom:** Docker Desktop never shows **Engine running**, or `docker run --rm hello-world`
prints an error instead of `Hello from Docker!`.

**Cause:** Docker hasn't finished starting, or a one-time OS setting hasn't been applied: WSL2 on
Windows, or `docker` group membership on Linux.

**Fix:**

- Wait until Docker Desktop shows **Engine running** before you run any `docker` command. It can
  take a minute to get there after you open it.
- On Windows, make sure WSL2 is installed and selected as Docker's backend. See
  [What Docker and VS Code need](../guide/install-docker.md#windows-wsl2-and-virtualization).
- On Linux, check that your user is in the `docker` group: run `groups` and look for `docker` in
  the output. If you've only just added yourself to the group, log out and back in so that it
  takes effect.
- Free up disk space. When the disk is full, large image pulls fail without a clear error, so a
  full disk is easy to miss.

## permission denied on a docker command (Linux)

**Symptom:** A `docker` command fails with a message containing `permission denied`.

**Cause:** Your Linux user isn't in the `docker` group yet, so it can't talk to Docker without
`sudo`.

**Fix:**

```bash
sudo usermod -aG docker $USER
```

Then log out and log back in (group changes don't apply to a terminal that's already open), and
run the command again.

## VS Code doesn't offer Reopen in Container

**Symptom:** You opened your `workspace` folder in VS Code, but no message offers
**Reopen in Container**.

**Cause:** The message appears when VS Code opens a folder that has
`.devcontainer/devcontainer.json` at its top, and only if the Dev Containers extension is
installed. Either the message was closed or hidden, Dev Containers isn't installed, or VS Code
opened a different folder, such as the one that holds `workspace`. After a click on
**Don't Show Again...**, the message stays hidden, but the Command Palette still works.

**Fix:**

- Open the Command Palette (Ctrl+Shift+P, or Cmd+Shift+P on a Mac), type `Reopen in Container`
  and choose **Dev Containers: Reopen in Container**.
- If the Command Palette doesn't offer it, check that the Explorer on the left lists
  `.devcontainer`, `common`, `modules` and `scripts` at its top level. If it doesn't, choose
  **File → Open Folder...** and open the `workspace` folder itself.
- If it still isn't offered, install Dev Containers, as in
  [Lab 02, Part 3](../labs/lab-02-install-docker-overview.md#part-3-install-vs-code-and-dev-containers).

## Reopen in Container fails with a Docker error

**Symptom:** After you click **Reopen in Container**, VS Code shows an error that mentions Docker,
such as `Docker returned an error. Make sure the Docker daemon is running.`, with **Show Log** and
**Cancel** buttons.

**Cause:** VS Code can't reach Docker, usually because Docker Desktop isn't running yet.

**Fix:** Click **Cancel**. Start Docker Desktop and wait until it shows **Engine running**, then
check Docker on its own with `docker run --rm hello-world` in a terminal on your laptop. If that
fails, see [Docker won't start or hello-world fails](#docker-wont-start-or-hello-world-fails).
When it works, run **Dev Containers: Reopen in Container** from VS Code's Command Palette.

## .designinit: No such file or directory

**Symptom:** Loading the environment with `. /foss/designs/common/.designinit` prints
`bash: /foss/designs/common/.designinit: No such file or directory`.

**Cause:** The terminal isn't in the workbench container with your `workspace` mounted at
`/foss/designs`. A terminal you opened in VS Code before you reopened the folder in its container
runs on your laptop, where there's no `/foss/designs`.

**Fix:**

1. Look at the bottom-left corner of the VS Code window. In the workbench it says
   **Dev Container: UofT ASIC Workbench**. If it doesn't, reopen the folder in its container as in
   [Lab 03, Part 2](../labs/lab-03-launch-the-workbench-overview.md#part-2-open-the-workspace-in-its-dev-container),
   then open a new terminal with **Terminal → New Terminal**.
2. In that terminal, run `ls /foss/designs/`. The list includes `common`, `modules` and `scripts`,
   among others.

## mod: command not found

**Symptom:** A `mod` command prints `bash: mod: command not found`.

**Cause:** `mod` is defined in `/foss/designs/common/.designinit`, and this terminal hasn't loaded
that file yet.

**Fix:** Load it, then run your `mod` command again:

```bash
. /foss/designs/common/.designinit
```

If that prints `No such file or directory`, see
[.designinit: No such file or directory](../reference/troubleshooting.md#designinit-no-such-file-or-directory).

## Smoke test: tool or helper not found

**Symptom:** `smoke_test.sh` prints `FAIL` for a command (for example `ngspice` or `magic`) or for
one of the module helper lines (`mod`, `add_module.sh`, `ic101_setup`) instead of `OK`.

**Cause:** The smoke test loads `common/.designinit` itself before it checks anything, so a
terminal that hasn't loaded the file can't make a check fail. The most it can cause is the
`WARN  your shell started on PDK ...` line described in
[Smoke test: PDK is not sky130A](../reference/troubleshooting.md#smoke-test-pdk-is-not-sky130a).
A `FAIL` on a module helper line means the script couldn't find your workspace at
`/foss/designs`, where those checks look for `scripts/add_module.sh` and `modules/ic101_setup`.
A `FAIL` on a tool means the tool isn't on the `PATH`, which the image sets up in every
terminal, so the container is probably not running the image the scripts expect.

**Fix:** Loading the environment by hand is still a quick first check, because it fails with
`No such file or directory` when the workspace isn't mounted:

```bash
. /foss/designs/common/.designinit
```

Then check that the workspace is mounted (`ls /foss/designs/scripts` should list files) and run
`/foss/designs/scripts/smoke_test.sh` again. If that folder is empty or missing, see
[.designinit: No such file or directory](../reference/troubleshooting.md#designinit-no-such-file-or-directory).
If tools are still missing after that, the container may not be running the image the workspace
expects. Run **Dev Containers: Rebuild Container** from the Command Palette, which starts a new
container from the image named in `.devcontainer/devcontainer.json`, and run the smoke test again.

## Smoke test: PDK is not sky130A

**Symptom:** The smoke test's PDK line starts with `FAIL  PDK is` or `FAIL  PDKPATH is`, or else
the checks pass but one line reads `WARN  your shell started on PDK ...`.

**Cause:** The PDK is there, since SKY130 ships inside the image at `/foss/pdks/sky130A`, but the
image starts on a different PDK, `ihp-sg13g2`, so `PDKPATH` and the ngspice and KLayout search
paths all point at that one instead. The `WARN` means the smoke test corrected the environment for
its own run, but any tools you start from that terminal will still use the wrong PDK.

**Fix:** Load the workspace environment, which switches all of those variables over to SKY130,
and then run the smoke test again:

```bash
. /foss/designs/.designinit
/foss/designs/scripts/smoke_test.sh
```

All `/foss/designs/.designinit` does is load `/foss/designs/common/.designinit`, so you can use
either path.

If you want to switch PDK by hand, the image has its own switcher, `sak-pdk-script.sh`, and you
must **source** it, with a leading `.`:

```bash
. sak-pdk-script.sh sky130A
```

If you run it as a plain command instead, it prints the settings but changes nothing in your
shell, which looks a lot like it worked. Its usage message calls it `sak-pdk`, but there's no
command by that name on the `PATH`, so type the full `sak-pdk-script.sh`.

## mod: no such module

**Symptom:** `mod <course>` prints `mod: no such module: <course>`, followed by
`Available modules:` and a list of the modules you do have.

**Cause:** There's no folder for that course under `/foss/designs/modules/` yet. Usually that's
because you ran `mod <course>` before `mod add <course>`, or because the name is misspelled.

**Fix:** Check the name against the list it printed. If the course isn't in the list, add it with
`mod add <course>`, using the name your course's Lab 01 gives. `mod add` clones the course and
moves you into its folder, and from then on `mod <course>` works.

## mod add asks for a GitHub username

**Symptom:** `mod add <course>` stops at `Username for 'https://github.com':` and waits, or it
fails with `fatal: could not read Username for 'https://github.com'`, followed by
`add_module: clone failed for <course>`.

**Cause:** GitHub wouldn't let git read `github.com/uoftasic/<course>` without logging in. `mod add`
is meant to work without a login, so either the course name is misspelled or that course's repo
isn't published yet.

**Fix:**

- Don't type a username or password. If git is waiting at the prompt, press **Ctrl+C** to stop
  it. Stopping it there leaves nothing behind, so you can run `mod add` again straight away.
- Check the spelling of the course name and run `mod add <course>` again.
- If the name is right, open `https://github.com/uoftasic/<course>` in your browser. A 404 page
  there means the repo isn't published yet. Whether or not you see a 404, ask on the
  [team Discord](https://discord.gg/hrJnP5UsGz), because only the course team can fix it.

## Pasting into the EDA Desktop

**Symptom:** Text you copied on your laptop doesn't paste into a terminal on the EDA Desktop.

**Cause:** Terminals on the desktop paste with **Ctrl+Shift+V**. Plain Ctrl+V doesn't paste in
them.

**Fix:** Click in the desktop terminal and press **Ctrl+Shift+V**, with the Control key on a Mac
too. [Copy and paste](../guide/workbench.md#copy-and-paste) has the details, including how to copy
from the desktop to your laptop.

If you use the workbench in a browser instead of VS Code, its problems are on
[The workbench in a browser](browser-desktop.md#common-problems).

## Still stuck

If none of these fit, ask on the [team Discord](https://discord.gg/hrJnP5UsGz). Include your OS,
your Docker version, the exact command you ran, and the part of the log that shows the error, but
leave out passwords and other secrets.
