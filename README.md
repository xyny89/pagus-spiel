<div align="center">

# Pagus

**Eine kleine Steinzeitgruppe erreicht ein Tal. Was daraus wird, entscheidet sie selbst.**

[![Neueste Version](https://img.shields.io/github/v/release/xyny89/pagus-spiel?label=Version&color=b5652b)](https://github.com/xyny89/pagus-spiel/releases/latest)
![Windows 10 und 11](https://img.shields.io/badge/Windows-10%20und%2011-5b7a4b)

<img src="bilder/stadt.jpg" alt="Stadt an einem Fluss im Herbst, mit Kirche, Marktplatz und ersten Schornsteinen" width="100%">

### [⬇ Pagus herunterladen](https://github.com/xyny89/pagus-spiel/releases/latest/download/Pagus.exe)

[Installieren](#installieren) · [Bedienung](#bedienung) · [Was dich erwartet](#was-dich-erwartet) · [Spielstände](#spielstände) · [Neues](https://github.com/xyny89/pagus-spiel/releases)

</div>

Pagus ist ein Beobachtungsspiel in Aquarell. Dein Volk entwickelt sich von selbst über neun Epochen bis in die Zukunft, und rundherum liegt ein erfundener Planet voller anderer Völker. Du schaust zu, die Völker entscheiden.

## Von der ersten Hütte bis in die Zukunft

<table>
  <tr>
    <td width="50%"><img src="bilder/steinzeit.jpg" alt="Zelte auf einer Waldlichtung"><br><b>Steinzeit:</b> ein paar Zelte auf einer Lichtung im Urwald</td>
    <td width="50%"><img src="bilder/industrie.jpg" alt="Stadt mit Brücke über einen Fluss im Herbst"><br><b>Industriezeit:</b> Brücke, Fabriken und dichte Straßen</td>
  </tr>
  <tr>
    <td><img src="bilder/zukunft.jpg" alt="Hochhäuser mit erleuchteten Fenstern am Abend"><br><b>Zukunft:</b> Abends gehen in den Türmen die Lichter an</td>
    <td><img src="bilder/anzeige.jpg" alt="Dorf mit Anzeige und der Karte einer Fürstin"><br><b>Nah dran:</b> Jeder Mensch hat eine Lebensgeschichte</td>
  </tr>
</table>

## Ein Mausrad, ein ganzer Planet

Vom Pflaster einer Straße über das weite Land bis zum Globus geht es ohne Bruch, und überall wieder hinunter.

<table>
  <tr>
    <td width="50%"><img src="bilder/umland.jpg" alt="Küste mit einer kleinen Stadt aus großer Höhe"><br>Eine Stadt an der Bucht: von oben dieselben Häuser wie am Boden</td>
    <td width="50%"><img src="bilder/globus.jpg" alt="Der Planet mit Wolken, davor ein Mond"><br>Der ganze Planet mit seinem Wetter und einem seiner zwei Monde</td>
  </tr>
</table>

## Installieren

1. [Pagus.exe herunterladen](https://github.com/xyny89/pagus-spiel/releases/latest/download/Pagus.exe) und öffnen.
2. Auf „Installieren“ klicken.

Der Launcher lädt das Spiel, hält es aktuell und startet es. Administratorrechte braucht er nicht. Er läuft auf Windows 10 und 11 (64 Bit). Ist Pagus einmal installiert, kannst du auch ohne Internet spielen.

> [!NOTE]
> Beim ersten Öffnen meldet Windows wahrscheinlich „Unbekannter Herausgeber“, weil die Datei nicht signiert ist. Über „Weitere Informationen“ und „Trotzdem ausführen“ geht es weiter.

## Bedienung

| Eingabe | Wirkung |
|---|---|
| **Mausrad** | näher und weiter, vom Boden bis zum Globus |
| **Linke Maustaste ziehen** oder <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Karte verschieben |
| **Rechte Maustaste ziehen** | Blick drehen und neigen |
| **Klick auf Mensch oder Haus** | Karte mit Lebensgeschichte |
| <kbd>1</kbd> <kbd>2</kbd> <kbd>3</kbd> <kbd>4</kbd> | Tempo 1×, 3×, 10×, 25× |
| <kbd>Leertaste</kbd> | Pause |
| <kbd>R</kbd> | Regie: Die Kamera sucht selbst spannende Szenen |
| <kbd>Esc</kbd> / <kbd>F11</kbd> | Menü / Vollbild |

## Was dich erwartet

- **Kein Drehbuch:** Entdeckungen, Bauvorhaben und Ereignisse werden ausgewürfelt, je nachdem, wie es dem Ort geht. Das Feld „Chancen“ zeigt die Zahlen dahinter.
- **Menschen mit Eigenarten:** Kraft, Klugheit, Mut und vier weitere Anlagen vererben sich mit kleinen Abweichungen. Aus 20 Berufen werden 162 Berufungen.
- **Eine Gesellschaft, die sich formt:** Glaube, Kunst, Parteien, Wahlen und Gesetze entstehen aus dem, was ein Volk erlebt hat.
- **Natur mit Folgen:** Wer Wälder rodet, bekommt Hochwasser. Wetter, Jahreszeiten und Flüsse folgen auf dem ganzen Planeten denselben Regeln.
- **Große Vorhaben:** Ab der Industriezeit stauen Orte Flüsse zu Seen und gewinnen Land aus dem Wasser.
- **Eine offene Welt:** Jedes fremde Tal kannst du besuchen. Es lebt weiter, wenn du fort bist.

Ein Tag dauert bei einfachem Tempo rund zwei Minuten, ein Jahr hat zwanzig Tage.

<details>
<summary><b>Für Neugierige: ein Häuptling mit eigenem Kopf</b></summary>

Auf Wunsch spricht Claude Sonnet für das Oberhaupt deines Volkes. Dafür muss Claude Code auf deinem Rechner installiert und angemeldet sein. Übertragen wird nur der Spielstand, und es verbraucht dein eigenes Claude-Kontingent, höchstens alle drei Minuten und 40-mal je Spielstart.

Der Häuptling ist anfangs ausgeschaltet und lässt sich im Menü einschalten. Ohne ihn führen einfache Regeln das Volk.

</details>

## Spielstände

Pagus speichert jede Minute und beim Beenden. Vor jedem Update legt der Launcher eine Kopie deiner Welt an, die letzten drei bleiben erhalten.

<details>
<summary><b>Eine Kopie zurückholen</b></summary>

1. Pagus beenden.
2. `%APPDATA%\Godot\app_userdata\Pagus\sicherungen` im Explorer öffnen.
3. Die Dateien aus der gewünschten Kopie in den Ordner `Pagus` darüber kopieren.

</details>

**Entfernen** lässt sich Pagus in den Windows-Einstellungen unter „Apps“. Deine Welt bleibt dabei erhalten.

---

<sub>Hier liegen nur die fertigen Versionen. Pagus läuft mit der <a href="https://godotengine.org">Godot Engine</a>, die Lizenztexte liegen dem Spiel bei.</sub>
