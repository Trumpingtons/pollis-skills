---
name: package-toolbox
description: "Package a toolbox: build a Pollis toolbox (a .vsix extension) from Pollis menu entries the user picks, in the menus and order they want, for example one toolbox per course for a teacher's students. Triggers include 'make a toolbox from these panels', 'package these menu entries as an extension', 'build a toolbox for my course', 'Extension Agent', 'build an extension from this spec', 'package my new panel'. The create-panel skill hands its new panels over to this one."
metadata:
  updated: "2026-12-05"
---

# Package a Toolbox

Builds a Pollis toolbox from a spec: a list of Pollis menu entries (the panels) and the menus and order they go in. The result is a `.vsix` file the user installs in Pollis with **Extensions: Install from VSIX...**, or gives to others (a teacher to their students, say). A toolbox has no code: its panels are copies of Pollis panels with their wikis and notebook tutorials.

The mechanical work is done by the builder script, `makeToolbox.mjs`, in the `scripts` folder of this plugin: two folders up from this SKILL.md, then `scripts/` (this file is `<plugin>/skills/package-toolbox/SKILL.md`, the script is `<plugin>/scripts/makeToolbox.mjs`). If there is no `scripts` folder there (the skills were installed on their own, in `~/.agents/skills`), it is `~/.pollis/agents/pollis-agents/scripts`. Use its absolute path in the commands below, quoted. You do the parts that need judgment.

It needs Node.js 22 or later (`node --version`); if Node is missing or older, tell the user to install it from nodejs.org and stop. It reads Pollis' panels from the public Pollis repository on GitHub, so it needs the internet; nothing is installed and Pollis itself is not changed.

## The builder

```
node "<plugin>/scripts/makeToolbox.mjs" list [words...]
node "<plugin>/scripts/makeToolbox.mjs" build <spec.toml> --out <toolboxes folder> [--overwrite]
node "<plugin>/scripts/makeToolbox.mjs" pack <toolboxes folder>/<name>
```

- `list` prints the panels whose id, title, menu title or command contain all the words, with their commands and menu titles; a panel marked NOT PORTABLE cannot go in a toolbox (it has its own code), with the reason. `list` alone also prints the menus a toolbox can go in.
- `build` writes the toolbox in its folder, `<toolboxes folder>/<name>/` (package.json, panels/, wiki/, notebooks/, docs/ when it has documentation, icon.png, README.md), and `<toolboxes folder>/<name>/dist/<name>-<version>.vsix`. The folder keeps everything else in it: the spec, the sources of the Toolbox Vignette and `dist/`. Building again needs `--overwrite`, which replaces only what the build writes. The build stops when a panel of the user's own, with its `wiki/` and `notebooks/`, is where it writes: those belong in the panels folder.
- `pack` packages a toolbox folder again, after its README was edited, into its `dist/`. The `.vsix` holds only what the build writes, never the spec or the vignette's sources.

## The spec

```toml
[extension]
name = "pollis-toolbox-stats101"     # lower case letters, digits and hyphens
displayName = "Statistics 101"
description = "The panels of the Statistics 101 course."
version = "0.1.0"                    # optional, default 0.1.0
author = "Ana Silva"                 # optional: shown in Pollis as the publisher

[[menu]]                             # one or more
id = "stats101"
title = "Statistics 101"             # the submenu's title, at the end of Extend
order = 1                            # optional: the order among the toolboxes there

[[menu.items]]                       # the entries, in the order wanted
command = "chiara.statistics.lm"     # the menu entry's command (from list), or panel = "lm", or toml = "../../panels/garch.toml"
title = "1. Linear Regression"       # optional: the menu title, default the one in Pollis

[[menu.documents]]                   # the Toolbox Vignette
title = "Statistics 101"
description = "What the panels of the course are for, and when to use each."   # optional
source = "vignette/stats101.tex"        # the main .tex file, relative to the spec

[view]                               # optional: the toolbox's own View of Pollis
name = "Fractals"                    # optional, default: the displayName
project = "../Fractals.jl/Project.toml"   # optional: the package; the Pollis panels its direct dependencies power show
exclude = ["rouge"]                  # optional: panels its dependencies bring in that the View leaves out
panels = ["ht"]                      # optional: more Pollis panels, by id
needs = ["plots", "database"]        # optional
data = ["fred", "pollis.explore.zenodo"]   # optional: entries of Explore > Access Data Libraries
show = []                            # optional: more menu items or submenus, by command or menu id
hide = []                            # optional: items hidden anywhere in the menu bar
sideBar = []                         # optional: more side bar views, by the id of their icon
```

