Open Task Manager 0.87 has a **Virus scan** page. It checks your files with
[ClamAV](https://www.clamav.net/), the open source antivirus engine, and puts
its scan settings on the page, so there are no commands or config files to
learn.

> **Getting it:** 0.87.0 is in the source now. On Arch, CachyOS and Manjaro you
> can [build the package](https://github.com/RJCogburn/open-task-manager#install)
> today. The `.deb`, `.rpm` and AppImage will be on the
> [releases page](https://github.com/RJCogburn/open-task-manager/releases) once
> 0.87.0 is published there.

---

## Do you need a virus scanner on Linux?

Linux itself is rarely the target. The files you download can still carry
malware, though: Windows programs, documents and archives that you might pass on
to someone else or run through Wine. A quick scan of Downloads is an easy check.

A clean result means ClamAV didn't recognise anything harmful. No scanner
catches everything, so it's still worth being careful about where files come
from.

---

## First scan

1. Open **Virus scan**. If ClamAV isn't installed, the page offers to install it.
2. Under **Automatic updates**, click **Turn on** and enter your password.
   ClamAV can't recognise anything until its virus definitions have downloaded.
3. When the definitions appear in the table, click **Scan Downloads**.

You can also scan your home folder, or type the path of **any other folder**,
such as a USB stick or a second drive.

Scanning only reads your files, and nothing leaves your computer. If something
is flagged, you can open its folder or move it to the Trash, where you can still
get it back. The app never deletes or moves a file by itself.

---

## How fresh are the definitions?

The page shows when they last updated and, for each set, its version, number of
signatures and publish date:

- **daily**: the newest threats, updated most often
- **main**: the large base set, which changes rarely
- **bytecode**: small programs that detect harder cases

An old date on *main* or *bytecode* is normal. *daily* is the one to watch, and
the page warns you if the newest set is more than three days old. **Update now**
fetches the latest.

---

## Scan options

Open **Scan options** to change how scans work. Changes are saved as you make
them and apply to the next scan. **Back to defaults** undoes them all.

| Group | What you can change |
|---|---|
| What to scan | Other drives, links, whether to use the ClamAV service |
| What to flag | Suspicious patterns, unwanted programs, phishing, macros, password-protected files and more |
| Limits | Largest file, data and files per archive, time per file, folder depth |
| Kinds of file to look inside | Archives, programs, PDFs, Office documents, web pages, email, pictures and more |
| Engine details | ClamAV's finer settings, for people who know they want them |
| Leave out | Files and folders to skip: a full path, a name like `node_modules`, or a pattern like `*.iso` |

A few worth knowing about:

- **Largest file** is 100 MB unless you change it. Raise it to check big
  installers and disk images. ClamAV can't go past 2 GB.
- **Possibly unwanted programs** also flags adware, miners and password tools.
  Expect more false alarms.
- **Use the ClamAV service** makes scans start sooner, but the service follows
  its own `clamd.conf`, not the options on this page.

---

## Nothing skipped in silence

By default, `clamscan` treats a file that's over its limits as clean and doesn't
mention it. It also stops 15 folders deep without saying so.

Open Task Manager lists the files that went over a limit, so you know what
wasn't fully checked, and it goes 100 folders deep unless you change it. (Scans
through the ClamAV service follow that service's settings instead.)

---

## Scheduled scans and quarantine

Those are handled by [ClamUI](https://clamui.com/), a separate app for ClamAV.
If it's installed, **Open ClamUI** on the page starts it.

---

Found a problem, or a setting that could be explained better? Please
[open an issue](https://github.com/RJCogburn/open-task-manager/issues).
