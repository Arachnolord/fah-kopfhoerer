# Kopfhörer by FAH – Kopfhörer-Einstellungen in der Mac-Menüleiste

Für Kopfhörer, deren Einstellungen macOS nicht kennt: Die App erkennt den Kopfhörer, der gerade per Bluetooth am Mac
hängt, und bietet genau seine Einstellungen an – Hörmodi (Noise Cancelling, Ambient Aware, TalkThru), Equalizer,
Spatial Sound, Voice Aware, Tastenbelegung, Auto-Aus und alles Weitere, was die Hersteller-App am Handy kann.
Firmware-Updates gehören nicht dazu; die bleiben bei der Hersteller-App.

Inoffiziell. Nicht von JBL/Harman/Bose/Huawei/Sony/Samsung/Anker. Markennamen nur zur Angabe, mit welchen Geräten die
App funktioniert.

## ⬇️ Download

**[Kopfhörer by FAH herunterladen (ZIP, ca. 1 MB)](https://github.com/Arachnolord/fah-kopfhoerer/releases/latest/download/fah-kopfhoerer_release.zip)**

Alle Versionen: [Releases](https://github.com/Arachnolord/fah-kopfhoerer/releases) · für Macs mit Apple-Chip (M1 und neuer), ab macOS 14

## So sieht es aus

<img src="../docs/screenshots/1-panel.png" alt="Panel der Menüleisten-App" width="340"> &nbsp; <img src="../docs/screenshots/2-menueleiste.png" alt="Symbol in der Menüleiste" width="31">

Panel und Symbol in der Menüleiste (hier ohne verbundenen Kopfhörer).

## Erster Start

1. ZIP entpacken und **Kopfhörer by FAH.app** in „Programme“ ziehen.
2. Starten. Die App ist nicht von Apple notarisiert: Meldet macOS, dass sie sich nicht öffnen lässt, unter
   Systemeinstellungen → Datenschutz & Sicherheit ganz unten „Trotzdem öffnen“ wählen.
3. Bluetooth-Zugriff erlauben. Das Symbol erscheint oben in der Menüleiste; ein Klick öffnet das Panel für den
   Kopfhörer, über den gerade der Ton läuft.

## Unterstützt

| Familie | Modelle | Stand |
|---|---|---|
| JBL „bes“ | 40 Modelle, u. a. Live 670/675/770/775NC, Tune Beam/Buds, Tour Pro 2 | am Live 775NC geprüft |
| JBL „Protocol4“ | 35 Modelle, u. a. Tune 680/780/785NC, Live 680/780NC | aus JBLProtocol4 (MIT), dort am Tune 780NC geprüft |
| JBL „protocol3“ | 8 Modelle (Wave/Vibe/Tune Buds/Flex/Beam 2, Tune 255NC) | **ungeprüft** (Hinweis im Panel) |
| JBL Airoha („airoha“, „lea“) | 13 Modelle (u. a. Tune 775NC/777NC, Live Free 2, Tune 670/770NC) | **ungeprüft**; nur Grundfunktionen, kein EQ/Gesten |
| Bose BMAP | 21 Kopfhörer/Ohrhörer (QuietComfort, QC Ultra, QC35 …); Einstellungen erfragt die App beim Gerät | am QuietComfort Headphones geprüft |
| Huawei SPP | FreeClip, FreeBuds …; Einstellungen erfragt die App beim Gerät | am FreeClip geprüft |
| Sony MDR (V1/V2) | WH-1000XM2–XM6, WF-1000XM3–XM5, WF-C/SP, WI-…, LinkBuds, ULT WEAR; Hörmodus + Umgebungsstärke, EQ, Auto-Pause, Ausschalten | **ungeprüft** |
| Samsung Galaxy Buds | Buds+, Live, Pro, Buds2 … Buds4 Pro (nicht Buds 2019); Hörmodus, EQ-Voreinstellungen, Akku | **ungeprüft** |
| Anker Soundcore | ~40 Kopfhörer; Akku bei allen, Hörmodus nur bei der Grundform (Life Q30/Q35, Life Tune, Life P3 …) | **ungeprüft** |

## Gut zu wissen

- Jeder Treiber sendet nur Befehle aus einer festen Liste; Firmware, DFU, Sprachpakete und unbekannte Befehle werden
  verweigert. Werte im Panel stammen immer aus der Rückmeldung des Geräts.
- Der Kopfhörer nimmt nur eine Steuerverbindung an: Solange die App sie hält, kommt die Handy-App nicht dran (Ton ist
  nicht betroffen).

## Lizenzen

Der Protocol4-Teil stammt aus [JBLProtocol4](https://github.com/NeoHBz/JBLProtocol4) (MIT, © 2026 NeoHBz), siehe
[docs/LICENSE-JBLProtocol4.txt](../docs/LICENSE-JBLProtocol4.txt). Das Protokollwissen für Bose stützt sich auf
[bosectl](https://github.com/alabalag1/bosectl) (MIT), für Huawei auf [OpenFreebuds](https://github.com/melianmiko/OpenFreebuds)
(GPL-3.0), für Sony, Samsung und Soundcore auf Gadgetbridge (AGPL), SonyHeadphonesClient/MDR-Projekte (MIT),
GalaxyBudsClient (GPL-3.0) und OpenSCQ30 (GPL-3.0). Übernommen sind dort nur Fakten (Befehle, Produktkennungen), kein Code.

(c) 2026 Fabian Hammer – Alle Rechte vorbehalten.
