# KOF XIV Reader

[English](README.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) ·
[Italiano](README.it.md) · [Português](README.pt.md) · [日本語](README.ja.md) ·
[한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md)

> Diese Übersetzung wurde nicht von einer deutschsprachigen Person geprüft. Korrekturen
> sind willkommen.

Eine Screenreader-Mod für **THE KING OF FIGHTERS XIV** (Steam, PC). Sie liest die Menüs,
die Geschichte, die Kommandolisten, die Trials und den Text auf dem Bildschirm mit dem
Screenreader vor, den du schon benutzt (NVDA, JAWS, ...), in der Sprache, in der das Spiel
läuft.

Von Bruno Broiero, mit Hilfe von Claude.

## Was sie tut

- **Menüs und Optionen**: der Bildschirm, auf dem du bist, der Eintrag mit Fokus und seine
  Beschreibung, jede Einstellung und ihr Wert.
- **Steuerung**: welches Gerät jeder Spieler benutzt und womit jede Aktion belegt ist,
  Tastaturtasten wie Controller-Knöpfe.
- **Story-Modus**: jede Dialogzeile und jedes Ende.
- **Kommandolisten**: wie jede Technik ausgeführt wird, in fünf Schreibweisen (F10
  wechselt).
- **Trials und Tutorial**: die verlangte Kombo, Schritt für Schritt, und der Text jeder
  Lektion.
- **Charakterwahl, Spielerdaten, Galerie, Online-Menüs und Wiederholungen.**
- **Beschreibungen**: Steht der Cursor auf einem Kämpfer oder einer Stage, sagen F2, F3 oder der rechte Stick, wie er oder sie aussieht.
- **Der Kampf, auf Abruf**: Leben, Powerbalken und die Uhr des Zeitangriffs (siehe
  Tasten).
- **Hinweise, Bestätigungen und Systemmeldungen**, wo immer sie erscheinen.

## Download

Die neueste Version liegt unter [Releases](../../releases): ein Zip mit den drei Dateien
unten und dieser README in jeder Sprache des Spiels.

## Installation

Du brauchst die Steam-PC-Version von KOF XIV, Windows x64 und einen laufenden Screenreader.

**Nur offizielle Kopien werden unterstützt.** Der Mod ist für die aktuelle offizielle Version des Spiels gemacht. Mit einer gecrackten, veränderten oder veralteten Kopie kann er fehlerhaft arbeiten, und Probleme, die nur dort auftreten, werden nicht behoben.

Kopiere die drei Dateien aus dem Zip in den Spielordner, neben `kofxiv.exe`:

```
winmm.dll
prism.dll
tolk.dll
```

Starte das Spiel. Die Mod sagt "KOF XIV Reader", sobald sie läuft. Keine Spieldatei wird
verändert oder umbenannt.

Zum Deinstallieren lösche diese drei Dateien, und den Ordner `docs`, falls er da ist.

## Tasten

Außerhalb eines Kampfes:

| Taste | Was sie tut |
|-------|-------------|
| F1, oder rechter Stick nach links oder rechts | Liest alles vor, was der Bildschirm zu lesen hat |
| F2, oder rechter Stick nach oben | Vorheriger Eintrag |
| F3, oder rechter Stick nach unten | Nächster Eintrag |
| Hoch / Runter | Wie F2 und F3, auf Bildschirmen, auf denen die Pfeile nichts bewegen: Kommando-Listen, Tabellen, Credits |
| F10, oder Klick des rechten Sticks | Wechselt, wie Kommandos gesagt werden, zwischen fünf Notationen |

Im Kampf lesen dieselben Tasten Leben und Power-Leisten (POWER) des Spiels:

| Taste | Was sie tut |
|-------|-------------|
| F1, oder Klick des rechten Sticks | Beide Spieler: Leben und Power. Im Zeitangriff die bisherige Zeit |
| F2, oder rechter Stick nach links | Leben von Spieler 1 |
| F3, oder rechter Stick nach oben | Power von Spieler 1 |
| F4, oder rechter Stick nach rechts | Leben von Spieler 2 |
| F5, oder rechter Stick nach unten | Power von Spieler 2 |
| F10 | Wechselt die Notation der Kommandos |

In einer Prüfung und in der Einführung lesen die Tasten weiter die Kombo und die
Lektion, nicht das Leben: siehe nächster Abschnitt.

Immer:

| Taste | Was sie tut |
|-------|-------------|
| F11, oder beide Stick-Klicks zugleich | Schaltet den Reader aus und wieder ein. Jeder Start beginnt mit eingeschaltetem Reader |
| F7 | Hört auf zu sprechen |
| F8 | Sagt, welchen Screenreader die Mod gefunden hat |
| F9 | Markiert diesen Moment im Log, still: „hier ist das Problem“ |

## Was F1, F2, F3 und der rechte Stick lesen

Viele Bildschirme zeigen mehr als das, was unter dem Cursor steht: eine Kommando-Liste,
die Tabelle eines Ergebnisses, die Credits, die Kombo einer Prüfung. Die Mod liest das
beim Ankommen nicht alles vor, das würde ewig dauern. Sie behält es und gibt es mit
diesen Tasten her: F3 geht zum nächsten Eintrag, F2 zurück zum vorherigen, F1 sagt alles
auf einmal. Am Ende sagt F3 nichts: so weißt du, dass nichts mehr kommt. Auf dem Pad
macht der rechte Stick dasselbe: unten ist F3, oben F2, links oder rechts F1.

