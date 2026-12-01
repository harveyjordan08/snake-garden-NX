# Snake for Nintendo Switch homebrew

A small Snake game written in C++ with SDL2 and libnx. It builds as a `.nro`,
the standard homebrew application format.
The NRO uses the custom `snake_icon.jpg` logo.

## Build on Windows

1. Install devkitPro using its [official Windows installer](https://devkitpro.org/wiki/Getting_Started).
2. In the devkitPro MSYS2 terminal, install the Switch toolchain and SDL2:

   ```sh
   pacman -S make switch-dev switch-sdl2
   ```

3. Open this project directory in that terminal and run:

   ```sh
   make
   ```

The output is `snake.nro`. Use your existing homebrew setup to run the NRO.

## Features

- Easy, medium, and hard speeds
- Solo play or a competitive mode against an AI snake; both compete for the same food
- A ten-level solo campaign: collect five fruits per level, with the snake speeding up each level
- Level 10 boss fight: survive the breach and collect more shared fruits than the boss within 90 seconds
- A “YOU WIN” intermission and fanfare between solo levels; press A to continue
- An animated “YOU DIED” result and descending loss cue when the player crashes
- An eleven-snake character roster with a unique spoken greeting for each snake; the selected snake speaks when confirmed, and music lowers during the greeting
- Character browsing previews each snake without interrupting or restarting its greeting
- The legendary Gold snake unlocks after clearing all ten levels, defeating the final boss, and collecting at least ten apples, bananas, berries, and starfruit in that campaign
- A Trophies screen tracks character unlocks, campaign levels cleared, lifetime fruit collected, high score, and the final boss victory
- Unlock contracts are cumulative and distinct; for example, Comet requires level 7, four apples, and seven bananas
- Random fruit pickups: bananas boost speed, berries block one crash, and starfruit adds a reserve life
- Two starting reserve lives, with up to five lives total; press A after a crash to respawn
- Persistent high score shown in the menu and result screens; stored on the SD card
- Seven distinct synthesized theme profiles, including cinematic, bell-like, ambient, bowed, driving, cosmic, and boss; note sequences, tempo, bass, chords, and rests randomize each launch
- A RANDOM music option rerolls its tune and synthesis profile whenever selected, plus music-off
- Ten distinct animated level scenes: forest fireflies, ocean ripples, drifting dune particles, alpine snowfall, and rising volcanic embers
- Runtime-generated textured arenas, directional snake sprites, and shaded fruit art using SDL2 only

## Controls

- Menu: D-pad, either stick, or arrow keys to navigate; left/right to change a setting
- Trophies: choose Trophies on the main menu; press A or B (Enter or Backspace) to return
- Controller A, Enter, or Space: choose the highlighted option
- Character select: left/right or the sticks to browse, A to select, B or Backspace to return
- During a game: D-pad, either stick, arrow keys, or WASD to steer
- During a game: press Joy-Con Plus or Minus to pause; choose Resume, Quit to Menu, or Change Character
- Pause menu: D-pad up/down to navigate, A to choose; Plus or Minus resumes
- After losing a life: A or Enter to respawn
- P: pause or resume when using a keyboard; Backspace resumes from the pause menu
- Escape: exit when using a keyboard

## NSP note

This project does not build an NSP. An NSP is an installable Nintendo title
package that requires Nintendo-authorized development tools and signing for
legitimate distribution. devkitPro/libnx produces homebrew artifacts such as
NRO; it does not provide authorized retail-title signing or NSP publishing.