# Cinnamoroll: Here I Am!: English translation

A fan-made English translation of **Cinnamoroll: Koko ni Iru yo**
("I'm Right Here"), a Japan-only Game Boy Advance puzzle game from 2003 starring Sanrio's Cinnamoroll.
Cinnamon and friends are playing hide-and-seek: put the moving pictures back together to find everyone.

| Title screen | Opening | Story | Choose a friend |
|:---:|:---:|:---:|:---:|
| ![Title screen](images/01-title.png) | ![Cinnamon floating down from the sky in the opening](images/02-opening.png) | ![Espresso telling Cinnamon "You're it!"](images/03-story.png) | ![Choosing Chiffon, already marked Clear](images/04-choose-a-friend.png) |
| **4×4 puzzle** | **4×4 puzzle** | **4×4 puzzle** | **Found you!** |
| ![A 4×4 puzzle of Chiffon under a rainbow](images/05-puzzle-rainbow.png) | ![A 4×4 puzzle of Chiffon in a flower meadow](images/06-puzzle-flowers.png) | ![A 4×4 puzzle of Chiffon with a sheep](images/07-puzzle-sheep.png) | ![Cinnamon, found](images/08-found-you.png) |
| **Free Puzzle** | **Settings** | **8×8 puzzle** | **8×8 puzzle** |
| ![Picking a picture in Free Puzzle](images/09-free-puzzle.png) | ![Free Puzzle settings with an 8×8 grid](images/10-settings.png) | ![An 8×8 puzzle of Cinnamon in a meadow](images/11-puzzle-8x8-meadow.png) | ![An 8×8 puzzle of Cinnamon under an umbrella](images/12-puzzle-8x8-umbrella.png) |

## What is translated

- **Story:** the opening, every scene, the ending and the credits.
- **Puzzles:** the friend selection screen, puzzle labels, banners, hints and pause menu.
- **Free Puzzle:** picture selection, rules and grid settings.
- **Menus:** save files, difficulty levels and every prompt.
- **Graphics:** the title logo, banners and signs, redrawn to match the original style.

## How to play

You need your own copy of the Japanese game. **No ROM is included here, so please don't ask for one.**

| Original ROM | |
|---|---|
| Size | 4,194,304 bytes |
| CRC32 | `8376D53B` |
| SHA-1 | `f13533eb284f7321d8709df058ff28d61a031802` |

1. Download the `.bps` file from the [latest release](../../releases/latest).
2. Open a BPS patcher, such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in your browser or Floating IPS.
3. Choose your original ROM and the patch, then apply it.
4. Play the new ROM in a GBA emulator, or on real hardware with a flashcart (not tested).

If you have Python 3, you can download this whole repository and use the included script instead:

    python3 apply_bps.py "Koko ni Iru yo (Japan).gba" patch/cinnamoroll-here-i-am-english-v1.0.bps "Here I Am (English).gba"

The patched ROM should be 4,194,304 bytes (the same size as the original) with CRC32 `51646009`.

## Known issues

- Level 1 has been tested from start to finish, but Levels 2 and 3 only in part, so there may be problems later on.
- The faint logo on the back of the puzzle boards is kept in Japanese on purpose.
- The staff names in the credits are best-guess readings, so some spellings may be wrong.
- Savestates only work with the version they were made in. Normal in-game saves are fine.

Found a bug or some leftover Japanese? Please open an [issue](../../issues) and say where you were in the game. A screenshot helps a lot.

## More Cinnamoroll in English

- [Cinnamon: Fluffy Mission](https://github.com/fursoftware/cinnamon-fluffy-mission-english)
- [Cinnamon: Dream Adventure](https://github.com/fursoftware/cinnamon-dream-adventure-english)

## Changes

- **v1.0:** First public release.

## Credits

- **fursoftware:** project
- **Claude (Anthropic):** translation, programming and testing
- **Fredoka** (SIL Open Font License), used for lettering in the graphics
- **mGBA**, used for testing

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by Sanrio or Imagineer.
Cinnamoroll and the original game belong to their respective owners.
