# Radpack Format

Radboard uses a custom file format family for sharing and importing chords. This page documents the full specification for all three file types so you can create your own chord files by hand or build tools that generate them.

> [!TIP]
> When making .radpack files, it is best to use the [Radboard Companion](https://github.com/RADCOLOUR/Radboard-Companion) in order to get quick and easy files that you can then import into the app.

> [!CAUTION] 
> Writing  .radpack files in a text editor is not recommended, but can be done.

---

## File Types

| Extension | Purpose |
|---|---|
| `.radguitar` | A single chord with guitar positions only |
| `.radbass` | A single chord with bass positions only. Not for use with versions v1.3.0 or above |
| `.radpack` | A collection of chords for both guitar and bass |

All three formats are plain text files and can be created and edited in any text editor.

---

## .radguitar

A `.radguitar` file defines a single chord for guitar.

### Structure
```
name: Chord Name
description: A short description of the chord.
root: R
type: T
position: TAB@FRET barre:FROM-TO
position: TAB@FRET barre:FROM-TO
```

### Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | The display name of the chord e.g. `G Minor` |
| `description` | No | A short description shown below the chord name |
| `root` | No | The root note e.g. `G`. Required for non-standard chords like compound chords |
| `type` | No | The chord type e.g. `Minor`. Required for non-standard chords |
| `position` | Yes (at least one) | A tab notation string defining a fingering position |

### Example
```
name: G/F
description: G major with F in the bass. Common in pop and folk.
root: G
type: Compound
position: 120003@1
```

---

## .radbass

A `.radbass` file defines a single chord for bass. The structure is identical to `.radguitar` except positions use 4 strings instead of 6. 

### Example
```
name: G/F
description: G major with F in the bass.
root: G
type: Compound
position: 1200@1
```

> [!CAUTION]
> .radbass files do not work with any version above v1.3.0.

---

## .radpack

A `.radpack` file can contain multiple chords for both guitar and bass. It is the recommended format for sharing chord collections.

### Structure
```
author: Your Name
description: A description of this pack.

roots: C, D, E, F, G, A, B
types: Major, Minor, 7th

[Chord Name] Chord description. | root:R type:T
guitar: TAB@FRET barre:FROM-TO
guitar: TAB@FRET barre:FROM-TO
bass: TAB@FRET barre:FROM-TO
bass: TAB@FRET barre:FROM-TO

[Next Chord Name] Description.
guitar: TAB@FRET
bass: TAB@FRET
```

### Header Fields

| Field | Required | Description |
|---|---|---|
| `author` | No | The name of the pack author |
| `description` | No | A description of the pack shown on import |
| `roots` | No | Whitelist of root notes to add to the chord browser |
| `types` | No | Whitelist of chord types to add to the chord browser |

### Chord Blocks

Each chord starts with a header line:
```
[Chord Name] Description. | root:R type:T
```

- The chord name goes inside `[ ]`
- The description follows directly after `]` on the same line
- `root:` and `type:` are optional and go after a `|` separator on the same line
- `root:` and `type:` are only needed for chords that do not follow the standard `Root Type` naming convention, such as compound chords like `G/F`

---

## Tab Notation

All positions use a compact tab notation string.

### Format
```
TAB@STARTFRET barre:FROM-TO
```

| Part | Description |
|---|---|
| `TAB` | A string of characters, one per string, from low to high |
| `@STARTFRET` | Optional. The fret number where the diagram starts. Defaults to 1 if omitted |
| `barre:FROM-TO` | Optional. Defines a barre across strings FROM to TO (zero indexed) |

### Tab Characters

| Character | Meaning |
|---|---|
| `x` | Muted string — do not play |
| `0` | Open string — play unfretted |
| `1` | First fret relative to start fret |
| `2` | Second fret relative to start fret |
| `3` | Third fret relative to start fret |
| `4` | Fourth fret relative to start fret |

### Examples

| Tab | Meaning |
|---|---|
| `x32010` | C Major open position |
| `133211@1 barre:0-5` | F Major full barre at fret 1 |
| `x13321@2 barre:1-5` | B Minor barre at fret 2 |
| `320003` | G Major open position |
| `133111@3 barre:0-5` | G Minor barre at fret 3 |

### String Count

- Guitar tabs must have exactly **6 characters**
- Bass tabs must have exactly **4 characters**

---

## Barre Chords

The `barre:FROM-TO` part of a position line defines where the barre finger sits.

- `FROM` and `TO` are zero-indexed string numbers, counting from the lowest string
- The barre is always on the start fret (`@FRET`)
- Strings within the barre range are drawn as a rounded bar on the diagram
- Individual finger dots are drawn on top of the barre for any additional fingers

### Examples

| Barre | Meaning |
|---|---|
| `barre:0-5` | Full barre across all 6 strings |
| `barre:1-5` | Barre from string 2 to string 6 (low E muted) |
| `barre:0-3` | Bass barre across all 4 strings |
| `barre:1-3` | Bass barre from string 2 to string 4 |

---

## Non-Standard Chords

Chords whose names do not follow the `Root Type` pattern (e.g. `G Major`, `C Minor`) need explicit `root:` and `type:` fields so Radboard knows where to place them in the chord browser.

This applies to:
- Compound (slash) chords e.g. `G/F`, `D/F#`
- Any chord with a custom name

### In a .radguitar or .radbass file
```
name: G/F
root: G
type: Compound
position: 120003@1
```

### In a .radpack file
```
[G/F] G major with F in the bass. | root:G type:Compound
guitar: 120003@1
bass: 1200@1
```

If `root:` and `type:` are omitted for a non-standard chord name, the chord will still import but will not appear in the chord browser since Radboard cannot determine where to place it.

---

## roots and types Whitelists

The `roots:` and `types:` lines in a `.radpack` file tell Radboard which root notes and chord types to show in the chord browser selector row.

- If a pack defines `roots:` it adds those roots to the existing list
- If a pack defines `types:` it adds those types to the existing list
- Any new `type:` values introduced by individual chords are also added automatically

### Example
```
roots: C, D, E, F, G, A, B
types: Major, Minor, 7th, Compound
```

---

## Error Logs

If a `.radpack` file contains errors, Radboard will reject the import and write an error log to `Documents/radcolour/radlog/` on the device. The log file lists every line that failed to parse and the reason why, making it easy to fix and re-import.

Common errors include:
- A tab string with the wrong number of characters (must be 6 for guitar, 4 for bass)
- A missing `name:` field in a `.radguitar` or `.radbass` file
- An unrecognised line inside a chord block

---

## Full .radpack Example
```
author: Radcolour
description: A sample pack of common open chords.

roots: C, D, E, F, G, A, B
types: Major, Minor, Compound

[C Major] Bright and happy. One of the most common chords.
guitar: x32010
guitar: 013320@3
bass: x321
bass: 0133@3

[G Major] Warm and full. One of the most common guitar chords.
guitar: 320003
guitar: 133211@3 barre:0-5
bass: 3200
bass: 1332@3 barre:0-3

[F Minor] Dark and intense. A challenging but essential barre chord.
guitar: 133111@1 barre:0-5
guitar: 133111@8 barre:0-5
bass: 1331@1 barre:0-3
bass: 1331@8 barre:0-3

[G/F] G major with F in the bass. | root:G type:Compound
guitar: 120003
bass: 1200
```

---
