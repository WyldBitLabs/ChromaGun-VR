# ChromaGun VR

Kostenlose, inoffizielle OpenXR-Mod für das erste [ChromaGun auf Steam](https://store.steampowered.com/app/408650/ChromaGun/) · Öffentliche Beta **0.1.2** · [English](README.md)

**[ChromaGunVR-0.1.2.zip herunterladen](https://github.com/WyldBitLabs/ChromaGun-VR/releases/download/v0.1.2/ChromaGunVR-0.1.2.zip)** · [Veröffentlichung](https://github.com/WyldBitLabs/ChromaGun-VR/releases/tag/v0.1.2) · [Installation](#installation) · [Steuerung](#steuerung) · [VR-Einstellungen](#vr-einstellungen)

Färbe eine Wand ein, um gleichfarbige Droiden anzulocken. In VR kannst du mit der rechten Hand schon auf die nächste Wand zielen und gleichzeitig einem Droiden mit dem Blick folgen. Schieße erst Rot und dann Blau auf dieselbe Fläche, um Violett zu mischen.

| Droiden einfärben | Rot + Blau = Violett | Hände einstellen |
|:---:|:---:|:---:|
| [![Ein roter Schuss trifft einen schwebenden Droiden vor bunten Wänden](https://github.com/WyldBitLabs/ChromaGun-VR/raw/7e1b67f86213a88658df1f130560a7b2e7075b6f/hands.png)](hands.png) | [![Ein roter Treffer färbt einen blauen Droiden violett](https://github.com/WyldBitLabs/ChromaGun-VR/raw/7e1b67f86213a88658df1f130560a7b2e7075b6f/mixing.png)](mixing.png) | [![Handgröße und Ausrichtung](einstellungen.png)](einstellungen.png) |

*Die VR-Spielbilder wurden mit simulierten Controllern aufgenommen und für die Anzeige am Monitor aufgehellt.*

## Installation

Du brauchst die Windows-Version des ersten Teils, eine OpenXR-Brille und zwei VR-Controller. Das Spiel läuft mit 32 Bit und Direct3D 11. Die ZIP enthält den passenden Loader und die OpenXR-Brücke.

1. Schließe das Spiel. Klicke in deiner Steam-Bibliothek mit rechts auf **ChromaGun → Verwalten → Lokale Dateien durchsuchen**.
2. Bei einer frischen Installation den **Inhalt** von [ChromaGunVR-0.1.2.zip](https://github.com/WyldBitLabs/ChromaGun-VR/releases/download/v0.1.2/ChromaGunVR-0.1.2.zip) direkt neben `chromagun.exe` entpacken. Dort sollten danach der Ordner `BepInEx` und die Datei `winhttp.dll` liegen. Die von GitHub erzeugten Archive mit der Bezeichnung *Source code* enthalten die Anleitungen und Bilder.
3. Brille und Controller verbinden, in Steam **Spielen** wählen und das Spielfenster im Vordergrund lassen. Du brauchst keine Startoptionen. Schau geradeaus und drücke beide Sticks gleichzeitig, um die Sicht zu zentrieren.
4. Zeige auf die Schrift im Menü und drücke den rechten Trigger. Geh zur Waffe, um sie aufzunehmen. Die Farbauswahl schaltet das Spiel später frei.

<details>
<summary>BepInEx oder andere Mods sind bereits installiert?</summary>

Behalte deine vorhandenen Dateien. Bei BepInEx 5 x86 den Ordner `BepInEx\plugins\ChromaGunVR` an die entsprechende Stelle kopieren und diese drei Einträge in `BepInEx\config\BepInEx.cfg` prüfen. Der übliche Einstiegspunkt von BepInEx kann hier zum Absturz führen. Prüfe vor Änderungen am gemeinsam genutzten Loader die Verträglichkeit mit deinen anderen Mods.

```ini
[Preloader.Entrypoint]
Assembly = Assembly-CSharp.dll
Type = InitApplication
Method = Awake
```

</details>

## Steuerung

| Touch-Controller | Aktion |
|---|---|
| Linker Stick / linker Trigger | In Blickrichtung gehen / zum langsamen Gehen halten |
| Rechter Stick | In 30°-Schritten drehen, wahlweise fließend |
| Rechte Hand / rechter Trigger | Zielen / schießen oder Menüpunkt auswählen |
| **B** / **X** / **Y** | **Rot** / **Blau** / **Gelb** |
| Rechter Griff | Farbe wechseln |
| A | Springen oder Menüauswahl bestätigen |
| Linker Griff | Pausieren oder weiterspielen |
| Y in der Pause | VR-Einstellungen öffnen |
| Beide Sticktasten | Neu zentrieren |
| B im Menü | Zurück |

## VR-Einstellungen

Drücke in einer Kammer **linker Griff → Y**. Mit dem rechten Trigger änderst du einen Wert. Halte **X** für die Spielvorschau oder **Y** für die Menüvorschau. Lass los, um weiter einzustellen.

- **Hände** regelt die Größe beider Hände unabhängig von der Waffe. Die Vorgabe ist 120 %. Die linke Hand folgt dem Griff. Du kannst sie in 3°-Schritten neigen, schwenken und rollen.
- **Waffe** regelt Waffengröße, Griffversatz, Zielstrahl und Drehung. **Zeiger** regelt Strahlfarbe, Dicke, Zielpunkt und Neigung.
- **Kamera** regelt Weltgröße, Höhe, Abstand und Gehtempo. **Bild** regelt Qualität, Auflösung pro Auge, Menügröße und Abstand.
- **System** regelt VR-Start, Leinwandmodus und Bildausrichtung. Änderungen werden automatisch in `BepInEx\config\ChromaGunVR.json` gespeichert.

**Hilfe.** F8 zentriert die Sicht. F9 beendet VR oder startet einen neuen Verbindungsversuch. F2 spiegelt die Leinwand vertikal, F3 das gesamte VR-Bild. F4 schaltet den Leinwandmodus um. Für den Monitorbetrieb **VR beim Start** ausschalten. Zum Entfernen der Mod bei geschlossenem Spiel den Ordner `BepInEx\plugins\ChromaGunVR` aus dem Spielordner verschieben. Gemeinsam genutzte Loaderdateien behalten.

## Kompatibilität und Rückmeldungen

Getestet mit Quest 3, Virtual Desktop und VDXR im Steam-Build 16657653. Alle 57 Kampagnenszenen verwenden dieselbe Schusssteuerung. Ein kompletter VR-Durchlauf und der Community-Editor sind noch offen. Bitte gib bei [Fehlerberichten](https://github.com/WyldBitLabs/ChromaGun-VR/issues) deine Brille, OpenXR-Laufzeit und das Kapitel an.

**[ChromaGun 2: Dye Hard](https://store.steampowered.com/app/2982340/ChromaGun_2_Dye_Hard/)** funktioniert ebenfalls in VR mit einem separaten UEVR-Profil. Dieses ZIP ist ausschließlich für den ersten Teil bestimmt.

## Mitwirkende

ChromaGun stammt von Pixel Maniacs. Danke an King-EJ für das [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) und an Astien für die OpenXR-Brücke. Enthalten sind [BepInEx](https://github.com/BepInEx/BepInEx) 5.4.23.5 x86, HarmonyX und Unity Doorstop. Alle Lizenzen beim Paket belassen. Nur zur kostenlosen, nicht kommerziellen Nutzung.
