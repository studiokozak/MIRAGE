<p align="center">
  <img src="Screenshots/Studio_Kozak.png" width="500">
</p>

<h1 align="center">MIRAGE</h1>

<p align="center"><em>Keep the tone. Blur the shape.</em></p>

<p align="center">
  <img src="Screenshots/MIRAGE.png" alt="MIRAGE">
</p>

<h2 align="center"><a href="https://github.com/studiokozak/MIRAGE/releases/latest">Download Latest Release</a></h2>

---

## Overview

MIRAGE keeps the tone of your sound exactly as it is, but blurs its shape.

Every frequency stays at the same level, so the sound keeps its colour, its brightness and its weight. What changes is the way the sound moves in time. Attacks become softer, sharp edges melt, notes turn into a haze, and two identical channels can become two different ones.

Used lightly, MIRAGE softens harsh sounds and adds a gentle sense of width. Pushed further, it turns any sound into a frozen, smeared ghost of itself.

MIRAGE works in two ways.

- In **Random** mode, the blur changes constantly. The sound feels alive and moving, a little like a freeze effect that never stops evolving.
- In **Frozen** mode, the blur is fixed. The same settings always give exactly the same sound, which is ideal for widening a track or for bouncing and recalling a mix.

---

## What's new in version 1.1

- The **SAVE** button is replaced by a **☰** menu with **Overwrite**, **Save As...** and **Preset Manager**, so you can no longer overwrite a preset by accident.

---

## What you can do with MIRAGE

- Soften drums, plucks or percussion that sound too sharp
- Turn pads, keys and guitars into soft, floating textures
- Make a mono sound wide, without adding reverb or delay
- Make two doubled parts sound less identical
- Create ambient washes and frozen, dreamy effects
- Take the hard edge off bright synths and samples
- Blend the effect in gently with the **MIX** knob, for a subtle result

---

## Features

- Two blur modes, **Random** (moving) and **Frozen** (fixed and repeatable)
- 999 different blur patterns in Frozen mode
- **FFT SIZE** to choose between a short, grainy blur and a long, smooth one
- **LOW PROTECT** to keep your bass and kick solid
- **Linked** or **Decorrelated** stereo, to keep the stereo image or widen it
- **MIX** and **OUTPUT** controls
- Input and output meters
- Stereo correlation meter, to check how your sound behaves in mono
- Preset manager with folders, A/B comparison and 8 factory presets
- Resizable window
- macOS (Apple Silicon and Intel), Windows and Linux

---

## Controls

All knobs work the same way.

- **Drag up or down** to turn a knob.
- **Hold Shift while dragging** for fine adjustment.
- **Use the mouse wheel** over a knob to change it step by step.
- **Double-click** a knob to type a value. Press Enter to confirm, or Esc to cancel.
- **Cmd-click** (Mac) or **Ctrl-click** (Windows, Linux) a knob to reset it.

When you move a control, its name and value appear for a moment in the **MIRAGE** display in the middle of the panel.

### IN

Shows the level coming into MIRAGE, for the left and right channels.

The meter turns yellow near the top and red if the signal clips. The red light stays on so you don't miss it. **Click the meter** to reset it.

### AMOUNT

Sets how strong the blur is.

- At **0 %**, the sound passes through unchanged.
- Around **20 to 40 %**, the sound gets slightly softer and smoother.
- At **100 %**, the sound is fully blurred.

### SEED

In **Frozen** mode, the SEED chooses one of 999 different blur patterns. Each one gives a slightly different character. Try several and keep the one you like.

- Click **◀** or **▶** to go to the previous or next pattern. Hold the button to move faster.
- Use the mouse wheel over the display or the buttons.
- Double-click the display to type a number.
- Cmd-click or Ctrl-click the display to go back to 1.

In **Random** mode, the display shows **rnd** and the SEED is not used. Your choice is kept for when you go back to Frozen.

### MODE

Chooses how the blur behaves. Click the button, or click directly on the light of the mode you want.

- **RANDOM** makes the blur move all the time. It works best for textures, pads and ambient effects.
- **FROZEN** keeps the blur the same. It works best for stereo widening, and when you want exactly the same result every time you play or bounce your song.

