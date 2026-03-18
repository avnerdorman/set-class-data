# set-class-data

Complete Forte set class catalog in machine-readable JSON — all 208 pitch-class set classes, verified against the authoritative Straus reference.

## Source

> Straus, Joseph N. *Introduction to Post-Tonal Theory*, 4th ed. W. W. Norton, 2016. Appendix 1.

Prime form algorithm follows Rahn (1980) as used in Straus (2016).

## File

**`set-classes.json`** — a flat array of all 208 set classes, ordered by cardinality (1 → 11) then Forte number.

## Schema

Each entry has the following fields:

| Field | Type | Description |
|---|---|---|
| `forte` | string | Forte catalog number, e.g. `"3-11"`, `"4-Z15"` |
| `cardinality` | integer | Number of pitch classes in the set (1–11) |
| `primeForm` | string | Canonical prime form in parentheses; `T` = 10, `E` = 11 |
| `icv` | string | Interval-class vector as 6-digit string `[ic1 ic2 ic3 ic4 ic5 ic6]` |
| `tSym` | integer | Transpositional symmetry: count of Tₙ that map the set onto itself (always ≥ 1) |
| `iSym` | integer | Inversional symmetry: count of TₙI that map the set onto itself (0 = asymmetric under inversion) |
| `complement` | string | *Hexachords only.* Forte name of complement set class, or `"self"` if self-complementary |
| `zPair` | string | *Z-related sets only.* Forte name of Z-partner (same ICV, not T/I-equivalent). Omitted if not Z-related |

### Notation

- **T** = pitch class 10, **E** = pitch class 11 (used in prime forms)
- In ICV values, **`t`** = 10 (e.g. `11-1` has ICV `ttttt5` meaning each of ic1–ic5 appears 10 times, ic6 appears 5 times)
- **ICV** positions: `icv[0]`=ic1, `icv[1]`=ic2, ..., `icv[5]`=ic6
- **tSym**: T₀ always maps a set to itself, so tSym ≥ 1 for all sets
- **iSym**: 0 means the set has no inversional symmetry at any TₙI level

### Special entries

- `1-1` and `11-1` have `tSym: 12, iSym: 12` (chromatic aggregate / single note)
- `11-1` ICV is `"AAAAAAA"` (each ic appears 10 times — hexadecimal A)
- Hexachords carry `complement`; Z-related sets at any cardinality carry `zPair`

## Quick examples

```json
{ "forte": "3-11", "cardinality": 3, "primeForm": "(037)",
  "icv": "001110", "tSym": 1, "iSym": 0 }

{ "forte": "4-28", "cardinality": 4, "primeForm": "(0369)",
  "icv": "004002", "tSym": 4, "iSym": 4 }

{ "forte": "6-35", "cardinality": 6, "primeForm": "(02468T)",
  "icv": "060603", "tSym": 6, "iSym": 6, "complement": "self" }

{ "forte": "4-Z15", "cardinality": 4, "primeForm": "(0146)",
  "icv": "111111", "tSym": 1, "iSym": 0, "zPair": "4-Z29" }
```

## Usage

```js
import data from './set-classes.json' assert { type: 'json' };
const sc = data.setClasses;

// Look up by Forte name
const triad = sc.find(s => s.forte === '3-11');

// All inversionally symmetric sets
const invSym = sc.filter(s => s.iSym > 0);

// All Z-related pairs
const zSets = sc.filter(s => s.zPair);
```

## Maintainer

**Dr. Avner Dorman** — Gettysburg College
Course: Music Theory IV, Spring 2026

## License

MIT License — free to use, modify, and redistribute with attribution.
