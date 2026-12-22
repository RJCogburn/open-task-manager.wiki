Open Task Manager has two security pages, and they do very different jobs.
**Virus scan** uses ClamAV to look for harmful files. **Security audit** uses
**Lynis** to look at how your computer is set up. This page explains what Lynis
is, how the two differ, and whether the paid version is worth it for you.

**The short answer:** the free Lynis, which Open Task Manager uses, is all most
home computers need. The paid version is made for companies.

---

## What Lynis is

[Lynis](https://github.com/CISOfy/lynis) is a free, open source security
checker made by a company called CISOfy. It has been around since 2007.

Think of a home inspector who walks around checking the locks, windows and smoke
alarms, then hands you a list. Lynis does that for your computer. It looks at
things like:

- whether a firewall is running
- the boot loader and kernel settings
- user accounts and passwords
- SSH, if you have it
- permissions on important files
- installed packages with known security problems, where your system has a tool
  that can check

At the end you get warnings, suggestions, and a **hardening index** out of 100.
Lynis itself only looks. It doesn't change your settings.

---

## How it differs from ClamAV

| | ClamAV (Virus scan) | Lynis (Security audit) |
|---|---|---|
| The question it answers | Is there a harmful file here? | Is this computer set up safely? |
| What it looks at | The contents of your files | Settings, services, accounts and permissions |
| How it works | Compares files with millions of known threats | Runs a few hundred checks |
| Needs regular updates | Yes, new threats appear daily | Much less often |
| What you get | A list of flagged files | A score and a list of suggestions |
| When to use it | After downloading something you're unsure of | After setting up a computer, then now and then |

**Neither replaces the other.** Lynis won't find a virus in your Downloads
folder. ClamAV won't tell you that your firewall is off. In the home inspector
comparison, ClamAV is the one checking whether a burglar is already inside.

---

## The paid version: Lynis Enterprise

CISOfy also sells **Lynis Enterprise**, a service for companies built on the same
free Lynis. It adds a central dashboard for many computers, reports, compliance
checks for rules such as PCI DSS and HIPAA, extra plugins and support. In December 2026 CISOfy listed
it at [$3 per system per month](https://cisofy.com/pricing/), billed as a
one-year subscription. Open Task Manager doesn't include it or need it.

**It may be worth it if you:**

- look after many Linux computers or servers
- have to prove to an auditor that they meet a standard
- want them checked every day and the results kept in one place

**It probably isn't if you:**

- have one or a few computers at home. The dashboard and compliance reports
  solve problems you don't have.
- don't want details about your computer sent elsewhere. The online version
  collects audit data on CISOfy's servers. (Companies can ask about hosting it
  themselves.)
- expect it to catch viruses. It doesn't, any more than the free one does.

---

## Quick audit and Full audit are both free

The Security audit page has two buttons. Both run the free Lynis, and neither
has anything to do with the paid version.

- **Quick audit** needs no password, but skips the checks that need
  administrator rights.
- **Full audit** asks for your password and can run those checks too, so it gives
  a more complete picture. It usually takes one to three minutes, and can't be
  stopped from the app once it starts.

---

## Don't chase a score of 100

Many of Lynis's suggestions are written for servers. Following all of them on a
desktop can take away things you use, for little gain. For example:

- Turning off **SysRq** removes a key combination some people use to recover a
  frozen system.
- Restricting **ptrace** can get in the way of debugging tools.
- Changing network redirect settings can matter if your computer shares its
  internet connection.

Desktops commonly score in the 60s, and that's fine. The score is a guide, not a
grade. Start with the **warnings**, then read the suggestions and act on the
ones that make sense for how you use your computer.

Open Task Manager helps with this:

- It explains findings in plain words and marks the ones **mostly for servers**.
- Where a fix is safe, there's a button. It shows the exact command first and
  tells you if there's a downside.
- Changes to your settings are listed under **Changes made here**, where you can
  **undo** them.

---

## Does it send anything out?

Open Task Manager doesn't upload your results, and the free Lynis only does if
someone sets it up to. Lynis may do a quick online check for a newer version of
itself while it runs.

---

## See also

- [New in 0.87: Virus Scan](https://github.com/RJCogburn/open-task-manager/wiki/New-in-0.87:-Virus-Scan)
- [Lynis on GitHub](https://github.com/CISOfy/lynis)
- [CISOfy's Lynis page](https://cisofy.com/lynis/)

Something unclear? Please
[open an issue](https://github.com/RJCogburn/open-task-manager/issues).
