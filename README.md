# MyNOS packages

The packages that [MyNOS](https://github.com/ctrl-z-bg/mynos)'s package
manager, `pkg`, installs: demos and programs, as they are written.

```
mynos:/$ pkg list
mynos:/$ pkg install 2048
mynos:/$ 2048                 (in a Terminal window of the graphical session)
```

This repository holds only what `pkg` downloads, from
`raw.githubusercontent.com`, and the packages' documentation:

```
index.json                    the packages: name, version, description,
                              licence, archive, size, BLAKE2b-256 hash,
                              the MyNOS they were built on, the packages
                              they need, their commands
packages/NAME-VERSION-HASH.tar  one archive per package and build (HASH: the
                              start of its BLAKE2b-256; the previous index's
                              archives stay, for caches that still serve it)
index-2.0.json                the same packages, and the native ones for MyNOS
                              2.0 (format 2)
index-1.0.json                the same, with the native ones for the MyNOS
                              built after 1.0.1 and before 2.0 (1.0.1 and
                              older read index.json)
docs/NAME.md                  a package's documentation
```

The native packages' archives, one per processor, are not in the
repository: they are the assets of its releases
[`native-2.0`](https://github.com/ctrl-z-bg/mynos-packages/releases/tag/native-2.0)
(MyNOS 2.0) and
[`native`](https://github.com/ctrl-z-bg/mynos-packages/releases/tag/native)
(before 2.0), which those lists name by URL. A native program runs only on
the MyNOS it was built for; after an upgrade to 2.0, `pkg upgrade` replaces
the installed ones.

An archive holds `package.json`, the program as OCaml bytecode, its
sources in `src/`, its licence and its documentation. `pkg` checks the
archive's size and hash against the index, installs first the packages
it needs, then installs the bytecode if this MyNOS can run it, or
compiles the sources inside MyNOS if it cannot. A package of data (a
story, a game) has no program: the package it needs plays it. A native
package (a program compiled for a processor: a port in C or C++, or an
OCaml package compiled natively) has an archive for each processor it
is built for; `pkg` takes this machine's, and does
not list a package that has none.

The packages are described and built in the main repository
(`packages/NAME/spec`, `tools/pkg-build.sh`); this one is its output.
How it works: the MyNOS Reference Manual, 9.8 and appendix H.9, and
`doc/decisions/packages.md`.

## Packages

**Commands, for the terminal**

| Package | What it is | Licence |
|---|---|---|
| [`utils`](docs/utils.md) | `grep`, `wc`, `head`, `tail`, `sort`, `uniq`, `find`, `du`, `df`, `hexdump`, `tree`, `clip`, `top` | MIT |
| [`calc`](docs/calc.md) | a calculator of exact numbers: integers without limit, fractions, factors | MIT |
| [`manual`](docs/manual.md) | the MyNOS Reference Manual inside MyNOS: `man pkg`, `man Gui`, and a window to read it | CC BY 4.0; `man`: MIT |
| [`scheme`](docs/scheme.md) | Scheme (R5RS): OCS by Ville-Pertti Keinonen, changed for OCaml 5 | BSD-2-Clause |
| [`zeta`](docs/zeta.md) | Zeta, a language for Z80 games (MSX1, MSX2, ZX Spectrum 48K and 128K, from one source): `zt build` makes a cartridge or a snapshot, `zt run` plays it, `zt test` runs its scenarios; `zasm`, a Z80 assembler | MIT; the runtime: MIT (msxdsl) |
| [`nettools`](docs/nettools.md) | `ssh`, `scp` and `sshd` (SSH 2 and SFTP in OCaml, OpenSSH's peers: Ed25519 keys, ChaCha20-Poly1305), `ssh-keygen`; `nc`, `dig`, `sntp`, `whois`, `portscan` | MIT |

**Windows, for the graphical session**

| Package | What it is | Licence |
|---|---|---|
| [`basic`](docs/basic.md) | MyNOS BASIC, a home computer of 2026: `Ready.` and a screen editor, exact numbers, lists and dictionaries, graphics, sprites, the MSX's three voices, the language model and the network, a debugger that goes back, two machines playing together; its manual inside (`HELP`); `basic --full` on the whole screen | MIT |
| [`wiki`](docs/wiki.md) | Wikipedia: search, read, follow the links (and `wiki TERM` in the terminal) | MIT |
| [`feeds`](docs/feeds.md) | a reader of news feeds, RSS and Atom | MIT |
| [`view`](docs/view.md) | an image viewer: PNG, BMP, PPM, PGM, PBM | MIT |
| [`orpheus`](docs/orpheus.md) | Orpheus, the media player: music (MP3, Ogg, Opus, FLAC, AAC, WAV) and video (WebM, MP4: VP8, VP9, AV1, H.264) in a window, files of any length; title, artist and album; a folder or an M3U playlist; a spectrum; a sample to play; needs a MyNOS of 2026-12-03 or later (its media service) | MIT; the sample: its author's |
| [`paint`](docs/paint.md) | drawing with the mouse, saved as PNG | MIT |
| [`life`](docs/life.md) | Conway's Game of Life, with famous patterns and RLE files | MIT |
| `windtree` | a tree in the wind, written by MyNOS's agent inside MyNOS (the manual's 20.6) | MIT |
| [`studio`](docs/studio/) | MyNOS Studio: an IDE for OCaml inside MyNOS; build and run, completion from the running services, Watch under the event recorder, services of your own, an agent that edits through Studio's own protocol | MIT |
| [`sysmonitor`](docs/sysmonitor.md) | the system at work: CPU and memory with their graphs, the disks, the processes (CPU, memory, threads, page faults), ending one; needs a MyNOS of 2026-11-23 or later | MIT |
| [`bench`](docs/bench/) | how fast this MyNOS is: the processor, system calls, IPC, threads, files, the network, the drawing; a score (1000: MyNOS under KVM on the PC it is developed on), runs compared; `bench -t` in the terminal, and a tool for the agent | MIT |

**Games**

| Package | What it is | Licence |
|---|---|---|
| [`mines`](docs/mines.md) | mines, at three levels | MIT |
| [`blocks`](docs/blocks.md) | falling blocks | MIT |
| [`snake`](docs/snake.md) | the snake that grows | MIT |
| [`sudoku`](docs/sudoku.md) | sudoku, made on the spot, with hints | MIT |
| [`solitaire`](docs/solitaire.md) | Klondike patience | MIT |
| [`gavml`](docs/gavml.md) | GavML: GAV, GPL Arcade Volleyball ([gav](https://github.com/ctrl-z-bg/gav), 2002-), ported to OCaml for MyNOS: 1 or 2 players a side, keyboard, computer or network (with GAV too) | GPL-2.0-or-later |
| `2048` | 2048, by Philip Xu ([2048-ml](https://github.com/pyx/2048-ml), 2014), unchanged | BSD-3-Clause |
| [`minotaur`](docs/minotaur.md) | a text adventure inside MyNOS: you are a message, the Minotaur keeps the ports | MIT |
| [`zmachine`](docs/zmachine.md) | a Z-machine interpreter: Infocom's and Inform's interactive fiction | MIT |
| [`camlboy`](docs/camlboy.md) | a Game Boy: CAMLBOY, by linoscope, in a window of MyNOS's; with Tobu Tobu Girl (Tangram Games, 2017): `camlboy tobutobugirl` | MIT; the game: MIT and CC BY 4.0 |
| [`zxspectrum`](docs/zxspectrum.md) | a ZX Spectrum 48K, MyNOS's own; with two games: `zxspectrum glazx`, `zxspectrum snake` | MIT; the ROM: Amstrad; the games: MIT |
| [`msx`](docs/msx.md) | an MSX1 and an MSX2 (`msx2`), MyNOS's own, with C-BIOS, and the sound of Konami's SCC cartridges; with Westen House (Santiago Ontañón, 2021): `msx westen` | MIT; C-BIOS: BSD; the game: Apache-2.0 |
| `zork1` | Zork I: The Great Underground Empire (Infocom, 1980); needs `zmachine` | MIT |
| `zork2` | Zork II: The Wizard of Frobozz (Infocom, 1981); needs `zmachine` | MIT |
| `zork3` | Zork III: The Dungeon Master (Infocom, 1982); needs `zmachine` | MIT |

**Native, for one processor**

| Package | What it is | Processors | Licence |
|---|---|---|---|
| `dosbox` | DOSBox 0.74-3, a PC with DOS in a window: games and programs of the eighties and nineties, the Sound Blaster heard; C: is `/disk/dos` | i386, x86-64, AArch64 | GPL-2.0-or-later |
| `qemu` | QEMU 11.2.0, a whole PC (32 or 64 bits) in a window: boots the disks and CDs of other systems, Linux and FreeDOS among them, by BIOS or UEFI (`-bios uefi.fd`), with network, sound and microphone (AC97, Sound Blaster 16), disk images, and real USB devices lent to it, microphones and speakers too (`-device qemu-xhci -device usb-host,vendorid=...`; MyNOS asks you each time, and needs to be newer than 2026-12-22); all emulated, so slower than the real machine: `qemu-system-x86_64 -cdrom FILE`. MyNOS 2.1 or later | x86-64, AArch64 | GPL-2.0-only AND BSD-2-Clause-Patent |
| `scummvm` | ScummVM 2026.4.0: the adventure games of LucasArts, Revolution, Sierra… with the game files you have (Beneath a Steel Sky, Flight of the Amazon Queen, Lure of the Temptress are free) | i386, x86-64, AArch64 | GPL-3.0-or-later |
| `camlboy`, `msx`, `zxspectrum` | the emulators above, compiled for the processor (for the Raspberry Pis): on AArch64 they take the place of the bytecode, the same name and version | AArch64 | as above |
| `jsd-v8` | JavaScript by V8, Chrome's engine, for Ariadne: heavy pages respond sooner than with MyNOS's own `jsd` (QuickJS); installing it makes it the engine, `pkg use js jsd` goes back. MyNOS 2.0.1 or later | x86-64 | GPL-2.0-or-later; V8 BSD-3-Clause, ICU Unicode-3.0, mbedTLS Apache-2.0 |

Each archive carries its own licence, as its `package.json` names it,
and its text as `LICENSE`. Since December 2026 MyNOS's own packages are
MIT, so programs built from them may have any licence; the libraries
every program contains are LGPL 2.1 with OCaml's static linking
exception; a package made from code of others keeps that code's
licence (MyNOS's `COPYING`). Archives published before were GPL-2.0-or-later.
The Zork story files are those Microsoft published under the MIT
licence in 2025 ([historicalsource/zork1](https://github.com/historicalsource/zork1),
[zork2](https://github.com/historicalsource/zork2),
[zork3](https://github.com/historicalsource/zork3)), unchanged; the
games' names are trademarks, which the licence does not cover.
Four packages give MyNOS's agent a tool: `wiki` (`wikipedia`), `calc`
(`calculate`), `bench` (`benchmark`) and `nettools` (`dns_lookup`).
