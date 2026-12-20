<p align="center">
  <img src="docs/images/title.png" alt="West Bank title screen" width="384">
</p>

# West Bank (Nintendo DS)

A Nintendo DS homebrew remake of **West Bank**, the Wild West shooting-gallery
game from the ZX Spectrum. You're the sheriff guarding the bank's doors:
customers come in to make deposits, and bandits come in to shoot you. Work out
which is which, fast.

Written in C++ with [devkitPro](https://devkitpro.org/) (libnds, calico and maxmod),
using the DS's 3D hardware for 2D sprites.

## Who's behind the door?

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/door.png" alt="Bank door" width="96"></td>
    <td align="center"><img src="docs/images/bandit.png" alt="Bandit" width="96"></td>
    <td align="center"><img src="docs/images/client_male.png" alt="Customer" width="96"></td>
    <td align="center"><img src="docs/images/client_female.png" alt="Customer" width="96"></td>
    <td align="center"><img src="docs/images/hatguy.png" alt="The hat guy" width="96"></td>
  </tr>
  <tr>
    <td align="center"><b>The door</b><br>Could be anyone</td>
    <td align="center"><b>Bandit</b><br>Shoot first</td>
    <td align="center" colspan="2"><b>Customers</b><br>Don't shoot! (Watch out, though: some turn bad)</td>
    <td align="center"><b>The hat guy</b><br>Shoot his hats off</td>
  </tr>
</table>

## How to play

The bank has **12 doors**, and you can see **3 at a time**. Each door opens to reveal a
random visitor:

- **Bandit**: shoot him before he shoots you, or you lose a life. Bandits draw
  faster every round.
- **Customer**: leave them alone and they make their deposit. Shoot one and you
  lose a life. Some customers turn into bandits after a moment, so keep watching.
- **The hat guy**: arrives wearing a stack of 3–5 hats. Shoot them off one at a
  time and he makes his deposit. One shot too many and you lose a life.

The bar along the bottom shows all 12 doors: red for doors still owed a deposit,
green for doors that have paid. Collect from every door to clear the round. Each
round is faster than the last. Lose all your lives and it's game over, with a
high score table.

### Controls

| Action | Control |
|---|---|
| Shoot | Tap a door on the touch screen |
| Shoot left / middle / right door | **Y** / **X** / **A** |
| Scroll to other doors (between rounds) | **Left** / **Right** on the D-pad |
| Pause | **Start** |
| Menus | D-pad and **A** |

## Building

You need [devkitPro](https://devkitpro.org/wiki/Getting_Started) with the
`nds-dev` package group (devkitARM, libnds, calico and maxmod). Then:

```bash
make
```

This builds `prototype.nds`. Graphics in `gfx/` are converted with grit, and the
music and sound effects in `maxmod_data/` are packed by maxmod as part of the build.

Run it in a DS emulator such as [melonDS](https://melonds.kuribo64.net/) or
[DeSmuME](https://desmume.org/), or copy it to a flashcart to play on real hardware.

## Project layout

| Path | Contents |
|---|---|
| `source/` | Game code: states (splash, menu, game, pause, game over, high scores), doors, characters, sprites, fonts and audio |
| `gfx/` | Sprite bitmaps and their grit conversion settings |
| `assets/` | Source artwork for the sprites |
| `maxmod_data/` | MOD music and sound effects |

## Status

This is a prototype. The core loop is playable: doors, the three visitor types,
rounds, lives, menus, music and high scores. Score display and polish are still to
come. A few debug keys are still active: **Up**/**Down** change the round and
**Select** refills your lives.

<p align="center">
  <img src="docs/images/warthreat.png" alt="Warthreat" width="96">
</p>