Was ein Eintrag ist, hängt vom Bildschirm ab:

- **Kommando-Liste** (aus dem Pausenmenü): jeder Move mit seiner Eingabe. Hoch und
  Runter gehen auch. Links und Rechts blättern die Seite um, wie im Spiel. F10 wechselt
  die Notation und wiederholt den Move in der neuen.
- **Prüfung**: jeder Schritt der Kombo. Zu Beginn wird die ganze Kombo gesagt. Im Kampf
  bleiben Tasten und Stick bei der Kombo statt beim Leben: F3 oder Stick unten der
  nächste Schritt, F2 oder Stick oben der vorherige, F1 oder Stick zur Seite die ganze
  Kombo, und der Klick wechselt die Notation. Die Pfeile bewegen den Kämpfer, nicht den
  Reader. Öffnest du aus der Pause die Kommando-Liste, lesen die Tasten die Liste; beim
  Schließen ist die Kombo wieder da.
- **Einführung**: jeder Satz der Lektion. Tasten und Stick wie in einer Prüfung.
- **Ergebnis**, nach einem Kampf: der Spruch des Siegers wird von selbst gesagt und ist
  auch die erste Zeile des Behaltenen, die Tasten sagen ihn also noch einmal. Danach die
  Boni und Punkte, eine Zeile pro Eintrag.
- **Credits**: zu lang, um sie im Tempo des Bildschirms zu lesen. F3 und F2 gehen sie
  seitenweise durch.
- **Spielerdaten**: die Charakterübersicht und die Ränge, eine Zeile pro Eintrag. Das
  Profil wird nur mit F1 bis F3 gelesen, weil dort die Pfeile das Menü bewegen.
- **Reihenfolge wählen**: F1 wiederholt, gegen wen gekämpft wird.
- **Hinweise**: F1 sagt die Nachricht, ihre Details, falls vorhanden, und die gewählte
  Option. F2 die Nachricht und die Option. F3 nur die Details.

## Die fünf Arten, ein Kommando zu sagen

Ein Kommando ist im Spiel eine Reihe von Bildern: Pfeile, Tasten, ein Plus. Die Mod macht
daraus Worte, und weil Spieler von verschiedenen Orten kommen (der Spielhalle, den Foren,
oder keinem davon), bietet sie fünf Arten, dasselbe zu hören. F10 oder ein Klick auf den
rechten Stick wechselt zwischen ihnen, und die gewählte bleibt für das nächste Mal.

Ein Kommando, Viertelkreis vorwärts und schwerer Schlag, in allen fünf:

| Notation | Wie es klingt |
|---|---|
| Normal | runter, diagonal runter vorwärts, vorwärts plus Schwerer Schlag |
| Arcade | Viertelkreis vorwärts, Schwerer Schlag |
| Arcade vereinfacht | QCF, C |
| FGC | 2 3 6, Schwerer Schlag |
| FGC vereinfacht | 2 3 6, C |

- **Normal** benennt jeden Pfeil und setzt nichts voraus. Am längsten zu hören und die
  Notation für den Anfang: eine Diagonale heißt Diagonale, so wird eine Eingabe nie für
  zwei gehalten.
- **Arcade** benennt die Form, die die Hand zeichnet, statt der Pfeile, die sie berührt:
  Viertelkreis, Halbkreis, Dragon Punch und ihre Umkehrungen. So sagen Spieler einander
  ein Kommando laut.
- **FGC** nutzt die Ziffern des Nummernblocks, die die Community schreibt: 2 ist runter, 6
  ist vorwärts, 3 die Diagonale dazwischen. Vorwärts ist dorthin, wohin dein Kämpfer
  schaut, die Ziffern bleiben also nach einem Seitenwechsel gleich.
- **Vereinfacht** fügt nichts Eigenes hinzu, es kürzt die beiden darüber: die Form wird
  das, was ein Spieler schreibt (QCF, HCB, DP), und die Tasten werden die Buchstaben des
  Automaten, A leichter Schlag, B leichter Kick, C schwerer Schlag, D schwerer Kick. Am
  schnellsten zu hören, sobald die Kurzform die eigene ist.

Zwei Tasten, die sich berühren, werden zusammen gedrückt und in jeder Notation mit einem
Plus verbunden. Eine Folge von Pfeilen, zu der keine Form passt, wird Pfeil für Pfeil
gelesen: länger, aber niemals falsch.

## Ein Problem melden

Drücke **F9** in dem Moment, in dem etwas falsch gelesen wird, beende das Spiel normal und
schicke `KofXIVReader.log` aus dem Spielordner (die vorige Sitzung liegt daneben als
`KofXIVReader.prev.log`). Du musst nicht aufschreiben, was du gehört hast: das Protokoll
enthält den genauen Wortlaut.

## Quellcode

Der Quellcode ist noch nicht öffentlich; das wird er, sobald sich die Mod im Gebrauch
bewährt hat. Was hier erscheint, ist frei herunterzuladen und zu benutzen.

Die Mod enthält zwei fremde Dateien, `prism.dll` und `tolk.dll`, beide aus
[PRISM](https://github.com/ethindp/prism) unter der Mozilla Public License 2.0: siehe
[THIRD-PARTY.md](THIRD-PARTY.md).

## Übersetzungen

Diese README erscheint in jeder Sprache, die das Spiel unterstützt. Nur die englische und
die spanische wurden von Sprechern geprüft; Korrekturen an den übrigen sind willkommen.
