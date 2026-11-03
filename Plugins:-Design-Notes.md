*By RJCoburn*

> **Status: under discussion.** Nothing on this page is built yet. It's a record
> of how we're thinking about plugins, so anyone interested can weigh in.
> Comments and ideas are welcome in
> [Issues](https://github.com/RJCogburn/open-task-manager/issues).

The question that started this: **how hard would it be to make every page a
plugin, and let people turn each one on and off?** The answer depends a lot on
what "plugin" means, so this page breaks it into three levels, explains how
each would work, and lists the trade-offs. At the end there's a proposal for
installing plugins from a repository, from inside the app.

---

## Where things stand today

Open Task Manager is already split into tools. Each page in the sidebar is a
folder in `src/tools/` (front end) with a matching file in `src-tauri/src/tools/`
(back end). The sidebar finds tools by their folder, so adding one doesn't
touch the rest of the app (see
[CONTRIBUTING.md](https://github.com/RJCogburn/open-task-manager/blob/main/CONTRIBUTING.md)).
Pages you aren't looking at already do no work.

There are two limits:

1. **Everything is decided at build time.** The tool list *looks* dynamic, but
   Vite resolves it when the app is built. A tool that wasn't there at build
   time can't appear later.
2. **Rust commands are compiled in.** Tauri needs every back-end command in a
   single list in `lib.rs`. New Rust code can't be loaded into a running app.

---

## Level 1: Turn built-in tools on and off

**What it is:** a switch per tool in Settings. A tool that's switched off
disappears from the sidebar and stops doing any work.

**How:**
- Keep a list of enabled tools in settings, and filter the sidebar by it.
- Fall back to Overview if the start page gets disabled, and hide Overview cards
  that belong to disabled tools.
- Have the shared once-a-second sampler skip readings no enabled tool, widget or
  log needs. For example, it shouldn't run `nvidia-smi` if GPU is off. This is
  where the real CPU savings come from.

| Pros | Cons |
|---|---|
| Cheap, low risk | Only the tools that ship with the app |
| Lets people trim the app to what they use | Disabled tools are still in the download |
| Lower CPU use when expensive readings are off | |
| Builds the "list of tools with switches" that later levels need | |

---

## Level 2: Leave tools out at build time

**What it is:** each Rust tool behind a Cargo feature, so a custom or minimal
build can leave out, say, Benchmarks or Disk Space entirely.

**How:** gate each tool's module and commands with `#[cfg(feature = "...")]`.
The awkward part is the single command list in `lib.rs`, which needs a macro or
conditional entries.

| Pros | Cons |
|---|---|
| Smaller builds, less code to audit | Only helps people building from source or packagers |
| Packagers can drop tools that need things their distribution doesn't ship | More build combinations to test |
| | Users can't change it without rebuilding |

Worth doing only if someone actually asks for smaller builds.

---

## Level 3: Real plugins, added at runtime

**What it is:** someone installs a plugin and a new page appears, with no
rebuild and no new release of the app.

### "Don't we need a different front end for this?"

This was the first question, and the answer is **no**. The thing that blocks it
is the *build step*, not Svelte. React, Vue and every other modern framework
are bundled the same way, so switching would leave us in the same place. The
browser engine inside the app is perfectly able to load new JavaScript while
it's running. What's missing is a **middleman**, a plugin host, between the app
and the plugins. That host has two halves.

### First Half: the front-end loader

- A plugin is a folder, for example
  `~/.local/share/open-task-manager/plugins/battery/`, holding a `manifest.json`
  and an already-built `index.js`.
- A Rust command lists the installed plugins. Tauri serves their files to the
  window through a custom address scheme (`plugin://battery/index.js`).
- The app loads each enabled plugin with `import()` and adds it to the sidebar
  next to the built-in tools.
- Plugins follow a framework-neutral contract, so authors can write their page
  in Svelte, React or plain JavaScript:

```ts
export default {
  id: "battery",
  label: "Battery",
  icon: "M3 7h16v10H3zM21 10v4M6 10v4",
  apiVersion: 1,
  mount(el: HTMLElement, host: HostApi) {
    // draw the page into el; host gives live readings, history,
    // graphs, unit formatting, and a way to call the plugin's back end
    return () => { /* clean up when the page closes */ };
  },
};
```

### Second Half: the back-end bridge

Rust can't load new code at runtime, so plugins can't add Rust. They have two
other ways to get data:

1. **The live readings.** Plugins that only need CPU, memory, disks, network,
   GPU or temperatures get the same sample the built-in pages use. No back end
   needed, and nothing measured twice.
2. **Declared commands.** The manifest lists the programs the plugin may run,
   for example:

   ```json
   {
     "id": "battery",
     "name": "Battery",
     "version": "1.0.0",
     "apiVersion": 1,
     "commands": {
       "status": ["upower", "-d"]
     }
   }
   ```

   One generic Rust command, `plugin_run(id, command)`, checks the request
   against the manifest, runs the program and hands back the output. This fits
   the project's whole idea: wrap the trusted tools Linux already has.

(Plugins in WebAssembly would be another option for heavier back-end work, but
they're much more work to support. Not planned.)

### Permissions and trust

This is the part that matters most. A task manager can end processes, change
priorities and ask for root through polkit. A plugin system means running other
people's code next to that, so:

- **Show the permissions before installing:** which programs the plugin can run.
- **No dangerous access by default.** Plugins never get `pkexec`, ending
  processes or changing priorities unless the user explicitly approves it.
- **Only load plugins from the user's own folder**, never from a system-wide
  folder another program could write to.
- **Pin the API version.** The app refuses plugins built for an API it doesn't
  support, instead of letting them break.

| Pros | Cons |
|---|---|
| Anyone can add a page without forking the app | Weeks of work, not days |
| The core app stays small and focused | The plugin API has to stay stable across versions |
| Niche tools (batteries, printers, containers, VMs, a specific RGB controller...) can exist without bloating everyone's install | Running third-party code inside a task manager is a real security risk |
| Plugin pages can use any front-end framework | Plugins can't run Rust, only programs and scripts |
| | More to support: bug reports may really be plugin bugs |

---

## Installing plugins from a repository

Copying folders by hand works, but the nicer experience is a **Plugins page in
the app** where you browse, install, update and remove plugins. Here's how that
could work.

### The repository

A separate GitHub repository, for example `open-task-manager-plugins`, holding:

- **`index.json`**: the list the app reads. One entry per plugin:

  ```json
  {
    "format": 1,
    "plugins": [
      {
        "id": "battery",
        "name": "Battery",
        "description": "Charge, health and wear for each battery",
        "author": "someone",
        "version": "1.2.0",
        "apiVersion": 1,
        "download": "https://github.com/.../battery-1.2.0.tar.gz",
        "sha256": "…",
        "signature": "…",
        "commands": ["upower"]
      }
    ]
  }
  ```

- Each plugin's source, or a link to the author's own repository.
- Plugins are added and updated through **pull requests**, so every new plugin
  and every update is reviewed before it reaches anyone.

### What the app does

1. **Fetches `index.json`** only when you open the Plugins page, or for update
   checks if you turned those on. Today the app contacts the internet only for
   the speed test and update checks, both opt-in. Browsing plugins would be the
   same kind of deliberate, opt-in request.
2. **Shows only plugins that work** with your version of the app (`apiVersion`).
3. **Before installing, shows what the plugin can do**: the programs it runs, and
   whether it asks for anything sensitive.
4. **Downloads and checks it**: the SHA-256 checksum *and* a signature, using the
   same kind of signing the app's own updates already use. If either check
   fails, nothing is installed.
5. **Unpacks it** into the user's plugin folder and turns it on. No restart needed.
6. **Updates**: compares installed versions with the index. If an update asks
   for new permissions, it asks you again instead of updating silently.
7. **Remove** deletes the folder and the plugin's settings.

Installing from a local file would stay possible for people writing their own
plugins, with a clear "this plugin isn't from the repository" warning.

### Ways to run the repository

| Approach | Pros | Cons |
|---|---|---|
| **Curated** (one repository, every change reviewed, maintainers sign releases) | Safest. One place to look. Users can trust what's listed | Reviews take maintainer time. Slower for authors |
| **Index only** (repository lists plugins hosted elsewhere, authors sign their own releases) | Less work for maintainers. Authors release on their own schedule | The listed code can change after review unless versions and checksums are pinned |
| **Open discovery** (any GitHub repository with a topic tag shows up) | No gatekeeping, grows fastest | No review at all. Too risky for a task manager |

**Suggestion:** start curated. Plugin count will be small at first, so review is
manageable, and trust is much easier to keep than to win back. Pin every listed
version by checksum, so whatever was reviewed is exactly what gets installed.
If it grows, move toward "index only" for authors with a track record.

---

## What I am currently working on

1. **Level 1**: switches for built-in tools. Useful on its own right away.
2. **The loader**: plugins from a local folder, with the front-end contract and
   API version.
3. **The back-end bridge**: declared commands and the permission prompt.
4. **The repository**: `index.json`, signed downloads, and the Plugins page.

Each step is useful by itself, and none needs a rewrite of the front end. Level 2 Is it really needed?

If you'd use plugins, or have one in mind you'd like to write, please say so in
[Issues](https://github.com/RJCogburn/open-task-manager/issues). Knowing what
people want to build is the best guide to what the plugin API needs.