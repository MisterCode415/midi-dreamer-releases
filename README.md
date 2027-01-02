# Lionleaf Companion

An audio suite built to work alongside language models. Write a whole song in Mane, our own DAW, or use the plugins in yours: synths, drums, a sampler, a guitar rig, a vocal chain, mixing and mastering. Work by hand, or ask your AI assistant.

[Download the latest release](https://github.com/MisterCode415/midi-dreamer-releases/releases/latest) · [All releases](https://github.com/MisterCode415/midi-dreamer-releases/releases) · [Hear it](https://lionleaf.tech/products/midi-dreamer.html) · [Read the guides](https://lionleaf.tech/products/midi-dreamer/docs)

## Install on Mac

Requires macOS 13 or later on Apple Silicon or Intel and a VST3 host for the plugins. Download the signed and notarized .pkg from Releases. The automatically generated source archives only contain this guide.

1. Run the installer and open **Lionleaf Companion** in Applications. Leave the app in Applications so your AI client and login service can find it.
2. Close your DAW and select **Install all** for every plugin and the Mane app, or **Install** beside the ones you want. Reopen the DAW and rescan VST3 plugins.
3. To use AI tools, close your installed Claude Desktop, Claude Code, Codex or Antigravity client, choose **Connect** in Companion, then reopen that client and approve the tools when prompted.
4. Choose **Open MIDI Lab** to browse your library.

The installer includes the runtime. You do not need to install Node or use Terminal. AI clients and a DAW are separate downloads.

To update, run the new installer, then open Companion with your DAW closed and select **Update all**.

## Install on Windows

The Windows version is a beta for 64-bit Windows 10 or later. Download the Setup.exe from Releases. It isn't signed yet, so Windows may warn about an unknown publisher: choose **More info**, then **Run anyway**. Tick the plugins you want. Mane is in the Start menu afterwards.

## What is included

| Plugin | What it does |
|---|---|
| **Lionleaf Mane** | A DAW you can play by hand or talk to. Record, write, arrange, mix and bounce a song. |
| **MIDI Lab** | Holds the clips your assistant writes. Audition them at the project tempo and drag them to a track. |
| **MIDI Dreamer** | A synth that also plays recordings, pictures, film and live input, and opens Serum presets. |
| **Lionleaf AmonRa** | A synth you play by moving in front of your webcam. |
| **Lionleaf Slice** | A sampler that cuts a loop into its hits and rearranges them. |
| **Lionleaf Pounce** | A drum machine that makes its drums from scratch, or sorts your sample folders and rolls kits from them. |
| **Lionleaf Maw** | A guitar rig, from clean to very heavy. |
| **Lionleaf Growl** | Distortion for guitar, bass and synths. |
| **Lionleaf Eko** | Delay and space. |
| **Lionleaf Vox** | A vocal chain that fits itself to the singer. |
| **Lionleaf Adapt** | An EQ you can draw on, as a separate effect or built into Dreamer. |
| **Lionleaf Duck Hunter** | Makes room between tracks. |
| **Lionleaf Finish** | A mastering chain with a true peak limiter. |

Each one has [its own guide](https://lionleaf.tech/products/midi-dreamer/docs).

## Play Dreamer with a guitar

Any source that plays one note at a time works best, such as a guitar, a voice or a trumpet on a mic. Dreamer follows notes from a guitar's low E up four octaves.

1. Put MIDI Dreamer on an instrument track and the guitar on an audio track.
2. Send the guitar to Dreamer's Sidechain input. In Ableton Live, choose the guitar track in the Sidechain section of the device. In REAPER, send the guitar track to Dreamer's track on spare channels and connect them to the Sidechain inputs in the pin connector.
3. Click **Guitar: Off** at the top of Dreamer. A small panel opens. **Notes** waits for the pitch, about 10 ms on the high strings and up to 30 ms on the low E. **Fast** starts right on the pick and then corrects the pitch. **Poly** is experimental and plays several notes at once. It suits riffs and ringing arpeggios better than strummed chords.
4. Set **Sensitivity** so your softest picks cross the line on the meter and string noise does not.
5. To stay in key, choose a key and scale under **Auto-tune**. **Retune** sets how fast notes are pulled in. Slower keeps more of your vibrato and bends.

Click **In** at the bottom left to see the input, the note and what it moves. To let the input turn a knob, right-click the knob and pick a source: level, brightness, attack or pitch. Level, brightness and attack also work with chords, drums and full tracks.

## Cut up a loop with Slice

1. Load Lionleaf Slice on an instrument track and drop a WAV, AIFF, FLAC, MP3 or M4A file on it.
2. Set **Sensitivity** until the markers sit on the hits you want. Drag a marker to move it, double-click to add one.
3. Play the slices from C1 up, or set **Keys play** to Kit, Keys or Loop. **Play** runs the whole loop.
4. Press **Shake up**, **Shake alike**, **Stutter**, **Flip** or the other Rearrange buttons for a new loop. Undo takes back each press.
5. Drag **Stems**, **Loop**, **Slice** or **MIDI** onto a track.

Kicks, snares, hats, pitched sounds and the rest each play through a lane with its own EQ, saturation, compressor and sends.

## Play a picture or a film

Click **Sketch** in Dreamer and add an image or a video, then hold a note. Trim a clip to the part you like, mask one area of the picture, and use **Crossfade** if the loop restarts too hard. Click **Play on keys** and every note plays the picture or video from its start, with up to 2,048 sine waves.

## Play any recording

Open the **Spectral** page in Dreamer. Press **Load a sound**, or pick one of the six built-in sounds, turn up **Mix** and set **Play** to Loop. Dreamer takes the recording's own pitch out, so it plays in tune on every key. [More in the guide](https://lionleaf.tech/products/midi-dreamer/dreamer#spectral).

## Bring Serum presets

Click **Import** in Dreamer and pick .fxp or .SerumPreset files, or a whole folder, or drop them on the window. The result is a translation and not a copy, and after a single import a message lists what changed. [See what carries over](https://lionleaf.tech/products/midi-dreamer/dreamer#serum-presets). Serum is made by Xfer Records, which has no part in Dreamer.

## Try it with your assistant

> Compose an eight-bar progressive house hook in A minor at 124 BPM and send it to MIDI Lab. Design a warm saw pluck, render it over the hook, and compare three variations before saving the best one as a new preset.

> Look at the groups in the sampler. Tell me what each one is, put any vocal chops in a lane called Voice, and give that lane some reverb.

## If something is not working

- **A plugin does not show up.** Check that you pressed its install button in Companion, then rescan VST3 plugins in your DAW.
- **Save failed in Dreamer.** Install the latest Companion and open it once. The local library may still be running an older version.
- **Crackles with many tracks.** Set Quality to High or Universal.
- **The guitar does not trigger notes.** Click **In** in Dreamer. If nothing moves, the sidechain is not routed yet. If it moves but nothing plays, raise Sensitivity in the Guitar panel.

## Local storage

The local library runs at login on 127.0.0.1 port 4317. The **Data folder** holds the library and backups for fresh installs. The plugins can recall cached sounds offline. Connecting a client updates its MIDI Lab MCP settings and backs up existing settings first. AI requests and tool results are handled by the connected client.