- **Origin**: each `[[menu.items]]` names a menu entry by its `command`, or the panel by `panel = "<id>"`. The user names entries by their menu titles: find them with `list` and say which command you chose when there is more than one match. A command that opens a panel on a given model (shown by `list`) opens the copy on that model too.
- **A panel of the user's own** (written by the `create-panel` skill, or by hand) is `toml = "<path>"`, relative to the spec (`../../panels/<id>.toml` for a panel in the panels folder of a Pollis Cabinet): its id is the file name, and its `wiki/` and `notebooks/` folders next to it are copied with it. The build checks it with the validator first and stops on an error: fix it with the `create-panel` skill's reference, then build again.
- **Destination**: a toolbox does not choose its menu. Its submenu goes at the end of Extend, and the user can move it, or any of its panels, to another menu with the toolbox's Edit button. `inline = true` puts the entries straight into Extend, without a submenu. Items take `group` and `order` (default: their position).
- **Submenus**: `[[menu.submenus]]` adds a submenu to the toolbox's menu, with `id`, `title`, `group` and `order`. An item joins it with `submenu = "<id>"`, and its `group` and `order` then apply inside it. Not with `inline = true`.
- **Toolbox Vignette**: each toolbox comes with one, a brief overview of what it contributes, which Pollis lists in **Help > Documentation > Toolbox Vignettes** and compiles with PollisTeX (the XeTeX of Tectonic) the first time it is opened. It is LaTeX, not Markdown: the wikis are the Markdown. It has one short section per menu item or panel, saying what it is for and when to use it, and points to that panel's wikis for the details without repeating their text. Each `[[menu.documents]]` names the main `.tex` file (letters, digits, `-` and `_` in its name); the build copies the `.tex` and `.bib` files of its folder and its `resources/` folder (images, `.png` or `.jpg`) into `docs/<main file's name>/`. The sources must compile with XeTeX: `fontspec` rather than `inputenc`, no shell escape. The user writes the vignette, or asks you to; take its content from the panels' TOMLs and wikis, and do not invent any.
- **Its View of Pollis**: a toolbox made for one package can come with a View, a Pollis that shows only what the package needs. The build writes it to `view.json`. Pollis offers it once, when the toolbox is installed. While it is in use it is locked: no other View can be used until the toolbox is uninstalled or disabled in the Extensions pane. It always shows the toolbox's own menu, the Help menu, the Explorer, Julia's views and Extensions, and also:
  - the Pollis panels whose Powered by line names one of the package's direct dependencies, the `[deps]` of its `Project.toml` (Julia's standard libraries are left out). Hypothesis Testing shows for a package that depends on HypothesisTests, say. The build prints which dependency brings in which panel; `exclude` leaves a panel out;
  - `panels`, more Pollis panels by id (find them with `list`);
  - `needs`: `plots` adds Explore > Visualise, `database` adds Explore > Access Databases and the Databases view;
  - `data`: the entries of Explore > Access Data Libraries the package fetches its data from, by panel id (`fred`, `ecb`, `yfin`, `hfds`, ...) or by command (`pollis.explore.zenodo`);
  - `show`, `hide` and `sideBar`: any other menu item, submenu or side bar view, by id, as in the Views panel of Pollis.
- Optional `prefix` in `[extension]` (default: the name without `pollis-toolbox-`) names the copies: panel `<prefix>.<id>`, wiki and notebook folders `<prefix>.<folder>`.

## Where the toolbox is saved

Each toolbox has a folder of its own, `<toolboxes folder>/<name>/`, which holds everything of it: its spec as `toolbox.toml`, the sources of its Toolbox Vignette (in `vignette/`, say), what the build writes, and the `.vsix` files in `dist/`.

The toolboxes folder is that of the Pollis Cabinet open, when the open folder is one (it has a `pollis.toml` file), since that is where the user's work belongs: the folder the `toolboxes` line of the `[folders]` table of `pollis.toml` names, relative to the workspace, else `toolboxes/` (create it when missing). Otherwise it is `~/.pollis/toolboxes/` (create it when missing). Use another folder only when the user names one; never a folder of a particular computer.

## Steps

1. **Understand the request.** Find each panel the user names with `list`; if a name matches several panels or none, ask. If something is missing (name, display name, description, the author to show as publisher, where the entries go, their order, and the Toolbox Vignette: where its main `.tex` file is, or that you are to write it), ask once, offering sensible defaults. When the toolbox is made for one package, ask in the same message whether it should come with its own View, and if so where the package's `Project.toml` is, whether it needs plots or a database, and which data libraries it fetches data from. In the same message, ask where to publish it (step 6): nowhere (the `.vsix` only, the default); in a GitHub repository of the user's own, and if so the account or organisation, the repository name (default: the toolbox name) and public or private (default: public); or proposed for the Toolboxes section of Pollis, as a pull request to the Pollis toolboxes repository. Do not invent a description: ask, or propose one for approval.
2. **Write the spec** as `toolbox.toml` in the toolbox's folder, `<toolboxes folder>/<name>/` (see *Where the toolbox is saved*), and show it.
3. **Run `build`** with `--out` the toolboxes folder (`--overwrite` only when the user agreed to build again a toolbox built there before). It stops with a clear message on what cannot be packaged: a NOT PORTABLE panel, a panel of the user's own with errors, a gallery or dialog (not a panel), an unknown command, panel or menu, a panel listed twice. Report it, and continue without the entry only if the user agrees.
   With a `[view]`, show the user what the build printed for it: each dependency with the Pollis panels it brings in, the dependencies no panel uses, and the size of the View. Ask which panels to leave out; add them to `exclude` and build again with `--overwrite`.
4. **Finish the README** (`<toolboxes folder>/<name>/README.md`): fill the "What it covers" column, one short line per panel, from the panel's TOML in `<toolboxes folder>/<name>/panels/` (its models and key points), for example "Ordinary, weighted and robust least squares, with diagnostics". Keep the rest. Show it to the user, then run `pack` on the toolbox folder.
5. **Report**: the panels and where they go, anything left out and why, and the full paths of the toolbox's folder and of the `.vsix`; offer to show it in the file manager (`open -R <file>` on macOS, `explorer /select,<file>` on Windows, `xdg-open <folder>` on Linux). Tell the user how to install it: in Pollis, run **Extensions: Install from VSIX...** from the Command Palette and pick the file (students do the same with the file their teacher gives them). The panels appear in the menus at once. A toolbox with a View: Pollis asks once whether to use it; it can also be chosen later in the View menu of the title bar, and once in use it stays until the toolbox is uninstalled or disabled. To change the toolbox later, edit the spec, raise `version`, build again with `--overwrite` and install the new `.vsix` over the old one; to remove it, uninstall it in the Extensions pane.
6. **Publish**, only as the user chose in step 1 (if they chose nowhere, offer the two other ways once, at the end of the report). Both need the GitHub CLI, signed in: check with `gh auth status`; if it is missing or signed out, tell the user to install it from cli.github.com and run `gh auth login`, and stop here. Never push without the user's yes, and never force-push.

   **In the user's own repository.** In the toolbox folder:
   - Write a `.gitignore` with `dist/` and `.DS_Store`; the `.vsix` is not part of the sources, while the spec and the vignette's sources are.
   - `git init -b main`, `git add -A`, `git commit -m "<displayName> <version>"`.
   - `gh repo create <owner>/<repository> --public --source . --push` (or `--private`). If the repository exists already, ask before pushing to it.
   - `gh release create v<version> "dist/<name>-<version>.vsix" --title "<displayName> <version>" --notes "<the description>"`: the release is where others download the `.vsix`.

   Give the user the repository and release links. For a new version later: raise `version`, build and pack again, commit, push, and make a new release. A repository of one's own does not list the toolbox in the Toolboxes section of Pollis' Extensions pane; the next way does.

   **Proposed for the Toolboxes section of Pollis**, as a pull request to https://github.com/Trumpingtons/pollis-toolboxes (read its CONTRIBUTING.md first: one toolbox folder per pull request, version 0.1.0 for a new toolbox, the checks it runs). In the toolboxes folder:
   - `gh repo view Trumpingtons/pollis-toolboxes --json viewerPermission`: if it is `ADMIN`, `MAINTAIN` or `WRITE`, the user maintains it: clone it (`gh repo clone Trumpingtons/pollis-toolboxes`) instead of forking, and the pull request below becomes a commit to main, which publishes the toolbox at once; say so and ask before pushing.
   - Otherwise `gh repo fork Trumpingtons/pollis-toolboxes --clone`, and in the clone `git pull upstream main` to start from its latest state.
   - Copy the toolbox folder into the clone, with only what the build writes, not `dist/`, the spec or the vignette's sources: `package.json`, `README.md`, the icon, `panels/`, `wiki/`, `notebooks/` and `docs/`. Add the toolbox's row to the table in the clone's `README.md`, like the other rows.
   - Run the check the pull request will run, and fix every error before going on: `node scripts/checkToolboxes.ts --validator <this plugin>/scripts/validatePanel.mjs --base upstream/main` (`--base origin/main` in a maintainer's clone).
   - Show the user what will be sent, then commit (`<displayName> <version>`), `git push origin main`, and `gh pr create --repo Trumpingtons/pollis-toolboxes --head <the user's account>:main --title "<displayName> <version>" --body "<filled from .github/pull_request_template.md>"`.

   Give the user the pull request link: the check runs on it at once and a maintainer reviews it; when it is merged, Pollis lists the toolbox within a few minutes. For a change later: raise `version`, copy the folder again into the clone, check, commit, push; an open pull request takes the new commits.

## Rules

- Every panel of the toolbox is an independent copy: its own editor tab, its own wiki and notebook folders, its own saved examples and references. Pollis keeps its own panels unchanged. Say so if the user asks whether the toolbox replaces anything.
- A copy is made from the current Pollis panels; when Pollis improves a panel later, the toolbox keeps the version it was built with until it is built again.
- If a download fails, say so with the message the builder printed. Behind a proxy, recent Node versions use `HTTPS_PROXY` when `NODE_USE_ENV_PROXY=1` is set too.
- Never use DataFrames, never name a university, say Open VSX, never "VS Code Marketplace" (in the README and in what you tell the user).
