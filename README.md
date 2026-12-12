# Protein Editor

A browser-based sound editor for the **Waldorf Protein** wavetable synthesizer. It needs no installation and talks to the device directly over USB using Web MIDI.

> This is an unofficial tool and not a product of Waldorf Music.

**▶ Open the editor:** https://winihh.github.io/protein-editor/

## Features

- 93 controls for the two wavetable oscillators (Wavetable 1/2), voice mode (Poly/Mono/Legato), glide/chord, filter with filter type, three envelopes (as sliders), amp, flavour, two LFOs (with Free/Clocked and Voice/Global), arpeggiator (with mode Off/Arp/Seq), the modulation matrix (8 slots) and two effect slots (routing and type) plus seven effect parameters: drive amount, delay mix, feedback and time, reverb mix, time and color
- Built-in value names for wavetables, mod sources and targets, filter and FX types, chord, scale, LFO ratio, arp reset and pattern and more. Missing names can be taught under CC Table → Value names.
- Mapping Wizard that assigns each control to a MIDI CC once on the Protein
- Moving mapped controls on the device moves the controls in the app
- Name the slots of the modulation matrix (e.g. “Vibrato”)
- Backup file (.json) with mapping state, CC numbers and snapshots
- Preset selection 1–360 (Bank Select + Program Change)
- Save snapshots in the browser, export and import them as JSON
- Share sounds as a link (Snapshots → Share): whoever opens the link gets the sound as a snapshot and sends it to the Protein with “Load”
- Test keyboard (mouse or computer keyboard) with Hold, Panic button, MIDI monitor

## Requirements

- **Chrome or Edge** on Mac, Windows or Linux. Safari does not support Web MIDI.
- **iPad:** use a browser with Web MIDI support, e.g. **“Web MIDI Browser”** from the App Store, and connect the Protein via USB-C.
- Protein connected to the computer via USB-C
- Recommended: Protein firmware **1.03 or later**. Only from this version are list values and bipolar values handled properly via CC.

## Getting started

1. Open the editor and allow MIDI access.
2. Select “Protein” as output and input at the top. Set the MIDI channel to the Protein’s *Receive Channel*, or set Omni to On on the Protein.
3. Start the **Mapping Wizard**. For each parameter:
   - Briefly move the parameter on the Protein.
   - On the Protein, choose **Shift + Settings → Map CC**.
   - Click **“Send CC”** in the app.
4. Done. From now on every control with a light dot controls the Protein.

To store a sound on the device, press **Shift + Save** on the Protein.

## Why do I have to map?

The Protein has no fixed assignment of parameters to MIDI CCs out of the box. Each parameter is assigned to a CC on the device via “Map CC” (see the manual, appendix “MIDI Control Change Mapping”). The app suggests a free CC for every control. You can change the numbers in the **CC Table**.

## Standard layout

Important parameters use the CC numbers that many keyboards and controllers use by default:

| Parameter | CC |
|---|---|
| Cutoff | 74 |
| Resonance | 71 |
| Amp Env Attack / Decay / Release | 73 / 75 / 72 |
| Glide | 5 |
| Volume / Pan | 7 / 10 |
| LFO 1 Speed | 76 |
| Reverb Mix / Delay Mix | 91 / 93 |
| Delay Feedback / Delay Time | 35 / 54 |
| Drive Amount | 55 |
| Reverb Time / Reverb Color | 117 / 118 |

Note: In MPE mode the Protein uses CC 74 as the Y axis. If you play with an MPE controller, better move Cutoff to another number in the CC Table.

## Known limitations

- Continuous values are shown as CC values (0–127, bipolar −64…+63), not in Protein units.
- Mapped CCs only reach Layer A. In tests neither the selected layer nor other MIDI channels (Multi mode, Midi Split) changed this, so layers B–D cannot be edited with the editor.
- On the Protein the Amount (Dry/Wet) belongs to each effect, not to the FX slot. So there is no FX 1/FX 2 Amount, only Reverb Mix and Delay Mix.
- Only seven effect parameters have controls (drive; delay mix, feedback and time; reverb mix, time and color). They only work while that effect is set in FX 1 or FX 2; all other effect parameters are set on the Protein.
- Protein firmware issue: turning Drive Dry/Wet on the device also sends CC 93 (Delay Mix), so Dly Mix in the editor jumps along. Sending from the editor only changes Delay Dry/Wet, as it should.
- Sound dumps via SysEx are not supported because the format is not published.

## Use locally

Download `index.html` and open it in Chrome. The whole app is in this one file.

## Credits

Made by Winfrid Tiede with Claude.

## Support

Enjoying the editor? Buy me a coffee: [paypal.me/wini](https://paypal.me/wini)

This editor is an unofficial tool. Donations go to me, not to Waldorf Music.

## License

MIT, see [LICENSE](LICENSE).
