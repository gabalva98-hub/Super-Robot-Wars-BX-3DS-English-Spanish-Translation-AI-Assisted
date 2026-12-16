# Super Robot Wars BX — English & Latin American Spanish Fan Translation

[Release 0.9.0-DLC4](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted/releases/tag/0.9.0-DLC4) · [All project updates](https://github.com/gabalva98-hub/My-projects-status)

[Download SRWBX_0.9.0_DLC4_TEST.zip](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted/releases/download/0.9.0-DLC4/SRWBX_0.9.0_DLC4_TEST.zip)

DLC4 accepts variations in decrypted metadata, verifies internal resources and fixes the Spanish battle delta from the DLC3 test. Use the complete Japanese DLC with all 62 contents.

**English** | [Español (Latinoamérica)](README_ES.md)

An unofficial, free fan translation of **Super Robot Wars BX** for Nintendo 3DS, presented by **Gyasuke**.

**IMPORTANT — Browser compatibility:** The HTML patcher may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

**Version:** 0.9.0  
**Release:** 0.9.0-DLC4 · Updated patcher with experimental DLC support  
**Supported edition:** Original Japanese Nintendo 3DS release  
**Game translation:** English or Latin American Spanish (story and battle dialogue)  
**In-game interface:** English in both editions  
**Patcher interface:** English or Spanish, independent of the game language.

One offline HTML patcher provides English and Latin American Spanish editions. Both use the English in-game interface. The patcher interface has its own language selector. The ZIP in [Download SRWBX_0.9.0_DLC4_TEST.zip](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted/releases/download/0.9.0-DLC4/SRWBX_0.9.0_DLC4_TEST.zip) contains only the HTML patcher. The documentation is available in this repository. Supply your own game dump and any custom music.

**AI-assisted project:** AI was used in translation, editorial and terminology review, ROM hacking, and tool development. Community testing and feedback helped identify and correct issues.

**IMPORTANT: Use only the clean, decrypted original Japanese base game, without official game updates. Do not use an update CIA as the game input or install an official game update over the translation. The optional DLC is a separate input; compatibility with official game updates has not been verified.**

**Font rendering note:** The font rendering artifacts sometimes visible in 3DS emulators are caused by the emulator's rendering, not by the translation patch. On real Nintendo 3DS hardware, the fonts display correctly in the tested screens.

## Screenshots

### Azahar emulator

Screenshots of version 0.9.0 (DLC4 patcher) running in Azahar 2126.2 at native 400 × 240 resolution. The same prologue dialogue is shown in both languages; font rendering details may differ from real hardware.

| Title screen | English story | Latin American Spanish story |
| --- | --- | --- |
| ![Title screen](screenshots/title.png) | ![English story dialogue](screenshots/story-en.png) | ![Spanish story dialogue](screenshots/story-es.png) |

### Real Nintendo 3DS hardware

Screenshots provided from a physical console, showing Latin American Spanish dialogue and the English interface.

| Unit stats | Story dialogue | Battle dialogue |
| --- | --- | --- |
| ![Unit stats on real hardware](screenshots/hardware-unit-stats.webp) | ![Story dialogue on real hardware](screenshots/hardware-story-es.webp) | ![Battle dialogue on real hardware](screenshots/hardware-battle-es.webp) |

## What's included

- English and Latin American Spanish story and battle dialogue, with the English menus, commands and system text shared by both editions.
- Expanded dialogue storage and adjusted line wrapping. Translated dialogue can exceed the original Japanese byte count and is formatted to fit the on-screen text boxes.
- Translated battle indicators, tactical graphics and chapter cards, plus revised locations and route-selection labels.
- A single offline patcher for both languages, with optional custom battle music and a separate DLC translation.

## What's new in 0.9.0

- **Original-game bug, Chapter 36.** Fixed an event-script softlock after Boehm speaks near the end of the map. The fix is in the game patch. It was reproduced in the Japanese original and verified in Azahar by resuming the existing suspend save with **Continue** and playing through to Intermission.
- Corrected the Glitter Falsaber name in the Save and Load summaries and the **A Select** prompt in the PU List.
- Translated remaining text reported in Chapter 46 and restored dark title lettering on both final chapter cards.

### Story, battle dialogue and terminology

The Japanese script is the reference for character intent and context. Both editions include corrections to names, pronouns, line breaks and recurring terms. For example, later revisions standardized Yuu's name in the Giant Gorg scenes, clarified the wording of Youta's promise to Manon and corrected who Yuki refers to in Chapter 36. The tactical text was also revised for GAIL Combat Helicopter (Rod), Cresedia, Dister Bullet and Brudister.

### Menus, battle graphics and chapter cards

Both editions share English system text and controls. The graphics work covers tactical displays, battle indicators and chapter cards. Location and route labels were revised to retain distinctions between places and rooms where the fields allow it. Corrections also cover the Save command, Final Battle Prep at Intermission, and the Treasure of All description, which now specifies that the 10 percent recovery occurs at the start of the allied phase.

## Installation

1. Back up your game dump and saves. Download `SRWBX_0.9.0_DLC4_TEST.zip` from [Download SRWBX_0.9.0_DLC4_TEST.zip](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted/releases/download/0.9.0-DLC4/SRWBX_0.9.0_DLC4_TEST.zip), extract it and open `SRWBX_0.9.0_DLC4_TEST.html` in a compatible browser.
2. Select your clean, decrypted Japanese base game in `.cia`, `.cxi`, `.cci`, or `.3ds` format. Use **Check files** to verify the source.
3. Choose the translation language and soundtrack. **Original music** is the default.
4. Choose **Rebuild translated game** to export the game. Open a supported image in Azahar or use the appropriate installation method for your system. On desktop, use a Chromium browser with File System Access. On Android, use a compatible browser with OPFS and space for the temporary and final copies.
5. **Luma / LayeredFS** is an alternative for original music. Extract the generated `luma` folder to the SD card root and enable **Enable game patching** in Luma3DS. The rebuilt image also carries a Chapter 31 stack adjustment that LayeredFS cannot apply.

Rebuilt game and DLC files cannot retain the original Nintendo signatures. Keep your original dump and a separate save backup. Use **Continue** for an in-battle suspend save.

### Required game

| Property | Value |
| --- | --- |
| Edition | Clean, decrypted Japanese base game |
| Product code | `CTR-P-BSRJ` |
| Title ID | `0004000000127900` |
| Supported inputs | `.cia`, `.cxi`, `.cci`, `.3ds` |

Always start from the original decrypted Japanese game. The patch is cumulative. Use the separate DLC field for the DLC CIA.

### Rebuilt game or Luma patch

| Output | When to use it | What you get |
| --- | --- | --- |
| Rebuild translated game | Emulator or a compatible Nintendo 3DS setup, original or custom music | A standalone translated image with the Chapter 31 stack adjustment |
| Generate Luma / LayeredFS ZIP | Luma3DS with the original soundtrack | A ZIP with `code.ips` and five translated RomFS files under `luma/titles/0004000000127900/` |
| Patch DLC CIA | Translating the separately supplied Japanese DLC | A rebuilt DLC CIA using the selected translation language |

On desktop, Chrome and Edge can write the image incrementally when the file picker is supported. On Android, compatible browsers may use private temporary storage (OPFS). Keep the tab open, leave room for the temporary image and the final download, and remove the temporary copy through the patcher once the downloaded file is saved. Open the extracted HTML in the browser instead of in the ZIP viewer or a file preview.

The rebuilt file uses the input extension and the name `SRWBX_0.9.0_EN` or `SRWBX_0.9.0_ES`. With custom music it adds `_VOCAL`. On Luma3DS, extract the generated ZIP so its `luma` directory merges with the SD root and turn on **Enable game patching**. The LayeredFS ZIP can exceed 300 MB because it includes the translated battle graphics.

## Optional custom music and DLC

- **Vocal music.** Supply your own converted tracks and rebuild the game. See the [bilingual tutorial](VOCAL_MUSIC.md) and the [71-track filename table](BGM_TRACKS.md).
- **DLC translation (experimental).** Use the dedicated DLC field with your original decrypted Japanese DLC CIA. You can patch it independently of the base game. The patch covers 19 scenarios and bonus messages in EN/ES, plus an English catalog. DLC installation and in-game validation are pending.

### Preparing music and applying it

1. Choose the tracks you want to replace in [BGM_TRACKS.md](BGM_TRACKS.md). Each replacement needs the exact filename listed for its track. The unselected tracks keep their original music.
2. Convert your own MP3, WAV or OGG in [μ-wave](https://kazuki-4ys.github.io/web_apps/mu-wave/) to stereo BCSTM. The original tracks use DSP ADPCM at 32,000 Hz. If needed, prepare a stereo WAV at 32 kHz before conversion.
3. For looping battle music, set the loop points in samples from the replacement recording and preview the transition. The original game's loop points may land in a different part of the new recording.
4. Rename each file exactly as listed. For example, `M14.dspadpcm.bcstm` replaces **Fly, Dunbine** and `M20.dspadpcm.bcstm` is the GaoGaiGar slot. Keep the complete `.dspadpcm.bcstm` suffix.
5. Add the files individually or place them at the root of a ZIP, one file per track. In the patcher, choose **Optional vocal music**, load your audio, then use **Check files** and **Rebuild translated game**.
6. Check the track and its loop in battle. To return to the original soundtrack, rebuild from your clean game with **Original music** selected.

### Patching the DLC separately

Select your original decrypted Japanese DLC CIA in the dedicated DLC field, choose the translation language, patch it and save the resulting CIA. The base game and DLC are separate inputs. The DLC package is separate from a Nintendo game update. The English catalog is shared by both languages, while the scenarios and bonus messages follow the selected language.

## Compatibility and testing

### Route coverage and real hardware

**Ziegfried completed the game on a physical New Nintendo 3DS and reached the normal ending.** Jonan6923 tested the opposite route branches and aimed for the secret ending.

**Route choices (contains spoilers):**

- **Ziegfried** chose **Go to the Moon**, **ELS**, **Rescue Kio**, and **Accept Yuki pendant**, and reached the normal ending on a New Nintendo 3DS.
- **Jonan6923** chose the opposite branches and aimed for the secret ending.

### Emulator and resource checks

- **Chapter 36 event:** reproduced the original-game softlock and used the existing suspend save in Azahar to verify that **Continue** could advance past Boehm's dialogue to Intermission after the fix.
- **Glitter Falsaber:** verified that the full name appears in the Save and Load summaries in Azahar 2126.2 using the Chapter 35 test save. An existing slot and a newly written slot were checked.
- **PU List:** opened the Chapter 47 test save in Azahar and verified **A Select** through **Form**.
- **Final chapter cards:** verified the dark lettering and transparency in both EN and ES graphics resources. The two card changes were checked in the rebuilt graphics archive.
- **Patcher:** tested six combinations of language and soundtrack input (original music, a loose BCSTM and a ZIP per language). An original track used as a replacement control rebuilt to the same English CXI as the original-music run in testing. Custom vocal recordings still need listening tests across tracks.

Thanks to **Ziegfried** and **Jonan6923** for testing and reporting issues across opposite route choices.

## Known limitations and bug reports

- A Chapter 35 test save reproduced a separate load rejection for a newly written slot on both the Japanese game and a translated build. This case is still open. The verified Glitter Falsaber display correction applies to the name on the Save and Load screens.
- DLC installation and gameplay checks remain pending. The base-game playthrough on New Nintendo 3DS covers Ziegfried's route and setup.
- During audio troubleshooting, check the exact filename, the BCSTM format and the loop points before rebuilding. The LayeredFS output is available with original music.

The Chapter 31 stack adjustment requires a rebuilt game. The DLC still needs installation and in-game testing. The two reported playthroughs cover opposite branches at the listed decisions. Optional events, battle combinations and hardware configurations may still need testing.

Include the build, language, chapter and route, platform or emulator version, and whether you used original or custom music. For save or battle issues, mention whether you used **Load** or **Continue**. Share a screenshot and steps to reproduce when available.

## Credits

**Project presentation and coordination:** Gyasuke.

**Testers:** Ziegfried and Jonan6923 covered opposite route branches. Thanks to everyone who tested, reported bugs and supported the project.

## Distribution

This is an unofficial, non-commercial fan translation. All original game content, trademarks and characters belong to their respective owners. The patch is free and may not be sold or placed behind a paywall. The downloadable ZIP contains only the HTML patcher. Documentation is available in this repository. No game, DLC or music files are distributed. Use your own Japanese game dump, DLC and custom music files.

Thank you for playing **Super Robot Wars BX** in English or Spanish!