### LOW PROTECT

Keeps the low end clean and untouched below the frequency you choose, from **OFF** up to **2 kHz**.

Use it to keep your kick and bass punchy and centred while the rest of the sound is blurred. Around **100 to 200 Hz** is a good starting point on a full mix or on a wide stereo effect.

### FFT SIZE

Chooses the length of the blur. Click one of the four marks around the knob, drag the knob, or click it to go to the next value.

- **512** gives a short blur. Attacks stay close to where they were, and the sound becomes grainy.
- **1024** and **2048** give a balanced blur, good for most sounds.
- **4096** gives a long, smooth blur, close to a soft wash or a freeze effect.

### LATENCY

Shows the small delay that MIRAGE adds, in milliseconds. Longer FFT sizes add more delay.

Your DAW compensates for it automatically, so your track stays in time with the rest of the song. If you play live through MIRAGE, choose a smaller FFT SIZE.

### MIRAGE display

Shows **MIRAGE** most of the time. When you move a control or load a preset, it shows its name and value for a moment.

### CORRELATION

Shows how your sound will behave when played in mono.

- When the lights are on the **right (+1)**, left and right are very similar. The sound is safe in mono.
- When the lights are around the **centre (0)**, the sound is very wide.
- When the lights are on the **left (−1)**, left and right cancel each other out. The sound may get thinner or quieter in mono.

Keep an eye on it when using **DECORR.** stereo.

### STEREO

Chooses how the left and right channels are blurred. Click the button, or click directly on the light you want.

- With **LINKED**, both channels are blurred the same way. Your stereo image stays the same, and the sound stays safe in mono.
- With **DECORR.**, each channel is blurred differently. The sound spreads out and becomes wider, even if it was mono to begin with.

### MIX

Blends the blurred sound with your original sound.

- At **100 %**, you only hear the blurred sound.
- Between **30 and 50 %**, the original sound keeps its definition, with a soft blurred layer around it.

### OUTPUT

Adjusts the output level, from −24 to +24 dB.

### OUT

Shows the level coming out of MIRAGE. It works like the **IN** meter.

### POWER

Turns MIRAGE on or off, so you can compare with the original sound.

---

## Presets

![Preset manager](Screenshots/MIRAGE_Presets.png)

### Preset bar

The bar at the top of the window gives quick access to your presets.

- Click **◀** or **▶** to load the previous or next preset.
- Click the **preset name** to open or close the preset manager.
- The word on the right of the name shows where the preset comes from. It can be **FACTORY**, the name of one of your folders, or **USER**.
- An asterisk (**\***) after the name means you have changed the settings since loading the preset.
- The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset and names it, so you always know what you replace (it is greyed out for a factory preset). **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.

### A/B comparison

MIRAGE holds two sets of settings, **A** and **B**, so you can compare two ideas.

- Click **A** or **B** to switch between them.
- Click **A>B** to copy the current settings to the other side (it shows **B>A** when you are on B).

### Preset manager

The preset manager opens over the panel when you click the preset name.

**Folders, on the left**

- **Factory** contains the 8 factory presets. They can't be changed or deleted.
- **Unsorted** contains the presets you saved outside of any folder.
- Below, you'll find your own folders.
- Use **New**, **Rename** and **Delete** to manage your folders.

**Presets, on the right**

- **Double-click** a preset to load it, or select it and press **Enter**.
- Use the **arrow keys** to move through the list, and the **mouse wheel** to scroll.
- **Drag a preset onto a folder** to move it there.
- **Save** saves your changes into the selected preset. **Save As...** saves them under a new name.
- **Rename** and **Delete** work on the selected preset. To delete, click **Delete** once, then click it again within 3 seconds to confirm.
- **Show in Finder** (Show in Explorer on Windows, Show Folder on Linux) opens your preset folder on your computer.
- Press **Esc** or click **✕** to close the manager.

The **OUTPUT** level and the **POWER** button are not saved in presets. Your levels and your on/off state stay the same while you browse.

### Factory presets

