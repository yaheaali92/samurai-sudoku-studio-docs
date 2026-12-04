Puzzles and algorithms

# Samurai Sudoku Studio

[العربية](../ar/public-1.0.0.md) · English · [Türkçe](../tr/public-1.0.0.md)

One grid in Classic Sudoku, five overlapping grids in Samurai. The studio lets you play either format, create or import puzzles, and follow the search for a solution step by step.

[Visit Website](https://samurai-sudoku-studio.pages.dev/studio/)

- **Languages** — Arabic · English · Turkish
- **Platforms** — Web · Android · Windows
- **Version** — 1.0.0

![English Samurai Sudoku Studio interface with play and puzzle preparation options](https://yahyaalali.com/images/work/samurai-studio-visual/en-home.webp)

[View the phone capture](https://yahyaalali.com/images/work/samurai-studio-visual/en-home-phone.webp)

## Visual identity

![Overlap](../../media/overlap-annotated.svg)

In the Overlap mark, four ice-blue corner grids overlap a centre board. Amber highlights the shared cells that turn five Sudoku grids into one Samurai puzzle.

1. **Corner boards** — Four corner grids overlap the centre grid.
2. **Shared cells** — Each cell follows the rules of both grids.

## Inside the studio

Choose a board to play or prepare a puzzle of your own. In Samurai, the centre grid shares one box with each corner grid, and every shared cell must satisfy both grids.

![The game board](https://yahyaalali.com/images/work/samurai-studio-visual/en-play.webp)

### The game board

Enter digits, see conflicts as you play, ask for hints and save your progress to resume later.

![Preparing an existing puzzle](https://yahyaalali.com/images/work/samurai-studio-visual/en-prepare.webp)

### Preparing an existing puzzle

Type or paste the digits, or import a file. Check and correct digits read from an image before using the board.

![Generating a puzzle](https://yahyaalali.com/images/work/samurai-studio-visual/en-create.webp)

### Generating a puzzle

Choose the board and difficulty, then play, solve or save the resulting puzzle. The studio reports the difficulty it reached.

### Sudoku rules in one minute

Fill the empty cells with 1 to 9. Each digit can appear only once in a row, column or 3×3 box. In Samurai, five boards overlap. Each amber cell holds one value that must fit the rules of both boards.

Shared cells

![Sudoku rules in one minute](../../media/samurai-grid-en.svg)

Five 9×9 boards overlap across four 3×3 boxes, for 369 distinct cells.

## Concurrent solving and performance analysis

Several searches tackle the same puzzle from different starting cells. The studio accepts the first complete solution that passes validation and lets you review the recording. A separate check establishes whether the puzzle has only one solution.

### Searches start

Each attempt works on a complete copy of the board, including its shared cells.

### A solution is checked

The solver checks that the board is complete and follows Sudoku rules.

### Moves are replayed

Pick an attempt to see when it tried a digit and when it undid a choice that did not lead to a solution.

![Recorded search replay](https://yahyaalali.com/images/work/samurai-studio-visual/en-race.webp)

[View the phone capture](https://yahyaalali.com/images/work/samurai-studio-visual/en-race-phone.webp)

### Recorded search replay

The replay shows the board and recorded moves after the search ends.

![Comparing solver settings](https://yahyaalali.com/images/work/samurai-studio-visual/en-performance.webp)

[View the phone capture](https://yahyaalali.com/images/work/samurai-studio-visual/en-performance-phone.webp)

### Comparing solver settings

Repeat the same puzzle at different worker counts. Compare median time, variation and successful runs. Adding more workers can take longer.

### How the solver and performance lab work

**Performance Analysis** repeats the same puzzle at selected worker counts. Compare elapsed-time medians, the interquartile range and successful trial counts. Native measurements and browser measurements include different runtime costs; browser timing includes setup and coordination. More workers can be slower, and finding the first solution does not prove uniqueness.

## Technologies and contributions

### How the Studio works

#### Flutter interface

brings play, puzzle preparation and search results together in Arabic, English and Turkish.

#### Python puzzle engine

checks the rules, generates puzzles and records the digits tried and the backtracks.

#### Platform runtimes

run Python locally through Chaquopy on Android and CPython on Windows. On the Web, Pyodide runs the engine in browser workers, and comparison times include worker setup and coordination.

The studio makes solving steps reviewable and compares strategies on the same puzzle. The release guide records engine tests, checks on Web, Android and Windows, and the limits of the measurements.

- [Release checks and evidence](#language-identity-and-verification)
- [Performance measurement method and limits](#how-the-solver-and-performance-lab-work)
- Developed by [Yahya Ali Alali](https://yahyaalali.com/en/profile/)

### Language, identity and verification

The release evidence includes **172 passing engine tests**, a clean Flutter analysis, and scoped checks of the Windows portable executable, the production Android APK on a physical device and the deployed web app over HTTPS. The Android check covered the three languages, play, saves, JSON export, generation, a five-worker race, comparison and image review. The web check covered localized layout, save and restore, solving, replay and browser-worker comparison. The Windows and Android downloads were verified without signing into Drive.

In one Android Samurai comparison of 1 and 5 workers, with 10 repetitions per configuration, one worker had the lowest observed median, **33.275 ms**. This describes the tested puzzle, settings and phone. It is not a performance guarantee for other runs.

### SHA-256

| Distribution artifact | SHA-256 |
| --- | --- |
| Windows Portable x64 ZIP | `4dad5e82da940f51cb18424935eef13443836a2458cd28eef2a0cbca6c82e56c` |
| Android production ARM64 APK | `2608f82181a97cbaff9e6591487258d4c5ea030146f241ac137034178a7dc10c` |
| Web release archive | `293adfd345013ec4d816147e7b9cfcefca0da55a72a707921e4c5ade90ab4bbd` |

## Project links

The studio requires no account or subscription. Sessions stay on the device or in the browser. Use export and import to move puzzles. The project guide covers platform requirements and access to the source.

- [Visit Website](https://samurai-sudoku-studio.pages.dev/studio/)
- [Get the App · Android](https://drive.usercontent.google.com/download?id=1JvGXecLo9f-Q-SdSTe-UMPcuSV28EmF4&export=download&confirm=t)
- [Get the App · Windows](https://drive.usercontent.google.com/download?id=1WzlzjYQOFeXU4qd9bE0Rkdo1A98ljtwP&export=download&confirm=t)
- [GitHub Docs](https://github.com/yaheaali92/samurai-sudoku-studio-docs/blob/main/docs/en/public-1.0.0.md)

[Back to projects](https://yahyaalali.com/en/works/)

| Platform | Requirements and release status |
| --- | --- |
| Web | Hosted on Cloudflare Pages Free. The Python engine runs on the device through Pyodide. |
| Windows | Extract the complete ZIP to a writable folder and open `samurai_studio.exe`. Authenticode status is `NotSigned`. |
| Android | ARM64, API 24 minimum. Production signature v2/v3. Tested on Samsung SM-G965F with Android 10. |

## Using the app and saving locally

You can use version 1.0.0 on the web or download it for Android or Windows without an account or subscription.

You need an internet connection to open the web app and load its files, download a release, or import a puzzle from an HTTPS link where supported. After setup, the Android and Windows versions play and solve puzzles locally.

Sessions stay in the browser or on the device you used. There is no automatic sync. To move a puzzle, export it in a compatible format such as JSON and open the file on the other device. Clearing site data erases saved web sessions.

## Public documentation and source access

Anyone can read this guide, try the web version or download the Windows and Android releases above. The complete source is held in a private GitHub repository. The project owner decides whether to grant access.

[Request access to the source code](https://yahyaalali.com/en/contact/) · [Project presentation on the portfolio](https://yahyaalali.com/en/works/samurai-sudoku/)
