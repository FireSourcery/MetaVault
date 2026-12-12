# MetaVault

A starter for a modular Obsidian vault: the files a new vault begins with, and [Meta](https://github.com/FireSourcery/Vault-Meta), the shared core, as a submodule.

**What a modular vault is, and why it's built this way: [Modular brain](https://firesourcery.github.io/MetaVault/).**

| To | Run in the vault folder |
|---|---|
| Start a vault | `git clone --recurse-submodules https://github.com/FireSourcery/MetaVault.git MyVault` |
| Fetch Meta, if the clone left `Meta/` empty | `git submodule update --init` |
| Install the Obsidian plugins | `python -I Meta/vault-plugin/scripts/plugin_manifest.py install .` |
| Turn on Claude's vault plugin | `claude plugin marketplace add ./Meta --scope local` |
| Make the history yours | `git remote remove origin`, then add your own remote |
| Update Meta | `git submodule update --remote Meta`, then commit |

## What's here
| Path | What it is |
|---|---|
| `CLAUDE.md` | The vault's guide for Claude. It imports Meta's shared rules; add your own folders, modules and rules below the import |
| `Meta/` | The core: rules, templates, classes, Bases and the vault plugin. A submodule, updated from its own repository |
| `.obsidian/` | Obsidian's settings a new vault starts with: each plugin's settings, no plugin code. Yours to change |
| `obsidian-plugins.json` | The community plugins turned on in `.obsidian/`, each with its version and GitHub repo |
| `.claude/settings.json` | Turns on the vault plugin. This machine's paths go in `.claude/settings.local.json`, which git ignores |
| `index.html`, `.nojekyll` | The article on the design, which GitHub Pages publishes as this repository's site. Your vault doesn't need them: delete them once read |

## Start a vault
1. Clone MetaVault with its submodule, under the name you want for your vault:
   ```
   git clone --recurse-submodules https://github.com/FireSourcery/MetaVault.git MyVault
   ```
   Cloned without `--recurse-submodules`, `Meta/` is an empty folder. Fetch it, at the commit MetaVault records, from inside the vault folder:
   ```
   git submodule update --init
   ```
2. Open the folder as a vault in Obsidian.
3. Install the community plugins that `obsidian-plugins.json` lists, each at its recorded version. It needs Python 3; Obsidian works without the plugins, minus what they add.
   ```
   python -I Meta/vault-plugin/scripts/plugin_manifest.py install .
   ```
4. Register Meta as this machine's plugin marketplace. `.claude/settings.json` already turns the vault plugin on, so Claude Code installs it once the marketplace is known:
   ```
   claude plugin marketplace add ./Meta --scope local
   ```
5. Make the history yours. The clone starts with MetaVault's commits; point it at your own remote, or start a fresh history:
   ```
   git remote remove origin
   git remote add origin <your repository>
   ```

## Update Meta
```
git submodule update --remote Meta
git commit -am "Update Meta"
```
The first command checks out Meta's newest commit, and the commit records it, so each commit of your vault names the Meta it was made with. After a clone, Meta isn't on a branch. That matters only if you change Meta itself: run `git -C Meta switch main` first.

How a modular vault works, and how to add modules: Meta's [README](https://github.com/FireSourcery/Vault-Meta) and its `Docs/Modular Vault/`.
