![Kerbal Science Overhaul](https://rjoande.github.io/headers/kso.jpg)

[![CKAN](https://img.shields.io/badge/CKAN-indexed-3fa34d?labelColor=1b2130)](https://github.com/KSP-CKAN/CKAN-meta/tree/master/KerbalScienceOverhaul)
[![Version](https://img.shields.io/github/v/release/Rjoande/KerbalScienceOverhaul?include_prereleases&label=version&labelColor=1b2130&color=f2a541)](https://github.com/Rjoande/KerbalScienceOverhaul/releases)

Refactored, localized, and AI-assisted science content for Kerbal Space Program

## Overview

Science experiment results are a central element of Kerbal Space Program’s sense of discovery and immersion. However, the stock game provides only a limited number of results, which quickly become repetitive during long playthroughs.

The well-known **CrowdSourced Science (CSS)** mod significantly expands this aspect of the game by adding thousands of additional experiment results. However, CSS has two structural limitations:

* it does **not support localization**
* it is **intrinsically tied to the stock planetary system**

At the same time, major planet packs such as **JNSQ** add many celestial bodies and biomes without providing corresponding science results. **Grannus Expansion Pack (GEP)** includes some science results, but coverage is only partial.

**Kerbal Science Overhaul (KSO)** was created to fill these gaps while also improving the compatibility and accessibility of several popular science-adding mods.

## Project Scope

| Category | Value |
|--------|--------|
| Generated science results | 21,701 |
| Results for Stock / JNSQ | 16,462 |
| Results for GEP | 5,239 |
| Experiments covered (generation) | 63 |
| Experiments covered (refactoring) | 79 |
| Celestial bodies covered | 48 |
| Biomes covered | 174 |
| Supported science mods | 7 |
| Mod components | 5 |

These figures include HabTech 2, whose support is temporarily disabled (see [Supported Mods](#supported-mods)).

---

## What This Mod Does

Kerbal Science Overhaul operates on multiple levels.

The project is divided into two main components:

1. **ScienceRefactor** – structural improvements and compatibility fixes
2. **Expanded Science Results** – large-scale additions of new experiment results

---

# ScienceRefactor

The **ScienceRefactor** component standardizes and improves science results from stock KSP and several popular mods.

This component can be installed independently and provides the following improvements:

## 1. Refactoring and Wildcard Support

Some experiments—especially stock experiments—use rigid situation definitions that override results added by other mods.

ScienceRefactor introduces the use of **ModuleManager wildcard conditions (`*`)**, allowing different science result packages to coexist without overriding each other.

Additionally, KSP itself reads only a single `default` result per experiment: any additional default entries are ignored by the game. Up to v1.2.1 ScienceRefactor worked around this by turning the extra defaults into generic situation keys such as `InSpace*` and `Srf*`, which kept them accessible but also let them outnumber the biome-specific texts. Since v1.3.0 they are plain `default` entries again, and the plugin described below draws among all of them.

## 1b. Specificity-first result selection (plugin)

Stock KSP picks a result text by throwing **every** key contained in the subject into one pool and drawing one at random. A generic key such as `Srf*` is contained in every surface subject, so a few dozen generic texts easily outnumber the two or three texts written for a specific biome, and biome results are rarely seen.

ScienceRefactor ships a small plugin, **KSOScienceResults** (requires [HarmonyKSP](https://github.com/KSPModdingLibs/HarmonyKSP)), that patches the selection so that the most specific keys win: biome over body and situation, body and situation over situation alone, anything over `default`. All `default` entries of an experiment are used as a last resort instead of only the first one. Variety inside a group is preserved.

Settings are in `GameData/001_KSO_ScienceRefactor/Plugins/KSOScienceResults.txt`. It is a plain text file on purpose: editing it never makes ModuleManager rebuild its cache, and the plugin reloads it as soon as it changes, even while the game is running:

* `enabled` – set to `false` to restore the stock behavior
* `fallbackChance` (0–1, default `0.2`) – minimum chance of stepping down to the next, less specific group, rolled again at every step. `0.2` gives roughly 80% biome texts, 16% body/situation texts, 3% situation texts, so generic results still show up now and then
* `fallbackWeight` (default `1`) – makes small groups give way more often, so a biome with a single text does not repeat it four times out of five: a group of *n* texts is left with chance *k / (n + k)* when that is higher than `fallbackChance` (1 text: 50%, 2 texts: 33%, 4 or more: `fallbackChance`). `0` disables it
* set both to `0` to always show the most specific group only
* `debugLog` – logs every selection to `KSP.log`

For troubleshooting, `GameData/001_KSO_ScienceRefactor/debug/KSO_ResultsTest.cfg.txt` is a disabled test patch: renamed to `.cfg`, it replaces every crew report result with labelled placeholders, one set per specificity level, so that `debugLog` shows exactly which group is drawn. Rename it back when done.

The plugin only changes which text is shown; science values, subjects and saves are untouched. Without the core (or without Harmony) the result packages still work with the stock selection; in that case KSP shows only the first `default` of each experiment whenever no more specific result matches.

Several minor patch errors in original mod configurations have also been corrected where they prevented results from appearing.

---

## 2. Localization

Many science-adding mods do not support localization.

ScienceRefactor adds **full localization support** to experiment results where this was not originally implemented.

---

## 3. Experiment Compatibility

Different mods sometimes introduce experiments that are conceptually similar but technically separate—for example, multiple types of **camera experiments** provided by different part packs.

This can lead to redundancy and clutter, especially when using tools such as **[x] Science!**.

ScienceRefactor resolves these conflicts through a **hierarchical patch system**, merging conceptually similar experiments into unified experiment definitions where appropriate.

---

# AI-Generated Science Results

The second major component of Kerbal Science Overhaul adds a large collection of newly generated science results.

This includes **over 21,000 new science results** covering most combinations of:

* celestial body
* biome
* experiment
* situation

for:

* **JNSQ**
* **Grannus Expansion Pack**
* stock experiments
* experiments added by supported mods

In addition to covering new planetary systems, these results also fill several gaps left by existing science packs such as CSS.

The generation of this dataset required several months of iterative work to:

* organize the reference material used by the model
* define generation constraints and stylistic guidelines
* develop reliable prompts
* balance creative freedom with strict procedural limits

All generated results were subsequently reviewed before integration (a small number of stray hyphens may still exist.)

## Deep Space Stories (Optional)

Kerbal Science Overhaul also includes a small collection titled **Deep Space Stories**, containing approximately **300 science results** inspired by classic science fiction.

These entries adopt a slightly more cinematic tone and occasionally evoke situations reminiscent of works such as *2001: A Space Odyssey* or *The Martian*.

They were generated using a separate set of stylistic instructions distinct from the main dataset and are intended as a small creative addition alongside the standard science results.

---

# AI Generation Methodology

Science results were generated using **GPT-5.2 Plus** (or higher) within a controlled project environment.

The generation process relied on a **closed project context**, meaning the model operated only on project-specific files rather than external retrieval or memory systems.

The system included:

* **Core instructions** defining global stylistic and procedural rules
* **Project instructions** describing experiment-specific behavior
* **Reference datasets**, including:

  * body definitions
  * biome information
  * experiment masks
  * science definitions from supported mods
  * project glossary

Prompts were applied using a structured workflow:

* each **experiment** was generated in a dedicated chat
* each prompt targeted **1–5 celestial bodies** depending on biome complexity
* results were then generated and manually reviewed before integration

The project repository keeps the instructions, prompt templates and datasets of this process for reference only: do not use them to write new results. They asked the model to adapt texts from other mods, so some JNSQ results do (see [License](#license)). Those texts have been removed from the datasets, which now only list the keys they covered.

---

# Installation

### CKAN

Kerbal Science Overhaul is available on [CKAN](https://github.com/KSP-CKAN/CKAN) as separate modules, so you can install only what you need:

| CKAN module | Folder |
|--------|--------|
| `KerbalScienceOverhaul` (ScienceRefactor) | `001_KSO_ScienceRefactor` |
| `KerbalScienceOverhaul-CrowdSourcedScience` | `KSO_CrowdSourcedScience` |
| `KerbalScienceOverhaul-JNSQ` | `KSO_JNSQ` |
| `KerbalScienceOverhaul-GEP` | `KSO_GEP` |
| `KerbalScienceOverhaul-DeepSpaceStories` | `KSO_DeepSpaceStories` |

All modules require **ModuleManager**; the core (ScienceRefactor) also requires **Harmony** (`Harmony2` on CKAN). The result packages recommend ScienceRefactor, `KerbalScienceOverhaul-JNSQ` also recommends **JNSQ** (you can untick it to keep only the generic results for stock planets), and the localized CrowdSourced Science module replaces (and conflicts with) the original `CrowdSourcedScience`.

### Manual installation

Install the mod components into your **GameData** directory.

### ScienceRefactor

Place the folder:

```
001_KSO_ScienceRefactor
```

into:

```
Kerbal Space Program/GameData
```

This component can be installed independently. It requires **ModuleManager** and **HarmonyKSP** (`GameData/000_Harmony`).

---

### Localized CrowdSourced Science

Kerbal Science Overhaul includes a **localized and revised version of CrowdSourced Science**.

To install it:

1. Remove any existing **CrowdSourcedScience** installation from `GameData`
2. Copy the **KSO_CrowdSourcedScience** folder from the KSO release into `GameData`

Do **not merge or overwrite** existing installations, as the internal structure differs.

> **Note:** If you need to maintain compatibility with mods that depend on `:NEEDS[CrowdSourcedScience]`, you can keep the original `CrowdSourcedScience` folder and skip `KSO_CrowdSourcedScience`. KSO will still function, but localization support for CSS results will not be available.

---

### Planet Pack Results

Install the appropriate science result packages depending on your planet packs:

```
KSO_JNSQ
KSO_GEP
```

Notably, **KSO_JNSQ also contains many generic results for stock planets**, meaning it can benefit players even if they are not using JNSQ.

**JNSQ-Reborn** works as is. It gives its bodies internal names such as `JNSQKerbin` and `JNSQMun`, but science results are matched anywhere in the subject name, so the JNSQ results from `KSO_JNSQ` and `KSO_CrowdSourcedScience` still apply without any renaming patch.

---

### Updating

When updating Kerbal Science Overhaul:

1. Remove the following folders from `GameData`:

```
001_KSO_ScienceRefactor
KSO_CrowdSourcedScience
KSO_DeepSpaceStories
KSO_GEP
KSO_JNSQ
```

2. Install the new versions from the release archive.

---

## Uninstallation

Kerbal Science Overhaul can be safely removed from an existing save. If you wish to continue using CrowdSourced Science after removing KSO, reinstall the original CSS package separately.

Uninstalling the mod **will not remove any science points already earned**, as science values are stored directly in the save file.

However, depending on the combination of mods installed, the following effects may occur after removal:

* Some experiments that were unified by **ScienceRefactor** may reappear as separate experiments and may appear as **not yet performed**.
* In the **R&D Archives**, experiment entries that were originally localized by KSO may display their raw localization keys (for example `#JNSQ_Science_...`).

These effects do not affect gameplay and do not corrupt the save.

### Optional fixes

If desired, the second issue can be resolved by:

* reinstalling **only the localization files** from KSO, or
* manually editing the affected entries in the save file (advanced users).

---

# Supported Mods

The following mods are affected by the **ScienceRefactor compatibility logic** and are also included in the **AI-generated science result datasets** provided in `JNSQ_Science` and `GEP_Science`.

ScienceRefactor may adjust experiment definitions, add wildcard compatibility, and unify conceptually similar experiments introduced by these mods.

Additionally, Kerbal Science Overhaul generates new science results for the experiments introduced by these mods when used with supported planetary systems.

Supported mods include:

* [Bluedog Design Bureau](https://github.com/CobaltWolf/Bluedog-Design-Bureau)
* [Far Future Technologies](https://github.com/post-kerbin-mining-corporation/FarFutureTechnologies)
* [HabTech 2](https://github.com/benjee10/HabTech2) – **temporarily disabled since v1.3.3** for licensing reasons: its experiments keep their own texts and are not merged with those of other mods
* [Station Parts Expansion Redux (SSPX)](https://github.com/post-kerbin-mining-corporation/StationPartsExpansionRedux)
* [Tantares](https://github.com/Tantares/Tantares) & [Tantares-SP](https://github.com/Tantares/TantaresSP)
* [Universal Storage 2](https://github.com/linuxgurugamer/universal-storage-2)

### CrowdSourced Science Integration

CrowdSourced Science (CSS) is **not treated as an external dependency**.

Kerbal Science Overhaul includes a **localized and internally revised version of CSS** distributed under the `KSO_CrowdSourcedScience` folder, which should replace the original `CrowdSourcedScience` installation.

For this reason, the original CSS package should **not be installed alongside KSO**. The version included with Kerbal Science Overhaul is already integrated into the refactored science result system.

---

# Contributing

Localization contributions are welcome. See the [provided documentation](https://github.com/Rjoande/KerbalScienceOverhaul/blob/main/translation/TRANSLATION.md) for information on contributing with translations or language dictionaries.

Kerbal Science Overhaul is a large data-driven project, and there are several other areas where community contributions can be particularly helpful, including:

- improving or expanding science results
- correcting grammar or localization issues
- reporting missing or incorrect experiment situations
- adding support for additional science mods
- expanding coverage for additional planet packs

Because the project relies on a specific workflow and dataset structure, contributors are encouraged to open an Issue or contact the author before preparing large pull requests.

This helps ensure that new contributions remain consistent with the project's structure and style guidelines.

---

# Sending logs and screenshots

If a bug is hard to describe, files help more than words. Zip them and upload the archive here — no account needed:

**https://www.dropbox.com/request/3yix5g4b6kxagxwebn10**

Name the zip `KerbalScienceOverhaul_<issue number or forum nick>.zip` (for example `KerbalScienceOverhaul_issue12.zip`) and mention it in your issue or forum post. Use the same name for all KSO packages (core, CrowdSourced Science, JNSQ, GEP, Deep Space Stories).

Useful files, in order of importance:

- screenshots of the result window showing the wrong or missing text (F1, saved in `Screenshots/`);
- `KSP.log`, in the KSP folder. If the problem is *which* text shows up, first set `debugLog = true` in `GameData/001_KSO_ScienceRefactor/Plugins/KSOScienceResults.txt` (no restart needed): the log then gets one `[KSOScienceResults]` line per result, with the experiment, the situation and the result key that was picked;
- `GameData/001_KSO_ScienceRefactor/Plugins/KSOScienceResults.txt`, if you changed its settings;
- `GameData/ModuleManager.ConfigCache`, which shows the result texts as they end up after all patches;
- `Player.log`:
  - Windows: `%USERPROFILE%\AppData\LocalLow\Squad\Kerbal Space Program\Player.log`
  - Linux: `~/.config/unity3d/Squad/Kerbal Space Program/Player.log`
  - macOS: `~/Library/Logs/Unity/Player.log`
- the save (`saves/<name>/persistent.sfs`), if the problem is about reports already stored in your game.

Please reproduce the problem in a fresh game session first, then quit KSP before zipping, so the logs are complete.

**Privacy.** Logs contain the paths of your KSP install, which on Windows usually include your user name. Edit them out if you prefer; it does not affect the diagnosis. Dropbox asks for a name and an email before uploading: a nickname is fine. Files are deleted once the issue is closed.

---

# License

Kerbal Science Overhaul contains material under different licenses. Each folder in `GameData` has a `LICENSE.txt` with the details and the full license texts.

| Material | License | Author |
|--------|--------|--------|
| Plugin and functional configs | MIT | Rjoande |
| `KSO_CrowdSourcedScience` | CC BY-NC-SA 4.0 | codepants, DuoDex, Olympic1; adapted by Rjoande; additional results by Aebestach |
| Science texts in the core | CC BY-NC-SA 4.0 | CobaltWolf (Bluedog Design Bureau), Beale (Tantares); adapted by Rjoande |
| Universal Storage II texts in the core | MIT | DMagic, Paul Kingtiger, Simon Hinton; adapted by Rjoande |
| `KSO_JNSQ` | CC BY-NC-SA 4.0 | Rjoande, with some texts adapted from CrowdSourced Science, Bluedog Design Bureau and Station Parts Expansion Redux |
| `KSO_GEP`, `KSO_DeepSpaceStories` | CC BY-SA 4.0 | Rjoande |

Releases up to v1.3.2 labelled everything as MIT. That was a mistake for the texts from CrowdSourced Science, Bluedog Design Bureau and Tantares, which are CC BY-NC-SA 4.0.

Kerbal Space Program, the Kerbals and all related characters, names, marks and settings belong to their respective owners. They appear here as fan content and are not covered by this license. This project is not affiliated with or endorsed by the owners of Kerbal Space Program.

---

# Acknowledgements

Kerbal Science Overhaul builds upon the work of many mod authors in the Kerbal Space Program community:

* **codepants** (creator), **DuoDex** (previous maintainer) and **Olympic1** (current maintainer) of [Crowd Sourced Science](https://github.com/DuoDex/CrowdSourcedScience), and everyone who contributed to it. `KSO_CrowdSourcedScience` is based on CSS v6.1.
* **CobaltWolf** and the contributors of [Bluedog Design Bureau](https://github.com/CobaltWolf/Bluedog-Design-Bureau).
* **Beale**, author of [Tantares](https://github.com/Tantares/Tantares) and TantaresSP.
* The authors of Universal Storage II, Station Parts Expansion Redux and Far Future Technologies.
* **Aebestach**, for the Simplified Chinese translation and the additional results.
