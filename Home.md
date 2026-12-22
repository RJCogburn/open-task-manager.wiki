# Why Open Task Manager

*By RJCogburn*

A friend of mine was about to pay for an app so he could see all the system
information he wanted in one place. The thing is, Linux already has every one
of those tools, and they're free. They're just scattered: `sensors` for
temperatures, `smartctl` for drive health, `ss` for network connections,
`nvidia-smi` for the graphics card, `ncdu` or Filelight for disk space, `fio`
for benchmarks, and so on. Most people don't want to learn a dozen commands to
find out why their fan is loud.

So I built Open Task Manager: one window that brings those tools together, with
live graphs, for nothing. This page walks through everything it does and why I
think it's a better daily tool than the task manager that came with your
desktop.

![Overview: every processor, graphics card, drive and network interface at a glance](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/overview.png)

---

## The short version

The task manager that ships with GNOME or KDE does a good job at its core
job: a process list and a few graphs for CPU, memory and network. Open Task
Manager does that too, and then keeps going:

- **Every piece of hardware, not just the CPU.** Every GPU (NVIDIA and AMD side
  by side), every drive, every network interface, every sensor.
- **Answers, not just numbers.** Is my drive healthy? What's filling it up?
  Which program is using the network? Can other computers reach it? Was that
  program installed by my package manager, or did it come from somewhere else?
- **"Why is it slow?"** A slowdown check looks for what's holding the computer
  up and explains what it finds.
- **Things you'd normally need separate apps for.** A disk space analyzer,
  benchmarks, an internet speed test, a startup manager, a security audit, a
  virus scan, an installed-apps list by size, and recorded history, all in one
  window.
- **It keeps working when you close it.** It can sit in the tray, keep logging,
  show a desktop widget, and share its readings with Plasma widgets, GNOME
  extensions or conky.
- **Light.** About 4.6% of *one* core on the Overview page, which on a 32-thread
  CPU is roughly 0.15% of the processor.
- **Honest.** No account, no telemetry, no paid tier, GPL-3.0 licensed.

---

## Everything it does

### Overview

One screen with CPU, memory, every GPU, every drive and every network interface,
each with a live graph. You can drag the cards into the order and columns you
like, and the layout is remembered. Click any graph to pause them all, then step
through time with the arrow keys.

### Slowdown check

![Slowdown check page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/slowdown.png)

Looks for what could be making the computer slow right now: programs waiting on
the processor, memory or disks, swapping, programs using too much, full or
failing drives, heat, and slow start-up. Each finding is explained, and some
come with a fix. For stutters that come and go, it can watch for 30 seconds and
show what was busiest at the worst moments.

### History

![History page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/history.png)

Read back what the app recorded while you weren't watching: a whole day or part
of one, with each line's average and peak. Put two days side by side to compare
before and after a change. (Turn recording on in Settings first.)

### Processes

![Processes page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/processes.png)

- Sort by name, PID, user, CPU, memory, disk activity, status or priority
- See which programs load each graphics card, and how much of its memory they hold
- Search by name, full command line or PID
- Show only your own processes, and hide or show kernel threads
- End, kill, or change a process's priority (Highest to Lowest, no need to
  remember what a "nice value" is)
- If the process belongs to another user or root, it asks for your password
  through polkit instead of making you restart the app with `sudo`
- Handles thousands of processes smoothly: only the rows you can see are drawn

### CPU, Memory, GPU

- Live graphs with a per-thread CPU graph for every logical core, plus clock
  speeds
- Memory and swap in use
- **NVIDIA** cards through `nvidia-smi` and **AMD** cards through the amdgpu
  driver, in the same window: use, video memory, temperature, power draw, clock
  and fan speed

![GPU page: NVIDIA and AMD side by side](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/gpu.png)

### Disks

![Disks page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/disks.png)

A card for each drive with its model, space used, read and write speed,
temperature and **SMART health**, so you find out a drive is failing *before* it
fails. Each drive also has a folder-by-folder look at what's filling it.

It also shows each drive's firmware version, warns about versions known to be
bad, and offers updates where fwupd has them.

### Disk Space

A fast, parallel disk scanner in the spirit of ncdu and Filelight. It counts the
space each file really uses on disk, then lets you browse folder by folder, see
the largest files, and see space broken down by file type. No separate app to
install.

