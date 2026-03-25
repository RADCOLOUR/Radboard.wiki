# Quick Start

This page gives you a tour of every screen and feature in Radboard. If you have not installed the app yet, see the [Installation](Installation) page first.

---

## The Main Screen

When you open Radboard you will see two panels side by side.

### Session Timer (left panel)
Tracks how long you have been playing or working.

- Tap **Start** to begin the timer
- Tap **Stop** to pause it
- Tap **Reset** to set it back to zero

The timer keeps running if you navigate to other screens and will persist until you reset it or close the app.

### BPM Tap Tempo (right panel)
Calculates the BPM of any song by tapping along to the beat.

- Tap the large **TAP** button in time with the music
- The BPM display updates in real time after the second tap
- Radboard averages the last 8 taps for accuracy
- Tap **Reset** to start a fresh reading

### Active Project
The top bar shows the name of your currently active project. Tap it to open the project picker and switch between projects. Everything in the Notepad and Chord Progressions screens belongs to the active project.
> [!TIP]
> This feature works with [Radboard Companion](https://github.com/RADCOLOUR/Radboard-Companion)

---

## The Sidebar

Swipe from the left edge of the screen or tap the **menu icon** in the top left to open the sidebar. The sidebar gives you access to all of Radboard's tools.

| Item | Description |
|---|---|
| Chords | Opens the chord library |
| Notepad | Opens the scratchpad for the active project |
| Chord Progressions | Opens the progression builder for the active project |
| Project Info | Opens helpful information about the active project, which can be edited |
| Settings | Opens app settings |

> [!TIP]
> Notepad, Chord Progressions and the Project Info menu work with [Radboard Companion](https://github.com/RADCOLOUR/Radboard-Companion)

---

## Projects

Radboard organises your work into projects. Each project has its own notepad and chord progression that are saved independently. This lets you keep different songs or ideas completely separate.

### Switching Projects
Tap the **project name** in the top bar of the main screen to open the project picker. Tap **Select** on any project to make it active. The notepad and chord progressions screens will immediately reflect the selected project.

### Creating a Project
1. Tap the project name in the top bar
2. Tap **+ New** in the top right
3. Enter a name and tap **Create**

### Renaming a Project
1. Open the project picker
2. Tap **Rename** on the project you want to rename
3. Enter a new name and tap **Rename**

### Deleting a Project
1. Open the project picker
2. Tap **Delete** on the project you want to remove
3. Confirm by tapping **Delete**

You must always have at least one project. The last remaining project cannot be deleted.

### Exporting a Project
1. Open the project picker
2. Tap **Export** on the project you want to export
3. Choose where to send it from the share sheet

The project is exported as a `.zip` file containing the notepad and progression files along with a basic `info.txt`. The zip is saved to `Documents/radcolour/exports/` on the device and can be shared via any app on the share sheet.

### Project Files
Each project is stored as a folder on the device at:
```
Documents/radcolour/projects/ProjectName/
```

The folder contains:
- `notes.txt` — the notepad content
- `progression.txt` — the chord progression data
- `info.txt` — project metadata (name, created date, BPM, key)

These are plain text files and can be opened and edited on any device.

> [!TIP]
> This feature works with [Radboard Companion](https://github.com/RADCOLOUR/Radboard-Companion)

---

## Chords

The chord screen lets you browse the built-in chord library.

### Browsing
- Tap a **root note** in the top selector row (C, D, E, F, G, A, B) to filter by root
- The list on the left shows which chord types are available for that root
- Tap a chord type to display its fretboard diagram

### By Root / By Type
- **By Root** — pick a root note first, then a chord type
- **By Type** — pick a chord type first (Major, Minor etc.), then a root note
- Toggle between the two modes using the buttons in the top bar

### Fretboard Diagram
The diagram shows:
- **Filled dots** — where to place your fingers, numbered by finger
- **O above the nut** — open string, play it unfretted
- **X above the nut** — muted string, do not play it
- **Rounded bar** — barre chord, press one finger across all indicated strings
- **Fr number** — the fret position where the diagram starts

### Guitar / Bass
Use the **Guitar** and **Bass** toggle in the right panel to switch between guitar and bass fingerings.

### Importing Chords
Tap the **Import** button in the top bar to import a `.radguitar`, `.radbass` or `.radpack` file. Imported chords appear in pink in the chord list. See the [Rad Format](Rad-Format) page for full details.

### Key & Scale Finder
Tap the **Tools** button in the top bar to open the Key & Scale Finder. Select a root note and scale type to highlight which chords in the library fit that key. Highlighted chords appear in green. Tap **Clear** to remove the highlights.

---

## Chord Progressions

The progressions screen lets you build a chord layout for the active project.

### Adding a Section
Tap **+ Section** in the top bar and choose from:
- Intro, Verse, Pre-Chorus, Chorus, Bridge, Outro
- Or tap **Custom** to name your own section

### Adding Chords to a Section
Tap **+ Chord** on any section header to pick a chord from the library. The chord will appear as a chip in the section row with a fretboard diagram below it.

### Removing Chords
Long press any chord chip and tap **Remove** to delete it from the section.

### Removing a Section
Tap the **✕** button on the section header and confirm.

Your progression is saved automatically to the active project's `progression.txt` file whenever you make a change or leave the screen.

---

## Notepad

The notepad is a scratchpad for lyrics, ideas and anything else related to the active project.

- Type freely in the text area
- Select text and tap **B** to make it bold
- Select text and tap **• List** to add a bullet point
- Tap **Clear** to wipe the notepad

Everything is saved automatically to the active project's `notes.txt` file when you leave the screen.

---

## Settings

Open settings from the sidebar.

| Setting | Description |
|---|---|
| Pre-release updates | Receive early access builds before stable release |
| Clear imported chords | Remove all chords imported from external files |
| Version | Shows the current app version — tap to copy to clipboard |

---

## Updates

Radboard checks for updates every time it launches. If a newer version is available you will see a popup with the release notes and the option to download and install the update directly. If you tap **Skip** the update will be ignored until the next launch.

If there is no internet connection on launch, Radboard will warn you and offer to retry or continue without checking for updates. All core features work fully offline.

---

*Something not working as expected? [Open an issue](https://github.com/RADCOLOUR/Radboard/issues) on GitHub.*