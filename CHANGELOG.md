# Changelog

All notable changes to Kerbal Science Overhaul. Each entry matches the notes of the corresponding [GitHub release](https://github.com/Rjoande/KerbalScienceOverhaul/releases).

## v1.3.3

### Changed
- The original science texts for GEP and Deep Space Stories are now licensed under CC BY-SA 4.0; the plugin and functional configs stay MIT.

### Fixed
- The core, CrowdSourced Science and JNSQ texts were wrongly labelled MIT: they are now CC BY-NC-SA 4.0, like the mods they come from, and credit their authors.
- Stock results repeated in the CrowdSourced Science and JNSQ packs now use the game's own translated texts.
- Some results showed a localization code instead of their text: GEP photometers (Bluedog, Tantares), the "Val on Vall" jokes and 12 CrowdSourced Science lines in English.

### Removed
- HabTech 2 support is temporarily disabled for licensing reasons: its experiments go back to their own texts and are no longer merged with those of other mods.

## v1.3.2

- **GEP "two suns" results (Bluedog atmosphere and solar observatory experiments):** the two texts about choosing between two suns were keyed to every body in high orbit, so they also showed around Kerbin in games without GEP. They now apply only in orbit around the bodies of the Grannus system, as a fallback below each body's own texts.

- **Bluedog microwave spectrometer (JNSQ pack):** the nine "microwave oven" jokes are now regular `default` results instead of a low-orbit-only group that the plugin showed too often.

- **Bug fix: dead result keys.** Eleven results never matched because of a wrong letter case or a missing `In` in the key, so the game never showed them. They now apply as intended:
  - stock barometer in low and high Kerbin orbit;
  - Bluedog: Eve trapped radiation, Gilly ion/electron, Eeloo Geiger counter, Hale dust (Outer Planets Mods);
  - CrowdSourced Science: Eeloo high orbit (3), Laythe shores Materials Bay, Ike lowlands Mystery Goo.

- **Generic Bluedog texts that named Kerbol:** three `default` results (solar observatory, cosmic rays, solar wind) can show around any body, so in other star systems (e.g. Grannus Expansion Pack) they named the wrong star. They now say "the sun" or "the local star" (en-us and it-it).

## v1.3.1

- **Bluedog results for JNSQ biomes (core):** the `Bluedog_DB/JNSQbiomes` folder now loads only when JNSQ is installed. 13 keys that had escaped the JNSQ re-keying are converted, and two misspelled keys now match their biomes.

- **Cleanup, `bd_XRayDiffract`:** six Moho keys inherited from Bluedog's file used pre-1.0 biome names that no longer exist. Five repeated texts already keyed to the current biomes and are removed; the sixth (`HighlandCraters`) now shows in Minor Craters.

- **Stock results:** the two situation-only `InSpace*` entries (Mystery Goo, Materials Bay) formed a one-text group that the plugin showed far too often in orbit. The Goo text is a `default` now; the Materials Bay radiation text moved to Jool and solar orbit (`JoolInSpace*`, `SunInSpace*`), where it fits.

## v1.3.0

- **New plugin, KSOScienceResults (core):** stock KSP picks a result text by pooling every key contained in the subject and drawing one at random, so the generic `Srf*` / `InSpace*` entries (dozens per experiment) drowned the two or three texts written for each biome: in practice biome results were almost never shown. The core now ships a small Harmony plugin that makes the most specific keys win (biome > body/situation > situation > `default`), uses all `default` entries instead of only the first, and lets less specific texts through now and then: `fallbackChance` (default 0.2) is the chance of stepping down one group at a time, and `fallbackWeight` raises it for groups holding only one or two texts, so a lone biome text does not repeat itself. Settings in `Plugins/KSOScienceResults.txt`, reloaded on the fly and invisible to the ModuleManager cache. **New dependency: HarmonyKSP** (`Harmony2` on CKAN). The result packages keep working with the stock selection when the core is absent.

- **Generic results are `default` again:** the generic CrowdSourced Science and Bluedog texts that earlier versions spread over `Srf*`, `Flying*` and `InSpace*` keys (often the same block three times) are back to plain `default` entries, which the new plugin can draw from. 338 duplicate lines removed; localization tags are unchanged. Without the plugin KSP shows only the first `default` of each experiment, but biome results are no longer outnumbered.

- **Bug fix:** two `bd_pegasus` generic results shared one localization tag, so one of them never appeared (en-us and it-it).

## v1.2.1

- **Launch pad flame deflector:** Kerbal Konstructs launch pads with pad smoke (e.g. the Tundra Space Center pads) tag their flame deflector as `LaunchpadFX`, and stock KSP turns it into a separate "biome" with a raw, untranslated name. All launch pad results now apply there as well, and the biome is shown as "Launch Pad (Flame Deflector)", localized in Italian and Simplified Chinese. Subjects already in your save keep their old title.

- **Bug fix: misspelled biome keys.** 88 results keyed to `KreenwichSea` and one keyed to `ICeCaps` never matched, so the game showed generic results instead. They now use the correct `KrenwichSea` and `IceCaps` keys.

- **Italian localization fixes:** "CKS" corrected to "CSK" in 54 CrowdSourced Science results, plus a typo in the Tantares ultraviolet camera title.

- **Cleanup:** two `tantares_sp_laser_reflector - Copia.cfg` files renamed to drop the space and the copy suffix.

- **CKAN-ready:** every GameData folder now ships its own `LICENSE.txt`, and the core includes a KSP-AVC `.version` file (KSP 1.12.x). Once indexed, the mod will be available on CKAN as five modules: the core plus the optional CrowdSourced Science, JNSQ, GEP and Deep Space Stories packs.

## v1.2.0

- **Simplified Chinese (zh-cn) localization for CrowdSourced Science:** full coverage of all 4,467 CSS results, contributed by Aebestach.

- **Bug fix:** 16 duplicate keys in `en-us` caused KSP to silently discard one entry per conflict. All affected keys have been corrected.

- **Aebestach contributions patch:** 502 new science results authored by Aebestach, covering bodies and situations absent from CSS, plus experiments CSS never addressed: all 34 Breaking Ground ROC types, deployed science instruments, asteroidSample, cometSample (all period classes), and infraredTelescope. Available in both en-us and zh-cn.

## v1.1.0

Added 65 new science results for the Deep Space Stories pack, inspired by Andy Weir's *Project Hail Mary*.

The full storyline is best experienced with Bluedog Design Bureau and the Grannus Expansion Pack, though stock experiments and Kerbol system will still include selected entries.

## v1.0.1

Small fix for 2 misspelled keys for `bd_camera` on Mun.

## v1.0.0

Initial public release of **Kerbal Science Overhaul Project (KSO)**.

### Highlights

- Full rewrite and expansion of science results, based on CSS-style narrative consistency
- Unified experiment framework across multiple mods (Bluedog, Tantares, SSPX, etc.)
- Biome remapping system aligned with JNSQ bodies and custom taxonomy
- Standardized situation/biome masks and experiment logic
- Modular patch architecture (ScienceRefactor + compatibility layers)

### Content

- Thousands of new and adapted science results
- Consistent tone blending scientific plausibility and Kerbal humor
- Coverage for stock + modded experiments across multiple celestial bodies

### Technical

- Clean localization structure (EN-ready, IT-ready)
- Conflict-safe design with fallback logic
- Scalable JSON-driven generation pipeline

### Notes

- Designed for JNSQ-scale systems and multi-mod environments
- Safe to install or remove mid-career (see README for caveats)