### Network

- Live graphs per interface, in bits or bytes
- **Which programs are using each interface, busiest first**
- **Where each of those programs came from**: a system package, a Flatpak, a
  Snap, an AppImage, your home folder, or installed by hand. If a program sits
  in a system folder but *no installed package owns it*, it gets flagged. That's
  the kind of thing you want to know about.
- A built-in internet speed test (LibreSpeed)

### Connections

![Connections page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/connections.png)

Every open socket, which program holds it, and how exposed it is:

- **Network**: listening, and other computers can reach it
- **Local**: listening, but only this computer can reach it
- **Outbound**: a connection out to somewhere else

It's what `ss -tunap` tells you, without having to read `ss -tunap`.

### Power & Thermals

Every temperature, fan and voltage that lm-sensors can see, plus GPU power and
CPU power (through RAPL, which needs root). Celsius or Fahrenheit.

### Benchmarks

- CPU and memory benchmarks, built in
- Disk benchmark with `fio`
- Graphics benchmark with `glmark2`
- Internet speed with LibreSpeed

Results can be remembered so you can compare before and after a change.

### Installed Apps

Your pacman, dpkg, rpm and Flatpak packages in one list, sorted by size, so you
can see what's actually taking up room.

### Startup

![Startup page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/startup.png)

Everything that starts with the computer or when you log in: autostart apps,
your services, system services and `@reboot` crontab lines, in one list with a
switch for each. It shows how long each one held up start-up and how much memory
it uses now.

### Security audit

