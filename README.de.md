# H3VR2: Cursed

[English](README.md) | [Русский](README.ru.md) | [Polski](README.pl.md) | **Deutsch** | [Español](README.es.md)

**Aktuelle Version: 1.5.0.** Downloads: [Releases](https://github.com/ImmortalSouull/h3vr2-cursed/releases) · Nexus Mods
(der Link folgt hier, sobald die Spielseite freigegeben ist). Zwei Dateien: **Mod Manager with Cursed** (ein Installer,
am einfachsten) oder **Cursed - mod only (.qmod)** für alle, die den [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager) schon haben.

Ein „verfluchter“ Mod im Geist von CursedDLLs für **Hot Dogs, Horseshoes & Hand Grenades 2** (Quest-Version, auf
dem PC über **Venture** gespielt): Jede Patrone, jedes Magazin, jeder Ladestreifen und jedes Anbauteil passt überall,
und die Waffen funktionieren trotzdem wie vorgesehen.

| | |
|---|---|
| ![AK mit einem M4-Magazin](docs/images/shot1.jpg) | ![Ein fremdes Magazin in einer AK](docs/images/shot2.jpg) |
| ![Noch ein fremdes Magazin in einer AK](docs/images/shot3.jpg) | ![Fremde Patronen und Magazine](docs/images/shot4.jpg) |

## Was du bekommst

### Patronen
- Jede Patrone in jeder Waffe: im Patronenlager, von Hand in den Verschluss und per Ladestreifen, in Magazinen und
  Schnellladern. Jede dieser Optionen lässt sich einzeln ein- und ausschalten.
- Selbstlader repetieren mit einer fremden Patrone genau wie mit der eigenen: gleicher Verschlussweg, gleiche Kadenz.
- Jede Patrone behält ihren eigenen Rückstoß (oder, wenn du willst, den Rückstoß der Waffe); Patronen und Hülsen,
  die länger als das Auswurffenster sind, werden trotzdem ausgeworfen.
- „Mit dieser Patrone füllen“ im Item-Spawner funktioniert mit jedem Magazin, jedem Ladestreifen und jeder Waffe.

### Magazine und Ladestreifen
- Jedes Magazin in jedem Magazinschacht. Es rastet sofort ganz ein, steckt nur vorne drin (den Rest schiebst du von
  Hand nach) oder wird gar nicht eingezogen: deine Wahl.
- **Fremdes Magazin herausnehmen:** Drück **A/X an der Hand, die die Waffe hält**: Das Magazin kommt dir in die Hand,
  selbst bei einer Waffe, deren eigener Magazinhalter es nicht freigeben würde.
- Jeder Ladestreifen in jeder Ladestreifenführung.

### Anbauteile und Taschen
- Jedes Anbauteil an jeder Aufnahme: Schienen, Gewinde, Sonderaufnahmen.
- **Anbauteile übereinander** (optional): mehrere Visiere an einer Stelle, Schienenteile ohne Lücken, ein zweiter
  Schalldämpfer auf demselben Gewinde.
- **Schalldämpfer auf Schalldämpfer** (optional): Jeder Schalldämpfer und jeder Mündungsaufsatz bekommt vorne ein
  Gewinde. Bau dir einen drei Meter langen Lauf; das Geschoss tritt aus dem letzten Aufsatz aus.
- Gegenstände jeder Größe passen in eine Tasche; optional sogar wirklich alles.

### Schießen (optional)
- **Dauerfeuer:** Halt den Abzug gedrückt, und halbautomatische Gewehre, Pistolen und Double-Action-Revolver feuern
  eine Salve (nie bei gesicherter Waffe; Waffen mit eigenem Auto- oder Feuerstoßmodus bleiben unverändert). Standardmäßig aus.
- Kadenz (120–1200 Schuss pro Minute) und Salvenlänge (2–10 Schuss) für Dauerfeuer.
- Rückstoßstärke jedes Selbstladers, 0–300 %, und eine eigene Stärke für fremde Patronen.

### Einstellungen direkt im Spiel
- **Jede Einstellung ändert sich im laufenden Spiel** innerhalb von ein, zwei Sekunden: kein Neustart nötig.
- Ändern kannst du sie im **H3VR2 Mod Manager** (Abschnitte und Suche, fünf Sprachen) oder in `cursed.cfg` mit dem Editor.
  Neue Einstellungen aus einem Update landen von selbst in deiner `cursed.cfg`.

![Cursed-Einstellungen im H3VR2 Mod Manager](docs/images/manager_cursed_settings_de.jpg)

### Funktioniert mit unseren anderen Mods
Cursed läuft allein und zusammen mit [H3VR2: Hands of a Pro](https://github.com/ImmortalSouull/h3vr2-hands-of-a-pro)
und dem Multiplayer-Mod [H3MP2](https://github.com/ImmortalSouull/h3mp2) (in Entwicklung). Jeder Spieler hat seine
eigenen Cursed-Einstellungen.

## Voraussetzungen

- Deine eigene, gekaufte Kopie von H3VR2, Spielversion **20261210B**, in **Venture 0.3.0 (Alpha)** auf einem Windows-PC
  (auf anderen Spielversionen bleibt der Mod aus und schreibt das ins Log).
- **Nur PC / Venture.** Auf einer Quest ohne PC läuft er nicht.

Hier werden keine Spieldateien gespeichert oder verbreitet. Der Mod Manager fügt den Mod-Loader zu **deiner eigenen**
Kopie des Spiels hinzu (das Original bleibt erhalten); den Code des Spiels und die Lizenzprüfungen rührt er nicht an.

## Installation

**Option 1 — Mod Manager with Cursed (am einfachsten).** Lade `H3VR2-Mod-Manager-cursed-1.1.6.zip` herunter, entpacke es,
starte die `Setup.exe` darin, schließ Venture und drück **Install**: Der Mod-Loader und Cursed kommen in dein Spiel.
Starte H3VR2.

**Option 2 — nur der Mod.** Lade `cursed.qmod` herunter. Installiere den [H3VR2 Mod Manager](https://github.com/ImmortalSouull/h3vr2-mod-manager)
(den Installer ohne Mods) und öffne `cursed.qmod` damit (Doppelklick oder **Add mod**).

Schritt für Schritt: [INSTALL_EN.md](INSTALL_EN.md) · [Инструкция (RU)](INSTALL.md)

## Bekannte Einschränkungen

- Spielstände mit fremden Patronen oder Magazinen verlieren diese Gegenstände, wenn du sie ohne den Mod lädst.
- Loot erscheint weiterhin mit den passenden Originalpatronen.
- „Schalldämpfer auf Schalldämpfer“, mitten im Spiel eingeschaltet, gibt nur den Schalldämpfern ein Gewinde, die danach erscheinen.
- An die Spielversion 20261210B gebunden: Nach einem Spielupdate braucht es einen neuen Build des Mods (der Mod Manager sagt dir Bescheid).

## Wie dieser Mod entstanden ist (wie KI eingesetzt wurde)

Der Mod wird mit dem KI-Assistenten **Claude** (Anthropic) unter meiner Leitung geschrieben. Ich lege fest, was der
Mod tun muss und wie sich die Waffen verhalten müssen, treffe jede Designentscheidung und teste den Mod selbst im
Headset; nach jeder Testsession schicke ich Logs und Videos zurück. Die KI schreibt den Code, analysiert den Code
des Spiels, um herauszufinden, was geändert werden muss, und behebt die Probleme, die beim Testen auftauchen.
Version 1.0.0 erschien erst, nachdem ein vollständiger Headset-Test ohne Fehler bestanden war. Die in 1.1–1.5
hinzugekommenen Einstellungen wurden weniger im Headset getestet als 1.0.0, also melde bitte alles, was komisch wirkt.
Es sind keine KI-generierten Grafiken, Modelle, Texturen oder Sounds enthalten; die Screenshots stammen aus meinen
eigenen Spielaufnahmen. Cursed steht in keiner Verbindung zu den Entwicklern des Spiels.

## Lizenz

© 2026 ImmortalSouull. Alle Rechte vorbehalten — dieser Mod ist **nicht Open Source**. Er wird nur hier auf
GitHub und auf seiner Seite bei Nexus Mods veröffentlicht. Du darfst ihn spielen, in Videos und Streams zeigen
(nenne den Mod, seinen Autor ImmortalSouull und die Seite, von der du ihn heruntergeladen hast, mit Link) und zu
Nexus Collections hinzufügen. Re-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes
brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile von
Drittanbietern: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
