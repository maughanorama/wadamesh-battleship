# Battleship for WADAMESH

[![WADAMESH SDK](https://img.shields.io/badge/WADAMESH-Lua%20SDK%20v1-4f9df7)](https://wadamesh.com/sdk.html)
[![Lua](https://img.shields.io/badge/Lua-5.4-2c2d72)](https://www.lua.org/)
[![Size](https://img.shields.io/badge/size-60.9%20KiB%20%2F%2064%20KiB-53c06b)](#quick-specs)
[![Fair Play](https://img.shields.io/badge/DM%20anti--cheat-SHA--256%20commit--reveal-e8a33d)](#fair-play-commit-reveal)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**10×10 naval combat** for the **LilyGO T-Deck Plus** (`320×240`) and other [WADAMESH](https://github.com/ALLFATHER-BV/wadamesh) Lua-capable radios — supporting **MeshCore LoRa DMs with anti-cheat verification**, **Solo vs AI**, and **Local Pass & Play**.

![Battleship UI Preview](preview.png)

> *Simulated `320×240` T-Deck Plus screens. All warship hulls, radar water grids, hit pegs, splash rings, and mini-radar are drawn procedurally inside `battleship.lua` — no extra image files are required on your device.*

---

## Features

* **3 game modes:**
  * **Solo vs AI (`+ AI`):** Offline Hunt & Target admiral using checkerboard parity search and axis-lock follow-up after a hit.
  * **Local Pass & Play (`+ Local`):** Two players on one T-Deck Plus with automatic **Privacy Handoff** screens between ship placement and turns so neither player sees the other’s fleet.
  * **MeshCore DM (`+ DM`):** Asynchronous 2-player battles over LoRa DMs using compact `MBS:` packets (`12–54 B` typical, well under the 180-char limit).
* **Custom naval canvas UI:** Procedural 10×10 grids with external `1–10` / `A–J` gutters, dark teal **Target** waters vs deep navy **My Fleet** waters, steel-grey warship hulls with bridges & turrets (Carrier 5, Battleship 4, Cruiser 3, Submarine 3, Destroyer 2), green/red ghost placement preview, flaming hit pegs, icy splash rings, sunk crimson hull silhouettes, **live tappable `50×50` mini-radar** (tap to flip Target ↔ My Fleet), and 5-ship enemy integrity pip bars.
* **Up to 8 saved games:** Persisted to `wada.fs` (`ships.txt`, debounced 1.1 s writes) with automatic `wada.store` fallback (`b0`–`b4`, all `< 192 B`/line) on boards without `sdk_ext` (e.g. 2 MB Heltec V4).
* **Offline catch-up & rate-limit safety:** Tap **`Sync`** (`REQ`) to request a resend of your opponent’s last packet, **`Paste MBS:`** to paste a DM received while outside the app, and **`Resend`** whenever a send hits the 5-second DM floor.

---

## Controls

* **Fleet Setup:** Tap a square to place, **`Rot:H/V`** (or `R` / `Space`) to rotate, **`Random`** for an instant valid layout, **`Clear`** to reset, or use arrow keys / trackball + **Enter**.
* **Battle:** Double-tap a cell on Target radar (first tap aims red crosshair, second tap fires), tap **`Fire!`**, steer with arrows/trackball + **Enter**, press **`V`** (or tap the mini-radar) to flip Target ↔ My Fleet, or type a coordinate directly on the T-Deck QWERTY keyboard (e.g. `b4` or `j10`) + **Enter**.

---

## Fair-Play Commit-Reveal

When locking in a fleet in **MeshCore DM** mode, your radio sends a salted cryptographic hash commitment (`RDY:<hash>` — 12-hex **SHA-256** via `wada.crypto` when available, with automatic 32-bit-safe 8-hex **FNV-1a** cross-build interop). When the game finishes, both radios automatically exchange `REV:<fleet>:<salt>` and verify **both**:

1. The revealed fleet matches the pre-game hash commitment, **and**
2. Every reported hit/miss throughout the entire battle matches the revealed ship positions (`[OK]` badge vs `HASH BAD!`).

---

## Wire Protocol

All messages are typically **12–54 bytes** (well under WADAMESH’s 180-character cap):

| Message | Example | Meaning |
| --- | --- | --- |
| `MBS:<id>:NEW` | `MBS:c5ab:NEW` | New game invite |
| `MBS:<id>:RDY:<hash>` | `MBS:c5ab:RDY:d7a6a5bf0f97` | Fleet locked with salted SHA-256 (12 hex) or FNV-1a (8 hex) commit |
| `MBS:<id>:FIR:<coord>` | `MBS:c5ab:FIR:E5` | Fire salvo at `A1..J10` |
| `MBS:<id>:RES:<coord>:<code>[:<spec>]` | `MBS:c5ab:RES:E5:S:R5,5,H` | Result: `M` miss, `H` hit, `S` sunk (+ ship spec), `W` win (all sunk) |
| `MBS:<id>:REV:<fleet>:<salt>` | `MBS:c5ab:REV:C4,5,V;...:81674d` | End-of-game reveal for mutual hash + shot-history check |
| `MBS:<id>:RSG` | `MBS:c5ab:RSG` | Sender resigns (double-confirm button) |
| `MBS:<id>:REQ` | `MBS:c5ab:REQ` | Request opponent to resend their last wire packet |

---

## Permissions

* **Solo vs AI & Pass and Play:** **None** — works completely offline on every board.
* **MeshCore DM mode:** Prompts for **`Send private messages as me`** and **`Read private messages`** on your first DM send.

---

## Installation (Side-Load on T-Deck Plus)

### Option A — Over USB-C (easiest, no SD card removal)
1. Connect your T-Deck Plus to a computer running **Chrome or Edge**.
2. Open **[files.wadamesh.com](https://files.wadamesh.com/)** *(requires WADAMESH `beta_96` or newer)*.
3. Navigate to **`/meshcomod/apps/`** on your SD card *(use `/apps/` only on boards without an SD card)*.
4. Upload **`battleship.lua`** and **`battleship.json`**. *(Do not copy `preview.png`, `README.md`, or `LICENSE` to the device.)*
5. Open the **App Drawer** on your T-Deck Plus — **Battleship** appears immediately.

### Option B — MicroSD card reader
Copy **`battleship.lua`** and **`battleship.json`** directly into **`/meshcomod/apps/`** on your FAT32 microSD card *(not a bare `/apps/` folder at the root of the card)*.

---

## Quick Specs

| Property | Value |
| --- | --- |
| App ID / Version | `battleship` · `v1.0` |
| Manifest Icon | `game` |
| Source Size | `62,320 B` (`battleship.lua`) + `175 B` (`battleship.json`) — fits under `65,536 B` `kMaxSrc` |
| Persistence | Up to 8 games in `wada.fs` (`ships.txt`) with `wada.store` fallback (`< 192 B`/line) |
| Peak Lua Opcodes | `~17,000 / 100,000` per callback (verified under Lua 5.4) |
| Target Displays | T-Deck Plus `320×240`, Heltec V4 `240×280`, T-Display P4 `800×480` & e-paper |

---

## Repository Layout

```text
wadamesh-battleship/
├── battleship.lua    # Single-file WADAMESH Lua 5.4 app (copy to device)
├── battleship.json   # One-line WADAMESH manifest (copy to device)
├── preview.png       # Simulated UI contact sheet (docs only)
├── README.md
└── LICENSE           # GNU GPL v3.0
```

---

## Submitting to the Official WADAMESH App Store

1. Fork [`ALLFATHER-BV/wadamesh`](https://github.com/ALLFATHER-BV/wadamesh).
2. Copy `battleship.lua` and `battleship.json` to `deploy/apps/battleship/1.0/`.
3. Add the entry to `deploy/apps/apps.json` and open a pull request:

```json
{"id":"battleship","name":"Battleship","ver":"1.0","desc":"Turn-based naval combat over MeshCore DMs with SHA-256 fair-play checks, plus AI and pass-and-play.","icon":"game"}
```

---

## License

Released under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
