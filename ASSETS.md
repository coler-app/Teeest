# Sakinah World — asset credits

## Original world and artwork

The mosque geometry, minarets, domes, court, streets, garden beds, doors, lamps, human meshes, cloth deformation, interaction system, HUD identity, map art and animations are authored for this project. The souk shopfront, arch-front, portal, sky, palm, hedge, cotton and prayer-rug source images in `art/` are generated architectural / material assets. They are used as textures on geometry, not a background replacement for the game. The APK includes optimized derivatives, so gameplay does not depend on the original PNGs.

## Photographic materials

Poly Haven: **Marble 01** and **Large Sandstone Blocks 01**, distributed under CC0. The courtyard floor is a color-adjusted, tiled derivative of Marble 01. The source material pages are:

- https://polyhaven.com/a/marble_01
- https://polyhaven.com/a/large_sandstone_blocks_01
- License: https://polyhaven.com/license

## Audio

- **Beautiful adhan.ogg** — Adam-synagda, 1 May 2022. The file's author dedicated the recording to the public domain under **CC0 1.0**. The recording is included unmodified as `app/src/main/assets/world/adhan.ogg`. Source: https://commons.wikimedia.org/wiki/File:Beautiful_adhan.ogg . Dedication: https://creativecommons.org/publicdomain/zero/1.0/ .
- **Surat Al-Fatiha** — recitation by **Mishary Rashid Alafasy**, obtained from QuranicAudio. Source recording: https://download.quranicaudio.com/quran/mishaari_raashid_al_3afaasee/001.mp3 . Included with its original metadata. No open-content license is asserted for this recording; review the distributor's permissions for your intended redistribution or commercial release. You may supply a separately licensed recording at `app/src/main/assets/world/audio/fatiha.mp3`; the standing phase reads its actual duration.
- Wind, footsteps, birds and water are synthesized locally through the Web Audio API. The Adhan and Al-Fatihah are authentic recorded voices, not generated speech.

## Engine and icon

- **Three.js r160** and its Reflector example: MIT license. See `app/src/main/assets/world/THREE_LICENSE`. Reflector is adapted to the bundled global engine and to a low-resolution, single-sample mobile reflection target.
- Launcher mosque symbol: **Google Material Symbols**, Apache License 2.0, obtained via Iconify. The in-game rosette, control icons and map graphics are drawn programmatically / with original inline vector paths.
