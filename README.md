# cellmate

![Release Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/cellmate/tag.yml?style=flat&label=release&logo=github) ![Main Build](https://img.shields.io/github/actions/workflow/status/thomaslaurenson/cellmate/main.yml?style=flat&label=main&logo=github)

![Release Version](https://img.shields.io/github/v/release/thomaslaurenson/cellmate?style=flat&logo=github) ![Release downloads](https://img.shields.io/github/downloads/thomaslaurenson/cellmate/total?style=flat&label=downloads&logo=github)

![Go Version](https://img.shields.io/github/go-mod/go-version/thomaslaurenson/cellmate?style=flat&logo=go) ![Code Coverage](https://img.shields.io/badge/Coverage-90.7%25-blue?style=flat&logo=go)

FreeCell in the style of the Windows 95 and XP versions, with the same numbered deals, as a single multi-platform binary or playable in the browser

## Overview

The FreeCell that came with Windows 95 to Windows 7 is no longer part of Windows. cellmate plays it as those versions did, with the same numbered deals, so deal 617 here is deal 617 in Windows. It is one binary for Linux, macOS and Windows, and the same game is [playable in the browser](https://cellmate.thomaslaurenson.com/), with a mouse, the keyboard or a finger.

cellmate has two editions. `95` reproduces the Windows 95 rules and its 32,000 deals, and `xp` reproduces Windows XP and extends the range to 1,000,000 deals. It plays FreeCell only, not the other Windows card games.

## Installation

cellmate is a single binary. On Linux its window needs the X11 and OpenGL runtime libraries, which every desktop install already has.

Download a binary from the [releases page](https://github.com/thomaslaurenson/cellmate/releases), or use the installer script:

```sh
curl -fsSL https://github.com/thomaslaurenson/cellmate/releases/latest/download/install.sh | bash
```

On Windows, use the PowerShell installer script:

```powershell
irm https://github.com/thomaslaurenson/cellmate/releases/latest/download/install.ps1 | iex
```

You can also install with Go:

```sh
go install github.com/thomaslaurenson/cellmate@latest
```

To build from a clone, which needs only the Go version named in `go.mod`, run `make build`. It writes the binary to `dist/cellmate`.

## Usage

### Play a deal

Run cellmate on its own for a random deal, or name a deal to replay it:

```sh
cellmate               # a random deal
cellmate --game 617    # deal 617, numbered as in Windows
```

For the Windows 95 rules, add `--edition 95`. The default, `xp`, has the larger range of deals and is the only edition with undo. The edition chosen in Options is used unless `--edition` says otherwise. In the browser, the page URL takes the same options: `?game=617&edition=95`.

Two deals cannot be won. Windows hid them at -1 and -2, as a joke on its help file's promise that every deal can be. As in Windows, they count for nothing in the statistics:

```sh
cellmate --game -1
```

### Controls

Click a card, then where it should go. On a touch screen, tap to pick a card, and press and hold to look under one.

| Input | Action |
|---|---|
| Click a card, then a destination | Move it; runs move together when the free cells allow |
| Double-click a column | Send its exposed card to a free cell |
| Hold the right button on a card | Show a buried card in full |
| F1 | How to play |
| F2 | New game |
| F3 | Select a game by number |
| F4 | Statistics |
| F5 | Options |
| F10 | Undo (XP edition only) |
| Esc | Cancel the selection, or close a menu or message |

The keyboard alone plays too, as it did in Windows. The digits `1` to `8` name the columns, `0` the free cells and `9` the home cells. Type where a card comes from, then where it goes. For example, `10` sends column 1's card to a free cell, and `0` then `3` brings a free cell card to column 3. Pressing `0` again moves on to the next free cell. When a run moves to an empty column, `C` moves the column and `S` a single card.

Cards that can no longer be needed go home on their own. Leaving a game after moving a card counts as a loss, so cellmate asks first.

### Print a deal

Use this to give a deal to a solver or a script. Each line is a row of the deal, as it is laid out on the table:

```console
$ cellmate deal 617
7D AD 5C 3S 5S 8C 2D AH
TD 7S QD AC 6D 8H AS KH
TH QC 3H 9D 6S 8D 3D TC
KD 5H 9S 3C 8S 7H 4D JS
4C QS 9C 9H 7C 6H 2C 2S
4S TS 2H 5D JC 6C JH QH
JD KS KC 4H
```

An impossible deal needs `--` before its minus sign: `cellmate deal -- -1`.

### Options and statistics

Options and statistics are kept between runs. On the desktop they are in `cellmate/cellmate.json` under the user configuration directory: `~/.config` on Linux, `~/Library/Application Support` on macOS and `%AppData%` on Windows. In the browser they are in the page's local storage.

Windows showed the game number in the title bar, and so does cellmate. A tiled window or a phone's home screen has no title bar, so Options can also show the number on the table, beside the count of cards left.

Run `cellmate --help` for every command and flag.

## Development

cellmate needs the Go version named in `go.mod`, and `make ci` also needs Node, which runs the browser build's tests. `make help` lists every target. Before you push, run everything CI runs:

```sh
make ci
```

`make build` writes the desktop binary to `dist/`, and `make build_wasm` writes the browser build to `dist/web/`. `make serve_wasm` builds the browser version and serves it on `http://localhost:8080`, using a Go program under `internal/`.

## Credits

- Paul Alfille created FreeCell on the PLATO system in 1978
- Jim Horne wrote the Microsoft version and published its deal algorithm
- The desktop window is built with [Ebitengine](https://ebitengine.org). The browser build draws on the page's own canvas and carries no game engine
- The card faces are Dmitry Fomin's [English pattern playing cards deck](https://commons.wikimedia.org/wiki/File:English_pattern_playing_cards_deck.svg) from Wikimedia Commons, drawn from its vector art at the size they are shown, so they stay sharp on any screen
- The text is set in Go Mono, one of the [Go fonts](https://go.dev/blog/go-fonts) by Bigelow & Holmes
- Everything else, including the king, is cellmate's own

## Disclaimer

cellmate is an independent project. It is not affiliated with, authorised by or endorsed by Microsoft.

Windows is a trademark of Microsoft. All other trademarks are the property of their respective owners.
