# KOF XIV Reader

**English** · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) ·
[Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) ·
[한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

A screen-reader mod for **THE KING OF FIGHTERS XIV** (Steam, PC). It speaks the game's
menus, story, command lists, trials and on-screen text through the screen reader you
already use (NVDA, JAWS, ...), in the language the game is running in.

By Bruno Broiero, with help from Claude.

## What it does

- **Menus and options**: the screen you are on, the entry with focus and its description,
  each setting and its value.
- **Controls**: which device each player uses and what every action is bound to, keyboard
  keys and pad buttons alike.
- **Story mode**: every line of dialogue and every ending.
- **Command lists**: how each move is performed, in five notations (F10 switches).
- **Trials and the tutorial**: the combo being asked for, step by step, and each lesson's
  text.
- **Character select, player data, gallery, online menus and replays.**
- **Descriptions**: with the cursor on a fighter or a stage, F2, F3 or the right stick say what it looks like.
- **The fight, on request**: life, power bars and the time attack clock (see the keys).
- **Notices, confirmations and system messages**, wherever they appear.

## Download

The latest build is under [Releases](../../releases): a zip with the three files below and
this README in every language the game supports.

## Installing

You need the Steam PC version of KOF XIV, Windows x64 and a running screen reader.

**Only official copies are supported.** The mod is made for the current official version of the game. On a cracked, modified or outdated copy it can misbehave, and problems that only happen there will not be fixed.

Copy the three files from the zip into the game folder, next to `kofxiv.exe`:

```
winmm.dll
prism.dll
tolk.dll
```

Start the game. The mod says "KOF XIV Reader" as soon as it is running. No game file is
modified or renamed.

To uninstall, delete those three files, and the `docs` folder if it is there.

## Keys

Outside a fight:

| Key | What it does |
|-----|--------------|
| F1, or right stick left or right | Reads everything the screen has to read |
| F2, or right stick up | Previous item |
| F3, or right stick down | Next item |
| Up / Down | Same as F2 and F3, on screens where the arrows move nothing: command lists, tables, credits |
| F10, or right stick click | Changes how commands are said, between five notations |

In a fight, the same keys read the game's life and power bars (POWER):

| Key | What it does |
|-----|--------------|
| F1, or right stick click | Both players: life and power. In Time attack, the time so far |
| F2, or right stick left | Player 1's life |
| F3, or right stick up | Player 1's power |
| F4, or right stick right | Player 2's life |
| F5, or right stick down | Player 2's power |
| F10 | Changes the command notation |

In a trial and in the tutorial the keys keep reading the combo and the lesson, not the
life: see the next section.

Always:

| Key | What it does |
|-----|--------------|
| F11, or both stick clicks together | Turns the reader off, and on again. Every launch starts with it on |
| F7 | Stops talking |
| F8 | Says which screen reader the mod found |
| F9 | Marks this moment in the log, silently: "the problem is here" |

## What F1, F2, F3 and the right stick read

Many screens show more than what is under the cursor: a command list, a result's table,
the credits, a trial's combo. The mod does not read all of that on arrival, because it
would take forever. It keeps it and hands it over with these keys: F3 moves to the next
item, F2 back to the previous one, and F1 says it all at once. At the end, F3 says
nothing: that is how you know there is no more. On a pad, the right stick does the same:
down is F3, up is F2, left or right is F1.

What an item is depends on the screen:

- **Command list** (from the pause menu): each move with its input. Up and Down work
  too. Left and Right turn the page, as in the game. F10 changes the notation and repeats
  the move in the new one.
- **Trial**: each step of the combo. When it starts, the whole combo is said. During the
  fight the keys and the stick stay with the combo instead of the life: F3 or stick down
  the next step, F2 or stick up the previous one, F1 or stick to a side the whole combo,
  and the click changes the notation. The arrows move the fighter, not the reader. If you
  open the command list from the pause menu, the keys read the list; closing it brings
  the combo back.
- **Tutorial**: each sentence of the lesson. Keys and stick work as in a trial.
- **Result**, after a fight: the winner's line is said on its own, and it is also the
  first row of what is kept, so the keys say it again. The bonuses and points follow,
  one row per item.
- **Credits**: too long to read at the screen's speed. F3 and F2 walk them by pages.
- **Player data**: the character record and the ranks, one row per item. The profile is
  read with F1 to F3 only, because there the arrows move the menu.
- **Order select**: F1 repeats who the fight is against.
- **Notices**: F1 says the message, its details if it has any, and the selected option.
  F2, the message and the option. F3, only the details.

## The five ways a command is said

A command in the game is a row of pictures: arrows, buttons, a plus. The mod turns that
row into words, and because players arrive from different places (the arcade, the forums,
or neither) it offers five ways of hearing the same thing. F10, or a click of the right
stick, moves between them, and the one you pick is kept for next time.

One command, a quarter circle forward and heavy punch, in all five:

| Notation | How it sounds |
|---|---|
| Normal | down, diagonal down forward, forward plus Heavy punch |
| Arcade | quarter circle forward, Heavy punch |
| Arcade simplified | QCF, C |
| FGC | 2 3 6, Heavy punch |
| FGC simplified | 2 3 6, C |

- **Normal** names every arrow and takes nothing for granted. The longest to hear, and the
  one to start with: a diagonal is called a diagonal, so one input is never mistaken for
  two.
- **Arcade** names the shape your hand draws instead of the arrows it passes through:
  quarter circle, half circle, dragon punch and their reverses. It is how players say a
  command out loud to each other.
- **FGC** uses the numpad digits the community writes in: 2 is down, 6 is forward, 3 the
  diagonal between them. Forward is wherever your fighter faces, so the digits stay the
  same after you change sides.
- **Simplified** adds nothing of its own, it shortens the two above: the shape becomes
  what a player writes down (QCF, HCB, DP) and the buttons become the cabinet's letters,
  A light punch, B light kick, C heavy punch, D heavy kick. The quickest to hear, once the
  shorthand is yours.

Two buttons drawn touching are pressed together, and are joined by a plus in every
notation. A run of arrows that no shape accounts for is read arrow by arrow: longer, but
never wrong.

## Reporting a problem

Press **F9** at the moment something reads wrong, then quit the game normally and send
`KofXIVReader.log` from the game folder (the previous session is kept as
`KofXIVReader.prev.log`). There is no need to write down what you heard: the log has the
exact wording.

## Source

The source is not public yet; it will be once the mod has settled into use. What ships
here is free to download and use.

The mod carries two files it did not write, `prism.dll` and `tolk.dll`, both from
[PRISM](https://github.com/ethindp/prism) under the Mozilla Public License 2.0: see
[THIRD-PARTY.md](THIRD-PARTY.md).

## Translations

This README ships in every language the game supports. Only the English and Spanish ones
have been checked by a speaker; corrections to the rest are welcome.
