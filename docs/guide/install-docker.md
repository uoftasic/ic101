# What Docker and VS Code need

**Docker** is the program that downloads the toolchain image described in
[Why a containerized toolchain](../guide/why-containers.md) and runs it as a container. The rest of
the course runs inside that container, so none of it works until Docker is installed and running.
**VS Code** is the editor you work in, and its **Dev Containers** extension starts the container
for you and runs VS Code inside it. You'll install all three in
[Lab 02](../labs/lab-02-install-docker-overview.md). This page explains what the installers ask of
your computer, and why.

## Disk, memory and permission

- Roughly 15 GB of free disk space, which covers the image, with the PDK inside it, and room to
  work.
- Permission to install Docker Desktop (or Docker Engine on Linux) and VS Code. On a school- or
  work-managed laptop this may need admin or IT permission.
- On a Mac, Docker Desktop needs at least 4 GB of RAM, which you set under
  **Settings → Resources**. Apple silicon Macs (M1 and later) work too, because the
  IIC-OSIC-TOOLS image is multi-arch, which means it's built for their processors as well as for
  Intel ones.

## Windows: WSL2 and virtualization

**WSL2** is a compatibility layer that lets Windows run a lightweight Linux environment behind the
scenes. Docker Desktop needs it and uses it by default, and the installer offers to set it up for
you. Keep that default by leaving the installer's **Use WSL2 instead of Hyper-V** option checked.

Docker also needs your processor's virtualization support switched on in the BIOS/UEFI setup, the
settings screen your computer shows before Windows starts. The setting is usually called
Virtualization, Intel VT-x or AMD-V. If it's off, Docker shows a window asking you to enable it,
and Lab 02 walks you through turning it on.

## Linux: the docker group

On Linux, your user has to be in the `docker` group before it can talk to Docker without `sudo`,
and until it is, `docker` commands fail with `permission denied`. Adding yourself to the group
doesn't take effect straight away: the change applies only after you log out and back in, and
terminals that were already open won't pick it up.

## VS Code and Dev Containers

On your laptop you install only VS Code and one extension for it, Dev Containers, which Microsoft
publishes. The `workspace` repo you clone in Lab 03 has a file, `.devcontainer/devcontainer.json`,
that tells Dev Containers which image to start, where to put your files in the container, and
which other VS Code extensions to install there: Python, Jupyter, and the UofT ASIC Workbench,
which shows the container's Linux desktop in a VS Code tab. So those extensions live in the
container, and you don't install them on your laptop.

## Pulling the image

**Pulling** an image means downloading it. The first time you open the workspace in its container
in Lab 03, Docker pulls `hpretl/iic-osic-tools-devcontainer:<tag>`, where the tag is currently
`2026.08`. The download is about 3.8 GB (3.6 GB on an Apple silicon Mac), and the image takes about
12 GB on disk once it's unpacked, so use a stable network connection and expect it to take
several minutes or more. Later starts reuse the copy on your computer. The
[IIC-OSIC-TOOLS releases](https://github.com/iic-jku/IIC-OSIC-TOOLS/releases) page lists the tags.

## The hello-world check

Part 2 of Lab 02 runs `docker run --rm hello-world`, which runs Docker's own test image.
When Docker is working, that command prints a message starting with `Hello from Docker!`.

Next: [Lab 02: Install Docker and VS Code](../labs/lab-02-install-docker-overview.md).
