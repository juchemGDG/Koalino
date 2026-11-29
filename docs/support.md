# Koalino für iPad – Hilfe und Support

Mit Koalino für iPad schreiben Schülerinnen und Schüler MicroPython-Programme auf
dem iPad, schicken sie per Bluetooth an ein Board (ESP32-C3 oder Raspberry Pi
Pico W) und sehen die Ausgabe sofort.

## Voraussetzungen

- iPad mit iPadOS 17 oder neuer
- Ein Board mit MicroPython und der Koalino-Firmware (einmalig vorbereiten, siehe unten)
- Für Chat, Ablaufplan-Editor und NIT-Bibliotheken: Internet. Alles andere läuft offline.

## Board vorbereiten (einmalig, durch die Lehrkraft)

Die Vorbereitung erfolgt am Computer mit dem Desktop-Editor
[Koalino](https://github.com/juchemGDG/Koalino/releases/latest) (Windows, macOS, Linux).

1. **MicroPython aufspielen:** Board per USB anschließen und in Koalino unter
   „Firmware flashen“ MicroPython installieren.
2. **Koalino-Firmware aufspielen:** In Koalino unter „MicroPython → IPad-Programmierung aufs Board spielen.
   die Firmware aufs Board übertragen. Im Deploy-Dialog den Board-Namen
   (z. B. `NIT-ESP32-01`) und ein **eigenes Passwort** festlegen. Wir empfehlen
   ein Passwort je Klasse.
3. **Board neu starten.** Danach braucht es nur noch Strom, z. B. aus einer Powerbank.

Neue Funktionen wie „Dateien auf dem Board“ setzen eine aktuelle Firmware voraus.
Dann einfach Schritt 2 wiederholen.

## Erste Schritte

1. Board einschalten und in die Nähe des iPads legen.
2. In der App oben links auf **Board verbinden** tippen und Bluetooth erlauben.
3. Board in der Liste wählen und das Passwort eingeben. Die App merkt es sich.
4. Ein Beispielprogramm öffnen, z. B. „Hallo Welt“, und **▶ Ausführen** tippen.
   Mit **■ Stopp** wird das Programm beendet.

Die Programme liegen auch in der **Dateien-App** unter *Auf meinem iPad → Koalino*.

## Häufige Fragen

**Das Board erscheint nicht in der Liste.**
Ist es eingeschaltet und höchstens wenige Meter entfernt? Ist Bluetooth an und
für Koalino erlaubt (*Einstellungen → Datenschutz → Bluetooth*)? Ein Board kann
immer nur mit einem iPad verbunden sein. Hilft das nicht, das Board kurz vom
Strom trennen.

**„Falsches Passwort“.**
Das Passwort ist das, das beim Aufspielen der Firmware festgelegt wurde
(Deploy-Dialog). Die Lehrkraft kennt es.

**Das Programm lässt sich nicht übertragen.**
Ein Programm darf höchstens 32 KB groß sein, das sind etwa 800 Zeilen.

**„Dateien auf dem Board“ fehlt.**
Die Firmware auf dem Board ist zu alt. Die aktuelle Firmware aufspielen (Schritt 2 oben).

**Die NIT-Bibliotheken lassen sich nicht laden.**
GitHub erlaubt pro Internetanschluss 60 Abfragen in der Stunde. In einer Schule
teilen sich alle Geräte einen Anschluss. Dann etwas später erneut versuchen.

**Beim KI-Chat muss ich mich jedes Mal neu anmelden.**
Das ist Absicht: Die App speichert keine Anmeldedaten, damit auf geteilten
Schul-iPads niemand im Konto einer anderen Person landet.

**Wie geht es zurück zu einer früheren Fassung?**
Unter **Versionen** speichert die App bei jedem Programmlauf einen Stand.
„Zurück zum letzten Stand, der lief“ stellt die letzte funktionierende Fassung her.

## Datenschutz

Die App erhebt keine Daten. Einzelheiten stehen in der
[Datenschutzerklärung](datenschutz.md), Abschnitt 7.

## Kontakt

Fehler und Wünsche bitte als
[Issue auf GitHub](https://github.com/juchemGDG/Koalino/issues) oder per E-Mail an
nitcode@mint-checker.de melden. Hilfreich sind die iPad- und App-Version, das Board und
eine kurze Beschreibung, was passiert ist.
