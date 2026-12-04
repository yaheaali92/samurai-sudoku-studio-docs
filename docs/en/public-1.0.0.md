# Samurai Sudoku Studio

[العربية](../ar/public-1.0.0.md) · English · [Türkçe](../tr/public-1.0.0.md)

Samurai Sudoku Studio is an independent app for playing, creating and solving Sudoku. Start with a quick puzzle, bring a board of your own, or replay a solver run to see which choices worked and where the search backtracked. Version **1.0.0** (build **10**) is available on all three platforms.

| Platform | Get the app | Requirements and release status |
| --- | --- | --- |
| Web | [Open in your browser](https://samurai-sudoku-studio.pages.dev/studio/) | Hosted on Cloudflare Pages Free. The Python engine runs on the device through Pyodide. |
| Windows | [Download the portable x64 ZIP](https://drive.google.com/file/d/1WzlzjYQOFeXU4qd9bE0Rkdo1A98ljtwP/view) | Extract the complete ZIP to a writable folder and open `samurai_studio.exe`. Authenticode status is `NotSigned`. |
| Android | [Download the signed ARM64 APK](https://drive.google.com/file/d/1JvGXecLo9f-Q-SdSTe-UMPcuSV28EmF4/view) | ARM64, API 24 minimum. Production signature v2/v3. Tested on Samsung SM-G965F with Android 10. |

![Studio home in English](https://yahyaalali.com/images/work/samurai-studio-visual/en-home.webp)

*Studio home in English*

Screens from the published 1.0.0 Web app. The comparison screenshot records one run on a specific puzzle.

## Play, learn and create

Classic Sudoku uses one 9×9 grid. Fill its empty cells with digits 1–9 without repeating a digit in any row, column or 3×3 box. Samurai uses five 9×9 grids and 369 distinct cells. The centre grid overlaps the four corner grids across four boxes. Each shared cell has one value and must satisfy both grids.

Use **Play Sudoku** for a quick game or a generated challenge. The interactive lesson explains the rules, and the board distinguishes player entries from givens. A completed row, column or box lights up briefly. The app flags conflicts immediately and can flag incorrect entries when the puzzle has a confirmed unique solution. Pause, undo, redo, request a hint or save the game to resume it later.

Use **Create your own puzzle** to choose a board and Easy, Medium or Hard. The generator constructs a complete legal board and removes givens while checking that exactly one solution remains. Easy can be solved with naked singles, Medium also requires hidden singles, and Hard stalls under those two rules. The app reports the measured difficulty. A bounded run can retain a previously proven unique puzzle even when it does not reach the requested difficulty. An optional seed helps reproduce results with the same settings and generator version when the run completes within budget.

![Play board and conflict hints](https://yahyaalali.com/images/work/samurai-studio-visual/en-play.webp)

*Play board and conflict hints*

![New puzzle generation options](https://yahyaalali.com/images/work/samurai-studio-visual/en-create.webp)

*New puzzle generation options*

## Bring your own puzzles

Use **Prepare a puzzle** to enter digits, paste a board, open a ready-made example or import TXT, CSV, JSON, an image or a page from a PDF. File-picker options depend on the platform. If a full-window screenshot is not detected automatically, select the board area and read the grid again. Include all five grids for Samurai. Review the extracted digits, correct uncertain cells and apply the board after checking it. OCR can miss digits or need manual correction even when the board is detected.

Saved sessions stay on the device or in the browser’s site storage. Reopen a session from **Saved puzzles**. Export options depend on the view. Puzzle data can be shared as TXT, CSV or JSON, and the app also supports image/PDF output and recorded search data where offered. A portable Windows installation keeps its working data in the extracted folder. Clearing website data removes the browser’s local saves.

![Ways to enter an existing puzzle](https://yahyaalali.com/images/work/samurai-studio-visual/en-prepare.webp)

*Ways to enter an existing puzzle*

## How the solver and performance lab work

| Strategy | How it searches |
| --- | --- |
| Row-order backtracking | Tries legal digits in the next empty cell in row order. A dead end causes the search to undo earlier choices. |
| Fewest choices first (MRV) | Chooses an empty cell with the fewest legal digits. Bit masks track permitted values under the board constraints. |
| MRV with single-candidate propagation | Repeatedly fills forced single-candidate cells before branching. Forced moves are recorded and can be undone when a branch fails. |

Native workers search independent copies of the full puzzle from different starting cells. For Samurai, starting regions can be distributed across its five grids. Shared cells still obey both grids, and the search can extend across the board. The first complete solution that passes independent validation wins. The app can stop the other workers afterward. A worker counts as participating after it executes a search node. Worker choices are bounded by the device’s reported resources and platform policy.

**Search thread race** replays recorded assignments and backtracks. Pause, step through events or change playback speed. The display distinguishes workers requested, started and observed doing search work. A recorded winner describes that run. Windows and Android use Python threads; Web Workers run isolated Python environments and do not share the native replay clock.

**Performance Analysis** repeats the same puzzle at selected worker counts. Compare elapsed-time medians, the interquartile range and successful trial counts. Native measurements and browser measurements include different runtime costs; browser timing includes setup and coordination. More workers can be slower, and finding the first solution does not prove uniqueness.
![Recorded search playback](https://yahyaalali.com/images/work/samurai-studio-visual/en-race.webp)

*Recorded search playback*

![A comparison of worker counts on the same puzzle](https://yahyaalali.com/images/work/samurai-studio-visual/en-performance.webp)

*A comparison of worker counts on the same puzzle*


```mermaid
flowchart LR
  UI[Flutter interface] --> Bridge[Platform bridge]
  Bridge --> Win[Windows CPython sidecar]
  Bridge --> Droid[Android Chaquopy]
  Bridge --> Web[Web Pyodide Workers]
  Win --> Engine[Shared Python puzzle engine]
  Droid --> Engine
  Web --> Engine
  Engine --> Results[Validation, generation, search and recorded results]
```

Windows talks to a local CPython sidecar. Android calls the embedded Python runtime through a Flutter platform channel. Web serves the runtime and workers with the application and uses browser storage. The client-side Python modules needed by Web are delivered to browsers.

## Language, identity and verification

The globe switches English, Arabic and Turkish. Arabic uses right-to-left layout. The app uses Western digits 0–9 in all three languages and bundles Times New Roman Regular and Bold under the owner’s authorization. System file dialogs follow the device language.

The **Overlap** icon depicts four ice-blue corner grids overlapping an amber centre on a midnight background. Its overlapping geometry represents shared Sudoku cells. The approved palette is Midnight `#092A38`, Ice `#81C7DC` and Amber `#FFD082`.

The release evidence includes **172 passing engine tests**, a clean Flutter analysis, and scoped checks of the Windows portable executable, the production Android APK on a physical device and the deployed web app over HTTPS. The Android check covered the three languages, play, saves, JSON export, generation, a five-worker race, comparison and image review. The web check covered localized layout, save and restore, solving, replay and browser-worker comparison. The Windows and Android downloads were verified without signing into Drive.

In one Android Samurai comparison of 1 and 5 workers, with 10 repetitions per configuration, one worker had the lowest observed median, **33.275 ms**. This describes the tested puzzle, settings and phone. It is not a performance guarantee for other runs.

### SHA-256

| Distribution artifact | SHA-256 |
| --- | --- |
| Windows Portable x64 ZIP | `4dad5e82da940f51cb18424935eef13443836a2458cd28eef2a0cbca6c82e56c` |
| Android production ARM64 APK | `2608f82181a97cbaff9e6591487258d4c5ea030146f241ac137034178a7dc10c` |
| Web release archive | `293adfd345013ec4d816147e7b9cfcefca0da55a72a707921e4c5ade90ab4bbd` |

## Using the app and saving locally

You can use version 1.0.0 on the web or download it for Android or Windows without an account or subscription.

You need an internet connection to open the web app and load its files, download a release, or import a puzzle from an HTTPS link where supported. After setup, the Android and Windows versions play and solve puzzles locally.

Sessions stay in the browser or on the device you used. There is no automatic sync. To move a puzzle, export it in a compatible format such as JSON and open the file on the other device. Clearing site data erases saved web sessions.

## Public documentation and source access

Anyone can read this guide, try the web version or download the Windows and Android releases above. The complete source is held in a private GitHub repository. The project owner decides whether to grant access.

[Request access to the source code](https://yahyaalali.com/en/contact/) · [Project presentation on the portfolio](https://yahyaalali.com/en/works/samurai-sudoku/)
