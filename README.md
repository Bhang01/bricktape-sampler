# BrickTape Sampler

**A groovebox and sampler for the TrimUI Brick: an 8-track step sequencer, 16 performance effects, resampling, 9 kits, a 4-band multiband effects engine, chopping and on-device stem separation.**

Program beats with 6 pages and song mode, play them live through 16 performance effects, load, record or resample sounds, chop them, split songs into vocals / drums / bass / other, and render the results to WAV or MP3. One native program, nothing else to install.

> **Requires Knulli.** BrickTape Sampler runs only on a TrimUI Brick with the **Knulli** firmware installed, from Knulli's *Ports* menu. It does not run on the stock TrimUI OS.

## Download

**[⬇ Download the latest version](https://github.com/Bhang01/bricktape-sampler/releases/latest)** — this link always opens the newest release. Get the file ending in `_Knulli_TrimUI_Brick.zip` from the release's **Assets** (the current one is `BrickTape_Sampler_v1.15.0-beta_Knulli_TrimUI_Brick.zip`). Older versions are on the [Releases page](https://github.com/Bhang01/bricktape-sampler/releases).

### What's new in 1.15.0 beta
- **SONG tab** right after SEQ: chain pages A–F, see the whole song with a timeline, save and load named songs.
- **MIDI that talks both ways:** send MIDI clock or follow another device's clock, notes out from pads and the sequencer, one channel or a channel per track, MIDI thru between devices, program change picks the page.
- **USB audio out from any page** (*menu → MIDI & USB AUDIO OUT → Play to*).
- **Loudness screen** (MIXER → L2/R2): LUFS, true peak, RMS, LRA and more, with a **green / yellow / red** view of where it clips.
- **Name your mixer tracks**, and **reorder the master effects** (EQ, compressor, clipper and more).
- From 1.14: hear WAV, MP3 and FLAC sounds before you load them, and no more freezing on long MP3s.
- Full notes: [v1.15.0-beta release](https://github.com/Bhang01/bricktape-sampler/releases/tag/v1.15.0-beta).

## Install

**Updating from 1.12, 1.13 or 1.14:** only 2 files change. Open the downloaded zip, go into **roms → ports → bricktape**, and drag **`bricktape`** and **`README.md`** into the same folder on the Brick's SD card (the card is called **SHARE**), choosing **Replace**. Your projects, samples and kits stay as they are.

**First install, or updating from 1.6.4:**
1. Unzip the release on your computer.
2. Copy its `roms` folder onto the SD card's share partition (the one with the `roms` folder), **merging** it with the `roms` folder already there — don't replace that folder, or your other games and apps on the card would be removed. On a **Mac**, hold **Option** while you drag, then click **Merge**. On **Windows**, a plain drag merges the folders.
3. On the Brick, open **Ports → BrickTape Sampler**. If it isn't listed: *Main menu → Game settings → Update gamelists*.
4. Press each button once on the first-launch setup screen (and the PLAY button when asked), then put your samples in `roms/ports/bricktape/samples/My Sounds/`.

Quit with **SELECT + START**, the START menu, or HOTKEY + START.

## Highlights

- **New in 1.15:** a SONG tab, two-way MIDI (clock send / follow, notes out, thru), USB audio out from any page, a loudness screen with a clipping view, named mixer tracks, reorderable master effects
- **New in 1.14:** sound previews in the *Load into pad* browser for WAV, MP3 and FLAC (L2 replays, R2 on/off), and previews no longer freeze the screen
- **New in 1.13:** resample the internal audio (free or 1–16 bars, on the beat) and a record window for the built-in mic, USB or resample; four chop modes (Grid, Bars up to 64, Threshold, Lazy) each with its own settings; explode chops onto any track and pad; copy / paste / delete pads; autosave; a SYNTHWAVE visual with a dancer who dances to the tempo. Fixes: CHOP settings, instruments drifting off the beat after a page change, an older session opening after quitting
- An 8-track step sequencer with 6 pages (A–F), song mode and named songs, randomize from real dance rhythms, mute / solo per pad
- **PLAY FX:** 16 performance effects on Y X A B — glitch, repeat, stutter roll, reverse, scratch, tape stop, backspin, DJ filters, talk box, gater, bitcrush, jet flanger, pitch delay, reverb throw, noise riser — playable on the VISUAL page too
- **9 kits made for BrickTape** (Techno, Ambient, Lo-Fi, House, Trap, Drum & Bass, Synthwave, Jungle, Breakbeat) and a KITS page with sound preview
- Parameter locks on any step, effects on every pad, a mixer, presets and a DELAY tab with 15 kinds of echo
- 64 pads in 8 banks, played on the D-pad and A / B / X / Y; USB MIDI keyboard support
- Grid, bars, threshold and lazy chopping, with chops exploded onto any track in one press
- Stem separation on the Brick itself (Deezer's Spleeter 4-stems model, MIT)
- Repitch, time-stretch and tempo-following warp; tap tempo and BPM detection
- 4-band multiband FX: per-band speed, beat repeat, granular, drive, bitcrush, compression, auto pan, delay, reverb
- Amp sims and cabinets, phaser, flanger, chorus, rotary, ring mod, resonator, trance gate, noise textures, multimode filter
- VERB: a big shimmer reverb with freeze
- Classic-sampler character, SP-404-style Lo-Fi and Tape, master EQ, compressor, clipper and limiter
- Clean mic recording, USB audio in and out (low latency), projects, rendering and master recording, audio-reactive visuals

## Manual

The full manual ships inside the app folder as `roms/ports/bricktape/README.md`; its *What's new* sections cover every version.

## Problems?

Open an issue and attach `roms/ports/bricktape/log.txt`.

## Licence

BrickTape Sampler is MIT licensed. Third-party components (Spleeter model, shine MP3 encoder, dr_libs, fonts, SDL2) and their licences are listed in the source zip attached to each release.
