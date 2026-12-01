# Lab 02: Install Docker and VS Code

In this lab you'll install Docker Desktop (or Docker Engine on Linux), run Docker's `hello-world`
test to show that it works, and install VS Code with its Dev Containers extension. In Lab 03, VS
Code opens the course workbench inside a Docker container, so Lab 03 needs Docker running and VS
Code with Dev Containers installed.

## Before you start

- Finish [Lab 01](../labs/lab-01-terminal-and-git-overview.md), so that you know how to open a
  terminal.
- Read [Why a containerized toolchain](../guide/why-containers.md) and
  [What Docker and VS Code need](../guide/install-docker.md).
- Check that you have roughly 15 GB of free disk and permission to install software. On a
  school- or work-managed laptop you may need admin or IT permission.

Time: 40 minutes to 1 hour. Allow longer on Windows if you have to change a BIOS setting.

## Part 1: Install Docker

Follow the steps for your operating system.

### macOS

1. Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop/). There are
   two downloads, one for Apple silicon and one for Intel chips; pick the one that matches the
   **Chip** or **Processor** line in **Apple menu → About This Mac**.
2. Open the downloaded file, drag Docker into Applications, then launch it. Accept Docker's
   subscription terms when it asks, because Docker Desktop doesn't start until you do.
3. Wait until the Docker icon in the menu bar stops animating, then click the icon. Its status
   should read **Engine running**.
4. In Docker Desktop, open **Settings → Resources** and allocate at least 4 GB of RAM.

### Windows

1. Install [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/). During
   setup, leave the default **Use WSL2 instead of Hyper-V** option checked.
2. If a window asks you to enable virtualization in BIOS/UEFI:
   1. Restart your computer and enter the BIOS/UEFI setup. You get there by pressing a key right
      after the computer powers on, usually `F2`, `Del` or `Esc`; the exact key is shown briefly
      on screen as it starts.
   2. Find the setting called **Virtualization**, **Intel VT-x** or **AMD-V**, and enable it.
   3. Save and exit. The computer boots back into Windows.
3. Open Docker Desktop, accept Docker's subscription terms if it asks, and wait until it shows
   **Engine running** in the bottom-left corner.

### Linux

1. Install Docker Engine or Docker Desktop for your distro, from your distro's package manager or
   following [docs.docker.com](https://docs.docker.com/engine/install/). On Ubuntu, don't install
   the Docker snap package: VS Code's Dev Containers extension doesn't support it.
2. Add your user to the `docker` group, so you don't need `sudo` for every `docker` command:

   ```bash
   sudo usermod -aG docker $USER
   ```

3. Log out and log back in, or restart. A group change only takes effect when you log in, so it
   doesn't apply to the session you're already in.

You should see **Engine running** in Docker Desktop. If you're on Linux with Docker Engine, run
`groups` after you log back in, and you should see `docker` in the list.

## Part 2: Run hello-world

1. Open a terminal. On Windows, use Windows Terminal or PowerShell.
2. Run:

   ```bash
   docker version
   docker run --rm hello-world
   ```

You should see version information from `docker version`, with a `Client` section and a `Server`
section, and then `hello-world` prints a paragraph starting with `Hello from Docker!`. If the
`Server` section is missing or shows an error, the Docker engine hasn't started yet, so wait for
**Engine running** and try again. On Linux, an error that mentions `permission denied` means the
`docker` group change from Part 1 hasn't applied yet, and logging out and back in will fix it.

If `hello-world` fails, fix Docker before you go on, because every later step in the course
depends on it. Start with the
[Troubleshooting](../reference/troubleshooting.md#docker-wont-start-or-hello-world-fails) page.

## Part 3: Install VS Code and Dev Containers

VS Code is the editor you'll work in for the rest of the courses, and its Dev Containers extension
is what lets it run inside the workbench container.

1. Download VS Code from [code.visualstudio.com](https://code.visualstudio.com/) and install it:
   - On macOS, open the download. If it's a `.zip` file, double-click it to get
     **Visual Studio Code**. Drag **Visual Studio Code** into Applications, then open it from
     there.
   - On Windows, run the installer and keep its default options.
   - On Linux, download the `.deb` package (Debian, Ubuntu) or the `.rpm` package (Fedora and
     others) and install it with your package manager, for example
     `sudo apt install ~/Downloads/code_*.deb` if your browser saved it in `Downloads`.
2. Open VS Code, then open its Extensions view: click the Extensions icon (four squares) in the
   bar down the left edge, or press **Ctrl+Shift+X** (**Cmd+Shift+X** on a Mac).
3. Type `Dev Containers` in the search box at the top of the view. Click the result named
   **Dev Containers** whose publisher is **Microsoft**, and click **Install**. Its identifier,
   shown on its page, is `ms-vscode-remote.remote-containers`.

You should see **Dev Containers** in the Extensions view under **Installed**.

That's everything you install on your laptop. The other VS Code extensions the courses use,
Python, Jupyter and the UofT ASIC Workbench, VS Code installs inside the container the first time
you open the workspace there, in Lab 03.

## Finishing

You're done when `docker run --rm hello-world` prints `Hello from Docker!` on your own computer,
VS Code lists **Dev Containers** under **Installed**, you have roughly 15 GB of free disk for an
image several gigabytes in size, and, on a Mac, Docker Desktop has at least 4 GB of RAM.

### Submit

Nothing to submit.

Next on the Course path: read [The workbench in VS Code](../guide/workbench.md) and
[What the smoke test checks](../guide/smoke-test.md), then do
[Lab 03: Launch the workbench](../labs/lab-03-launch-the-workbench-overview.md).
