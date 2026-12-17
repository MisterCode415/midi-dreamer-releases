# Lionleaf Companion

Make melodies with MIDI Lab, design sounds with MIDI Dreamer, and audition them from your AI assistant or DAW.

[Download the latest release](https://github.com/MisterCode415/midi-dreamer-releases/releases/latest) · [All releases](https://github.com/MisterCode415/midi-dreamer-releases/releases)

## Install on Mac

Requires macOS 13 or later on Apple Silicon or Intel and a VST3 host for the instruments. Download the signed and notarized .pkg from Releases. The automatically generated source archives only contain this download guide.

1. Run the installer and open **Lionleaf Companion** in Applications. Leave the app in Applications so your AI client and login service can find it.
2. Close your DAW and select **Install plugins**. Reopen the DAW and rescan VST3 instruments. Choose MIDI Lab for clips and MIDI Dreamer for a standalone synth instrument.
3. To use AI tools, close your installed Claude Desktop, Claude Code or Codex client, choose **Connect** in Companion, then reopen that client and approve the tools when prompted.
4. Choose **Open MIDI Lab** to browse your library.

The installer includes the runtime. You do not need to install Node or use Terminal. AI clients and a DAW are separate downloads.

## Try it

> Compose an eight-bar progressive house hook in A minor at 124 BPM and send it to MIDI Lab. Design a warm saw pluck, render it over the hook, and compare three variations before saving the best one as a new preset.

## Local storage

The local library runs at login on 127.0.0.1 port 4317. The **Data folder** holds the library and backups for fresh installs. The plugins can recall cached sounds offline. Connecting a client updates its MIDI Lab MCP settings and backs up existing settings first. AI requests and tool results are handled by the connected client.