![Security audit page](https://raw.githubusercontent.com/RJCogburn/open-task-manager/main/docs/screenshots/security.png)

Runs [Lynis](https://github.com/CISOfy/lynis) and explains each finding in plain
words. Safe fixes come with a button and can be undone. Findings that are best
left alone on a desktop say why. See [What Is Lynis?](https://github.com/RJCogburn/open-task-manager/wiki/What-Is-Lynis).

### Virus scan

*New in 0.87.* Checks Downloads, your home folder or any other folder with
[ClamAV](https://www.clamav.net/), with its scan settings on the page. It shows
how fresh the virus definitions are, and lists files that were too big to check
fully instead of calling them clean. See
[New in 0.87: Virus Scan](https://github.com/RJCogburn/open-task-manager/wiki/New-in-0.87:-Virus-Scan).

### Plugins

Pages other people write, loaded from a folder once you approve them. See
[how plugins work](https://github.com/RJCogburn/open-task-manager/wiki/Plugins:-Design-Notes) and
[how to write one](https://github.com/RJCogburn/open-task-manager/blob/main/docs/plugins.md).

### System tray, widgets and the readings feed

- **Tray**: close the window and it keeps running (and logging) in the tray. It
  can start in the tray when you log in.
- **Desktop widget**: a see-through panel showing just the readings you pick
  (CPU, memory, GPU, network, disks, temperature), vertical or horizontal.
- **Readings feed**: turn it on and the app writes its live readings to a small
  JSON file in memory (`$XDG_RUNTIME_DIR/open-task-manager/readings.json`).
  Plasma widgets, GNOME extensions, conky or your own scripts can read it,
  so nothing gets measured twice. No network port is opened and nothing is
  written to disk. See [the readings feed docs](https://github.com/RJCogburn/open-task-manager/blob/main/docs/readings-feed.md).

### Recording

Record the hardware you choose (CPU, memory, disks, network, GPU,
temperatures) to CSV files, one per kind of hardware per day, at the interval
you choose. Old files are cleaned up after the number of days you set. Open
them on the History page, or in any spreadsheet, to see what your machine was
doing overnight.

### Settings

Graph style (smooth, straight, step or bars), fill, grid, line thickness and
how much history to keep; light, dark, Neon and HUD themes, or your system's;
your own accent, background, sidebar, panel and text colors; units; update speed
(0.5, 1, 2 or 5 seconds); start page; start at login; confirm before ending a
process; switching off pages you don't use, which stops their work too; and the
recording, widget, plugin and update options above.

### Updates

The app tells you when a new version is out, and can check daily and install
updates by itself. Updates are **signed**, and the app refuses any that aren't.

---

## Why it's better than the built-in task manager

### 1. One window instead of a dozen tools

This is the whole reason the project exists. Here's what you'd otherwise reach
for:

| To find out... | Normally you'd use | In Open Task Manager |
|---|---|---|
| Temperatures, fans, voltages | `sensors` | Power & Thermals |
| Whether a drive is failing | `smartctl` | Disks |
| What's filling a drive | ncdu, Filelight, Baobab | Disk Space |
| What's listening on the network | `ss`, `netstat`, `lsof` | Connections |
| Which program is using bandwidth | nethogs, iftop | Network |
| GPU use, temperature and power | `nvidia-smi`, radeontop, nvtop | GPU |
| CPU power draw | powertop, turbostat | Power & Thermals |
| Disk and graphics speed | `fio`, `glmark2` | Benchmarks |
| Internet speed | a website | Network / Benchmarks |
| Which packages are biggest | package manager queries | Installed Apps |
| What starts with the computer | `systemctl`, autostart folders, `crontab` | Startup |
| Why the computer is slow | `top`, `iostat`, `vmstat`, `systemd-analyze` | Slowdown check |
| Whether security settings could be better | `lynis` | Security audit |
| Whether a download is infected | `clamscan` | Virus scan |
| What happened while you were away | a script and cron | History |

Open Task Manager doesn't reinvent these tools. It **uses** them, the same
trusted open source programs, and puts the results somewhere you can actually
read them. If an optional one isn't installed, the page that needs it offers to
install it with your package manager, asking for your password first.

### 2. It's built to answer real questions

A graph that says "network: 4 MB/s" isn't very useful. "Firefox is using 4 MB/s
on your Wi-Fi" is. "This program is listening on a port other computers can
reach, and no package on your system installed it" is even more useful. Most of
the features above are designed around the question someone is actually
asking, not just the raw number.

### 3. It works the same on every desktop and distribution

GNOME, KDE, XFCE, Cinnamon, a tiling window manager: it looks and behaves the
same. Packages are provided for Ubuntu, Debian, Mint, Pop!\_OS, Fedora and
openSUSE, an AppImage runs on almost anything, and there's a PKGBUILD for Arch,
CachyOS and Manjaro. pacman, dpkg, rpm and Flatpak packages all show up in
Installed Apps.

(Flatpak and Snap versions aren't offered on purpose: their sandbox hides other
programs' processes, and a task manager has to see them.)

### 4. It doesn't stop when the window closes

Built-in task managers are something you open when there's a problem. Open Task
Manager can also run quietly in the tray, record its readings, show a desktop widget and
feed your other widgets, so when there *is* a problem you already have the
history.

### 5. It's light

Measured on a Ryzen 9 9950X3D, updating once a second, with the window open:

| Page | Total, as share of one core |
|---|---|
| Overview | ~4.6% |
| CPU | ~3.5% |
| Processes | ~8% |

Pages you're not looking at do no work, apart from the one shared sample per
second that keeps the graph history filled. Set the update speed to 2 or 5
seconds and it drops further. It's written in Rust with a small Svelte
interface on Tauri, not a bundled copy of Chrome.

### 6. It respects you

- No account, no telemetry, no ads, no paid tier
- It only contacts the internet when you ask it to: to run a speed test, check
  for drive firmware, install a missing tool or update virus definitions. If you
  say yes, it also asks GitHub once a day whether there's a new version, and
  ClamAV keeps its own definitions up to date
- Signed updates
- GPL-3.0: the code is all there to read, change and share

### 7. It's easy to add to

Each tool lives in its own folder, front end and back end. If there's a tool you
wish were in here, [CONTRIBUTING.md](https://github.com/RJCogburn/open-task-manager/blob/main/CONTRIBUTING.md)
explains how to add one. Or write a
[plugin](https://github.com/RJCogburn/open-task-manager/blob/main/docs/plugins.md), which needs no changes to the app.

---

## Get it

Download the package for your system from the
[latest release](https://github.com/RJCogburn/open-task-manager/releases/latest).
Install instructions are in the
[README](https://github.com/RJCogburn/open-task-manager#install).

If something doesn't work, or you'd like a feature, please
[open an issue](https://github.com/RJCogburn/open-task-manager/issues). And
thank you to Claude for turning this into a morning project instead of a
week-long headache. Enjoy!