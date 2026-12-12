# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

French translation of the BentoBox documentation site (a Minecraft Bukkit plugin framework). The site is built with [Zensical](https://zensical.org) (the successor to Material for MkDocs; it reads the MkDocs-style `mkdocs.yml`) and published via Read the Docs. Almost all content is Markdown under `docs/`; the rest of the repo is the build configuration and a small set of macros that generate tables at build time.

## Common commands

Use the in-repo virtualenv (`.venv/`) or install requirements first:

```bash
pip install -r requirements.txt
zensical serve     # local preview at http://localhost:8000
zensical build     # output to ./site
```

Read the Docs uses Python 3.12 and runs `zensical build` (see `.readthedocs.yml`); `.github/workflows/zensical.yml` runs the same build on every push and PR. `requirements.txt` is kept as the MkDocs fallback (`pip install -r requirements.txt && mkdocs build`); Zensical does not support the `git-revision-date-localized` plugin, so the "last updated" line is not shown. There are no tests or linters.

## Architecture

- **`mkdocs.yml`** — site definition: navigation tree (in French), Material theme config, enabled markdown extensions, and the `macros` plugin that loads `main.py`. The `nav:` section is the source of truth for site structure; new pages must be added there to appear.
- **`main.py`** — `mkdocs-macros-plugin` entry point. Defines `define_env(env)` and registers Jinja macros that pages call inline (e.g. `{{ translations(...) }}`, `{{ addon_description(...) }}`, `{{ placeholders_bundle(...) }}`, `{{ placeholders_source(...) }}`, `{{ flags_bundle(...) }}`, `{{ flags_source(...) }}`). These macros generate Markdown tables at build time by reading the CSVs in `data/`.
- **`docs/stylesheets/`** — Custom CSS loaded via `extra_css` in `mkdocs.yml`
  - `bentobox-theme.css` — Blueprint palette override for the Material slate scheme (navy/cyan; Space Grotesk + Inter Tight + JetBrains Mono). Also defines all `.bb-*` layout classes used exclusively by `docs/index.md`.
  - `icons-minecraft-0.5.css` — Minecraft block/entity icon sprites
- **`data/`** — source data for the macros: `flags.csv`, `placeholders.csv`, `permissions.csv`, and `minecraft-block-and-entity.json` (used by `icon_css()` to map a block/entity name to a CSS class for the Minecraft icon sprite sheet referenced in `docs/stylesheets/icons-minecraft-0.5.css`).

## Homepage (docs/index.md)

`index.md` is structurally different from all other pages. It uses `hide: [navigation, toc]` frontmatter and its body is a single raw HTML block (no Markdown) built from `.bb-*` CSS classes defined in `bentobox-theme.css`. Do not add Markdown content or macros directly inside the `.bb-homepage` wrapper — use plain HTML.
- **`docs/`** — French Markdown content, organised by section: `BentoBox/` (core docs), `gamemodes/`, `addons/`, `Tutorials/`, plus top-level `index.md`, `FAQ.md`, `Glossary.md`.

## Translation notes

- This repo is the French (`fr`) variant — `theme.language: fr` and `plugins.search.lang: fr` in `mkdocs.yml`. UI strings, nav labels, and page content should all be in French; code identifiers, macro names, CSV column keys, and file paths stay in English.
- The upstream English docs live at https://github.com/BentoBoxWorld/docs. When syncing new content from upstream, translate the prose but keep macro calls, front matter, links, and file names identical so cross-references and the macro system keep working.

## French style guide (tone and terminology)

The goal is French that sounds like it was written by a French-speaking Minecraft player — relaxed, direct and fun, the kind of docs a streamer is happy to show on screen. Never a translated manual, never administrative French.

**Register**

- **Tutoiement everywhere** (decided with the project owner): *tu / ton / ta / tes*, imperatives in the *tu* form (*Tape*, *Ouvre*, *Invite-les*). This includes admin and developer pages — the audience is a gaming community. Never *vous* (except plural "you all" where it is genuinely plural).
- **Player-facing pages** (Player Guide, game modes, FAQ, player sections of addons): casual and punchy — *c'est tout*, *et voilà*, *direct*, *un truc*, *tes potes* are fine. Keep it friendly, not vulgar; no verlan or heavy slang.
- **Admin / developer pages** (install, config, permissions, API): still *tu*, but plain and precise — clear instructions, no jokes in the middle of technical steps.
- Command tables: column header *Ce qu'elle fait*, entries as short infinitive or 3rd-person phrases (*Donner un nom à ton île*, *Te téléporte sur ton île*).

**Terminology** (match the in-game BentoBox `fr` locale and what French Minecraft players say)

- Island = *île*; home = *maison* (as in-game); spawn = *spawn*; warp = *warp*; coop = *coop*; addon = *add-on*; owner = *propriétaire*; team = *équipe*; rank = *rang*; flag = *flag* (or *paramètre de protection* when explaining).
- Use official French Minecraft names for blocks/items/mobs (*pancarte*, *coffre*, *perle de l'Ender*, *noyé*).
- Item = *objet*, never *article*. The End (the dimension) = *l'End*, as in the French game — but keep `The End` when it is a name (e.g. an AOneBlock phase).
- Getting stored items back = *récupérer* (not *réclamer*); items the addon keeps for the player = *gardés de côté*. *Réclamer* stays only for ChunkBlock's chunk claiming, where it is the established term.
- When quoting an in-game message, quote the addon's `fr.yml` text verbatim. The in-game locales use *tu* too (decided 2026-12-11), so docs and game read the same.

**Typography** (from native-speaker review of the addon locales)

- Space before `:` `;` `?` `!` and inside `« »` — *Remarque :*, *Défaut :*, *Tu veux contribuer ?*. Applies to prose, bold labels and admonition titles; never inside code spans, code blocks, YAML keys or URLs.
- Elide before *addon* / *add-on*: *l'addon*, *de l'addon*, *d'addon*, *cet addon* — never *le addon*, *du addon*, *ce addon*.

**Avoid translationese (calques)**

- *Cette page couvre…* (→ *Ici, tu trouves…*), *C'est tout. Tout le reste est optionnel.* (→ *Et voilà. Le reste, c'est comme tu veux.*), *Veuillez…*, *Notez que…*, stacked *permet de…*, *en tant que*, passive voice copied from English, *Ce qu'il fait est…*.
- Rewrite the sentence the way a French writer would say it; don't keep English word order.
- Intros: short and punchy, matching the mode's mood — upbeat for SkyBlock/OneBlock, darker and quieter for dark modes.

**French-only content — keep it when syncing from upstream:** the *Streams et vidéos* section (`{ #streaming }`) at the end of `docs/BentoBox/Player-Guide.md` and the STREAMERS card on `docs/index.md`.

**Never change** heading anchors (`{ #player-guide }`), macro calls, links, code spans, code blocks, commands, permissions, placeholders, file names, or the text of headings that have no explicit `{ #id }` (other pages may link to their auto-generated anchors). Never add, drop or change facts.

## Dependency Source Lookup

When you need to inspect source code for a dependency (e.g., BentoBox, addons):

1. **Check local Maven repo first**: `~/.m2/repository/` — sources jars are named `*-sources.jar`
2. **Check the workspace**: Look for sibling directories or Git submodules that may contain the dependency as a local project (e.g., `../bentoBox`, `../addon-*`)
3. **Check Maven local cache for already-extracted sources** before downloading anything
4. Only download a jar or fetch from the internet if the above steps yield nothing useful

Prefer reading `.java` source files directly from a local Git clone over decompiling or extracting a jar.

In general, the latest version of BentoBox should be targeted.

## Project Layout

Related projects are checked out as siblings under `~/git/`:

**Core:**
- `bentobox/` — core BentoBox framework

**Game modes:**
- `addon-acidisland/` — AcidIsland game mode
- `addon-bskyblock/` — BSkyBlock game mode
- `Boxed/` — Boxed game mode (expandable box area)
- `CaveBlock/` — CaveBlock game mode
- `OneBlock/` — AOneBlock game mode
- `SkyGrid/` — SkyGrid game mode
- `RaftMode/` — Raft survival game mode
- `StrangerRealms/` — StrangerRealms game mode
- `Brix/` — plot game mode
- `parkour/` — Parkour game mode
- `poseidon/` — Poseidon game mode
- `gg/` — gg game mode

**Addons:**
- `addon-level/` — island level calculation
- `addon-challenges/` — challenges system
- `addon-welcomewarpsigns/` — warp signs
- `addon-limits/` — block/entity limits
- `addon-invSwitcher/` / `invSwitcher/` — inventory switcher
- `addon-biomes/` / `Biomes/` — biomes management
- `Bank/` — island bank
- `Border/` — world border for islands
- `Chat/` — island chat
- `CheckMeOut/` — island submission/voting
- `ControlPanel/` — game mode control panel
- `Converter/` — ASkyBlock to BSkyBlock converter
- `DimensionalTrees/` — dimension-specific trees
- `discordwebhook/` — Discord integration
- `Downloads/` — BentoBox downloads site
- `DragonFights/` — per-island ender dragon fights
- `ExtraMobs/` — additional mob spawning rules
- `FarmersDance/` — twerking crop growth
- `GravityFlux/` — gravity addon
- `Greenhouses-addon/` — greenhouse biomes
- `IslandFly/` — island flight permission
- `IslandRankup/` — island rankup system
- `Likes/` — island likes/dislikes
- `Limits/` — block/entity limits
- `lost-sheep/` — lost sheep adventure
- `MagicCobblestoneGenerator/` — custom cobblestone generator
- `PortalStart/` — portal-based island start
- `pp/` — pp addon
- `Regionerator/` — region management
- `Residence/` — residence addon
- `TopBlock/` — top ten for OneBlock
- `TwerkingForTrees/` — twerking tree growth
- `Upgrades/` — island upgrades (Vault)
- `Visit/` — island visiting
- `weblink/` — web link addon
- `CrowdBound/` — CrowdBound addon

**Data packs:**
- `BoxedDataPack/` — advancement datapack for Boxed

**Documentation & tools:**
- `docs/` — main documentation site
- `docs-chinese/` — Chinese documentation
- `docs-french/` — French documentation
- `BentoBoxWorld.github.io/` — GitHub Pages site
- `website/` — website
- `translation-tool/` — translation tool

Check these for source before any network fetch.

## Key Dependencies (source locations)

- `world.bentobox:bentobox` → `~/git/bentobox/src/`