| Preset | What it does |
|---|---|
| **Init** | The starting point, with a full, moving blur |
| **Subtle Haze** | A light, soft blur blended with the original sound |
| **Transient Smear** | Softens and smears attacks. Great on drums and plucks |
| **Full Scramble** | A long, fully blurred wash |
| **Wide Decorrelator** | Widens the stereo image while keeping the low end solid |
| **Frozen Wash** | A smooth, frozen, dreamy texture |
| **Ghost Stereo** | A wide, ghostly stereo blur with a solid low end |
| **Phase Grit** | A short, grainy blur with a rough texture |

The factory presets also appear in your DAW's own preset menu.

### Where your presets are stored

Each preset is a small file, and each folder is a real folder on your computer. You can back them up, copy them to another computer or share them with friends.

- **macOS**: `~/Library/Audio/Presets/Studio Kozak/MIRAGE`
- **Windows**: `%APPDATA%\Studio Kozak\MIRAGE\Presets`
- **Linux**: `~/.config/Studio Kozak/MIRAGE/Presets`

### Typing in Reaper

In Reaper, the keys you type may go to Reaper instead of MIRAGE (for example when you type a preset name or a value).

To fix this, click the **+** button at the top of the plugin window and choose **Send all keyboard input to plug-in**.

---

## Window size

Drag the bottom-right corner of the window to make it bigger or smaller, from 75 % to 200 %.

MIRAGE remembers the size in your project.

---

## Philosophy

Most effects change the level, the tone or the space around the sound. MIRAGE keeps all of that and changes something else, the outline of the sound.

A note keeps its colour but loses its edges. A drum keeps its weight but loses its snap. A mono sound opens up into a wide image.

The result can be barely noticeable, like a soft-focus lens, or completely transformed. A handful of controls are enough to find it. You choose how much, which pattern, how long, and what to keep untouched.

---

## System Requirements

### macOS

- macOS 11 (Big Sur) or later
- Apple Silicon or Intel Mac
- A DAW that supports VST3 or AU plugins

### Windows

- Windows 10 or later, 64-bit
- A DAW that supports VST3 plugins

### Linux

- 64-bit Linux (built on Ubuntu 22.04, should work on Ubuntu 22.04 or later and other recent distributions)
- A DAW that supports VST3 or LV2 plugins (Reaper, Bitwig, Ardour, Carla...)

---

## Installation

Download the file for your system from the [latest release](https://github.com/studiokozak/MIRAGE/releases/latest) and unzip it.

### macOS

1. Copy `MIRAGE.vst3` into `~/Library/Audio/Plug-Ins/VST3/`
2. Copy `MIRAGE.component` into `~/Library/Audio/Plug-Ins/Components/`
3. Restart your DAW.

### Windows

1. Copy `MIRAGE.vst3` into `C:\Program Files\Common Files\VST3\`
2. Restart your DAW.

### Linux

1. Copy `MIRAGE.vst3` into `~/.vst3/`
2. Copy `MIRAGE.lv2` into `~/.lv2/`
3. Restart your DAW.

---

## macOS Security

MIRAGE is not signed with an Apple developer certificate, so macOS may block it the first time.

If your DAW does not find MIRAGE, or says it is damaged, open **System Settings → Privacy & Security** and click **Allow Anyway**.

If that doesn't work, open the **Terminal** app and paste these two commands, one at a time.

```bash
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/MIRAGE.vst3
```

```bash
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/MIRAGE.component
```

Then restart your DAW.

---

## License

MIRAGE is **free**. You can use it in your personal and commercial music.

Please don't sell it, include it in another product or share the download elsewhere without asking me first. The full terms are in `LICENSE.txt`, inside the download.

VST is a registered trademark of Steinberg Media Technologies GmbH.

---

## Notes

- **Random** mode sounds slightly different every time you play. If you need exactly the same result each time, use **Frozen** mode.
- A very wide sound (**DECORR.** stereo) can lose some level when played in mono. Check the **CORRELATION** meter, and use **LOW PROTECT** to keep the low end solid.
- MIRAGE adds a small delay. Your DAW compensates for it, but for live playing, choose a smaller **FFT SIZE**.

---

Hope you enjoy MIRAGE.

*Stéphan (Studio Kozak)*
