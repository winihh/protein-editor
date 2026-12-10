# Protein Editor

Ein Klang-Editor im Browser für den Wavetable-Synthesizer **Waldorf Protein**. Er läuft ohne Installation und spricht über Web MIDI per USB direkt mit dem Gerät.

> Dies ist ein inoffizielles Hilfsprogramm und kein Produkt von Waldorf Music.

**▶ Editor öffnen:** https://winihh.github.io/protein-editor/

## Funktionen

- 88 Regler für Oszillatoren, Voice-Modus (Poly/Mono/Legato), Glide/Chord, Filter mit Filtertyp, drei Hüllkurven (als Schieberegler), Amp, Flavour, zwei LFOs (mit Free/Clocked und Voice/Global), Arpeggiator (mit Modus Off/Arp/Seq), die Modulations-Matrix (8 Slots) und zwei Effekt-Slots (Routing, Typ und Amount)
- Mapping-Assistent, der jeden Regler einmal am Protein einem MIDI-CC zuordnet
- Gemappte Regler am Gerät bewegen die Regler in der App mit
- Slots der Modulations-Matrix benennen (z. B. „Vibrato“)
- „Namen anlernen“: Namen für Mod-Quellen, Mod-Ziele, FX-Typ, Filtertyp, Chord und Scale einmal am Gerät beibringen, danach stehen dort Namen statt Nummern
- Sicherungsdatei (.json) mit Mapping-Stand, CC-Nummern, Namen und Snapshots
- Preset-Wahl 1–360 (Bank Select + Program Change)
- Snapshots im Browser speichern, als JSON exportieren und importieren
- Testtastatur (Maus oder Computertastatur), Panic-Knopf, MIDI-Monitor

## Voraussetzungen

- **Chrome oder Edge** auf Mac, Windows oder Linux. Safari unterstützt kein Web MIDI.
- Protein per USB-C am Rechner
- Empfohlen: Protein-Firmware **1.03 oder neuer**. Erst ab dieser Version werden Listenwerte und bipolare Werte sauber über CC gesteuert.

## Erste Schritte

1. Den Editor öffnen und den MIDI-Zugriff erlauben.
2. Oben „Protein“ als Ausgang und Eingang wählen. Den MIDI-Kanal an den *Receive Channel* des Protein anpassen, oder am Protein Omni auf On stellen.
3. **Mapping-Assistent** starten. Für jeden Parameter:
   - Den Parameter am Protein kurz bewegen.
   - Am Protein **Shift + Settings → Map CC** wählen.
   - In der App **„CC senden“** klicken.
4. Fertig. Ab jetzt steuert jeder Regler mit hellem Punkt den Protein.

Zum Speichern eines Sounds im Gerät am Protein **Shift + Save** drücken.

## Warum muss man mappen?

Der Protein hat ab Werk keine feste Zuordnung von Parametern zu MIDI-CCs. Jeder Parameter wird am Gerät per „Map CC“ selbst einem CC zugewiesen (siehe Handbuch, Anhang „MIDI Control Change Mapping“). Die App schlägt für jeden Regler einen freien CC vor. In der **CC-Tabelle** kannst du die Nummern ändern.

## Standard-Belegung

Wichtige Parameter liegen auf den CC-Nummern, auf die viele Keyboards und Controller voreingestellt sind:

| Parameter | CC |
|---|---|
| Cutoff | 74 |
| Resonance | 71 |
| Amp Env Attack / Decay / Release | 73 / 75 / 72 |
| Glide | 5 |
| Volume / Pan | 7 / 10 |
| LFO 1 Speed | 76 |
| FX1 / FX2 Amount | 91 / 93 |

Hinweis: Im MPE-Modus nutzt der Protein CC 74 als Y-Achse. Wer mit einem MPE-Controller spielt, legt Cutoff in der CC-Tabelle besser auf eine andere Nummer.

## Bekannte Einschränkungen

- Werte erscheinen als CC-Wert (0–127, bipolar −64…+63) und nicht in Protein-Einheiten.
- Die Reihenfolge der Modulationsquellen, Modulationsziele, FX- und Filtertypen ist nicht dokumentiert. Ihre Namen lernst du mit „Namen anlernen“ einmal am Gerät an.
- Es ist nicht dokumentiert, ob ein Mapping für alle Layer gilt oder nur für den gewählten.
- Die einzelnen Effekt-Parameter (z. B. Reverb Time, Delay Feedback) haben keine eigenen Regler. Sie werden am Protein eingestellt.
- Sound-Dumps per SysEx werden nicht unterstützt, weil das Format nicht veröffentlicht ist.

## Lokal nutzen

`index.html` herunterladen und in Chrome öffnen. Die ganze App steckt in dieser einen Datei.

## Credits

Made by Winfrid Tiede with Claude.

## Unterstützen

☕ Gefällt dir der Editor? Spendier mir einen Kaffee: [paypal.me/wini](https://paypal.me/wini)

Der Editor ist ein inoffizielles Hilfsprogramm. Spenden gehen an mich, nicht an Waldorf Music.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
