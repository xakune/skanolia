# Skanolia-Handbuch

Skanolia scannt Ihre Blätter und speichert sie als PDF auf Ihrem Computer. Jedes Thema ist eine Aufgabe. Suchen Sie Ihre heraus und beginnen Sie beim ersten Schritt.

**Fett** gedruckt ist, was Sie auf dem Bildschirm sehen.

**Skanolia 1.0.1 · Windows x64** · Stand des Handbuchs 2026-12-31

Scannen Sie zum ersten Mal? Lesen Sie nur zwei Themen: [Das Programm installieren](#install) und [Ein einzelnes Blatt scannen](#one-page).

Der Anfang

- [Das Programm installieren](#install)
- [So ist das Fenster aufgebaut](#window)
- [Ein einzelnes Blatt scannen](#one-page)

Mehrere Blätter

- [Mehrere Blätter in einer PDF-Datei](#many-pages)
- [Einen Stapel mit dem Einzug scannen](#feeder)
- [Farbe, Qualität und Papierformat ändern](#scan-settings)

Eine Seite verbessern

- [Die Seite steht auf dem Kopf](#rotate)
- [Die Seite ist schief oder hat unschöne Ränder](#crooked)
- [Skanolia fragt, ob es die Seite verbessern soll](#question)
- [Eine Seite entfernen oder neu beginnen](#remove-page)

Speichern und Dokumente

- [Ein Dokument benennen und speichern](#save)
- [Wo ist meine Datei?](#where-file)
- [Ein Dokument vom letzten Monat finden](#find)
- [Ein Dokument öffnen und lesen](#read)
- [Ein Dokument drucken](#print)
- [Ein Dokument per E-Mail senden](#email)
- [Ein Dokument löschen und zurückholen](#delete)

Werkzeuge

- [Wo die Werkzeuge sind](#tools)
- [Text aus einem Scan kopieren](#text)
- [Ein Dokument in einzelne Dateien teilen](#split)
- [Daten auf einer Kopie schwärzen](#black-out)
- [Einen QR-Code oder Strichcode lesen](#codes)
- [Gleiche Scans finden](#same)
- [Eine Erinnerung anlegen](#reminders)
- [Eine Sicherungskopie erstellen](#backup)
- [Eine Kopie mit Code erstellen](#backup-code)
- [Daten aus einer Kopie zurückholen](#restore)

Fragen an die KI

- [Ein KI-Programm verbinden](#connect-ai)
- [Die KI zu einem Dokument fragen](#ask-ai)
- [Eine Seite wartet auf Ihre Entscheidung](#ai-waits)
- [Was die KI sieht](#what-ai-sees)
- [Den Zugriff der KI beenden](#end-ai)
- [Der KI alle Dokumente zeigen](#whole-library)

Einstellungen und Datenschutz

- [Sprache und Textgröße ändern](#language)
- [Kommen meine Scans ins Internet?](#privacy)
- [Die Programmdaten löschen](#erase)
- [Tasten statt Maus](#keys)
- [Deinstallieren und was dabei bleibt](#uninstall)

Etwas funktioniert nicht

- [Der Computer findet den Scanner nicht](#no-scanner)
- [Skanolia fragt, ob das wirklich mein Scanner ist](#trust)
- [Papierstau](#jam)
- [Das Programm wurde vor dem Speichern geschlossen](#recovered)
- [Das Programm findet eine Datei nicht](#missing-file)
- [Nichts hat geholfen](#no-help)

Was noch nicht geprüft ist

- [Läuft es auf einem Mac?](#mac)
- [Was sonst noch offen ist](#unknown)

## Der Anfang

<a id="install"></a>
### Das Programm installieren

Vor dem Öffnen [prüfen Sie die SHA-256-Prüfsumme](../SECURITY.md#is-the-file-the-real-one).

1. Öffnen Sie die heruntergeladene Datei `Skanolia-Setup.exe`.
2. Zeigt Windows eine Warnung? Lesen Sie unter diesen Schritten, was zu tun ist.
3. Lassen Sie **Icon on the desktop** angekreuzt, wenn Sie ein Symbol auf dem Desktop möchten.
4. Klicken Sie auf **Install**.
5. Lesen Sie die Bedingungen. Sie können eine Kopie speichern. Wenn Sie zustimmen, markieren Sie das Kästchen und klicken Sie auf **Continue**.
6. Klicken Sie am Ende auf **Open Skanolia**.

Das Installationsfenster ist auf Englisch, das Programm selbst auf Deutsch.

**Die EXE- und MSI-Installationsdateien haben keine digitale Signatur. Windows kann vor einem unbekannten Herausgeber warnen.** Vor dem Öffnen [prüfen Sie die SHA-256-Prüfsumme](../SECURITY.md#is-the-file-the-real-one). Die Prüfsumme bestätigt nicht die Identität des Herausgebers. Brechen Sie bei einer Abweichung, einer Sperre durch Windows oder bei Unsicherheit ab. Lassen Sie die Schutzfunktionen aktiviert.

Sie brauchen einen Computer mit 64-Bit-Windows 11. Der Installer nimmt auch Windows 10 (Version 22H2) an. Dort hat das Programm aber noch niemand geprüft. Ein Administratorkennwort ist nicht nötig.

Skanolia sucht nicht selbst nach neuen Versionen. Haben Sie eine neuere heruntergeladen, starten Sie deren Installation. Dokumente und Einstellungen bleiben erhalten.

[GitHub Releases](https://github.com/xakune/skanolia/releases)

<a id="window"></a>
### So ist das Fenster aufgebaut

![Bereich Start: Zeichnung eines Scanners, grüne Schaltfläche Scannen, letzte Dokumente und Werkzeuge](obrazy/de/00-start.png)

Die Namen der Bereiche stehen oben im Fenster.

| Bereich | Was Sie dort tun |
|---|---|
| **Start** | ein Blatt scannen, ein letztes Dokument oder ein Werkzeug öffnen |
| **Meine Dokumente** | gespeicherte Dokumente finden, lesen und löschen |
| **Werkzeuge** | Text kopieren, Daten schwärzen, eine Sicherungskopie erstellen |
| **Hilfe** | kurze Tipps lesen und den Scanner prüfen |
| **Einstellungen** | die Schrift vergrößern, Sprache und Ordner ändern |

Bei großer Schrift stehen **Hilfe** und **Einstellungen** manchmal in einer zweiten Reihe. Die Schaltflächen zum Verbessern einer Seite stehen dann manchmal unter **Diese Seite ändern**. Sehen Sie **Unten steht mehr**? Klicken Sie darauf, dann scrollt das Fenster weiter.

<a id="one-page"></a>
### Ein einzelnes Blatt scannen

![Offener Scanner mit Blatt und beschrifteter Markierung, daneben die grüne Schaltfläche Scannen](obrazy/de/02-place-page.png)

1. Legen Sie das Blatt mit Druck nach unten aufs Glas, Ecke an die Markierung.
2. Schließen Sie den Deckel und klicken Sie auf **Scannen**.
3. Sehen Sie die Seite an und klicken Sie auf **1 Seite speichern**.
4. Geben Sie einen Namen ein, zum Beispiel „Stromrechnung“.
5. Klicken Sie auf **PDF speichern**.

Sobald Sie **Gespeichert** sehen, liegt die Datei auf der Festplatte. Nehmen Sie das Blatt vom Glas.

Steht statt **Scannen** die Schaltfläche **Diesen verwenden** da? Klicken Sie darauf. Auf dem nächsten Bildschirm scannen Sie das Blatt.

Ist die Seite leer? Dann lag das Blatt wohl mit dem Druck nach oben. Drehen Sie es um und klicken Sie auf **Erneut scannen**.

Mit **Scan stoppen** brechen Sie das Scannen ab.

## Mehrere Blätter

<a id="many-pages"></a>
### Mehrere Blätter in einer PDF-Datei

![Drei kleine Seiten untereinander, in der Mitte eine große, daneben die Schaltfläche zum Speichern](obrazy/de/03-check-pages.png)

1. Scannen Sie das erste Blatt.
2. Klicken Sie auf **Nächste Seite scannen** und wechseln Sie das Blatt.
3. Klicken Sie auf **Seite 2 scannen**. Weitere Blätter: Schritte 2 und 3 wiederholen.
4. Die Reihenfolge ändern Sie links: Ziehen Sie die Seiten an ihren Platz.
5. Klicken Sie auf **3 Seiten speichern**, geben Sie einen Namen ein und speichern Sie.

In ein Dokument passen 100 Seiten.

Fehlt noch ein Blatt, und das Dokument ist schon gespeichert? Klicken Sie auf **Weitere Seiten hinzufügen**. Alle Seiten kommen in eine neue Datei, die alte bleibt.

<a id="feeder"></a>
### Einen Stapel mit dem Einzug scannen

![Blätter im Einzug, daneben die Auswahl von Einzug, Seiten, Farben, Qualität und Papierformat](obrazy/de/04-feeder.png)

1. Entfernen Sie Heftklammern und richten Sie die Blätter gerade aus.
2. Legen Sie sie so ein, wie die Zeichnung am Scanner zeigt.
3. Klicken Sie unter **Start** auf **Scan-Einstellungen** und wählen Sie **Einzug**.
4. Klicken Sie auf **Alle Blätter scannen**.
5. Prüfen Sie die Seiten und speichern Sie das Dokument.

**Einzug** erscheint, wenn der Scanner Glas und Einzug hat. Hat er nur einen Einzug? Überspringen Sie Schritt 3.

Manche Netzwerkscanner lesen beide Seiten eines Blattes. Wählen Sie dann **Beide Seiten**.

<a id="scan-settings"></a>
### Farbe, Qualität und Papierformat ändern

1. Klicken Sie unter **Start** auf **Scan-Einstellungen**.
2. Wählen Sie Farben, Qualität und Papierformat.
3. Legen Sie das Blatt auf und scannen Sie es.

Am Anfang ist **Hoch** gewählt, gut für Kleingedrucktes und Fotos. **Normal** ergibt eine kleinere Datei. Mit **Graustufen** sieht die Seite wie ein Schwarz-Weiß-Foto aus. Skanolia zeigt nur die Einstellungen, die Ihr Scanner hat.

## Eine Seite verbessern

<a id="rotate"></a>
### Die Seite steht auf dem Kopf

1. Klicken Sie links auf die Miniatur, das kleine Bild der Seite.
2. Klicken Sie auf **Drehen**, bis Sie den Text lesen können.

Fehlt diese Schaltfläche? Klicken Sie zuerst auf **Diese Seite ändern**.

<a id="crooked"></a>
### Die Seite ist schief oder hat unschöne Ränder

![Schiefes Blatt mit vier Griffen an den Ecken, daneben Kästchen für Verbesserungen](obrazy/de/05-adjust.png)

1. Klicken Sie links auf die Miniatur (das kleine Bild), dann auf **Anpassen**.
2. Ziehen Sie die vier Ecken auf die Ecken des Blattes.
3. Kreuzen Sie bei Bedarf **Weiße Ränder abschneiden** oder **Papier aufhellen** an.
4. Vergleichen Sie **Vorher** und **Nachher**.
5. Klicken Sie auf **Fertig**.

Fehlt ein Stück Text? Schieben Sie das Blatt an die Markierung und klicken Sie auf **Erneut scannen**. Bei mehreren Seiten steht dort auch die Seitennummer. Die alte Seite bleibt, bis die neue da ist.

Hat der Scanner nur einen Einzug? Entfernen Sie diese Seite. Klicken Sie auf **Weitere Blätter scannen**, dann auf **Alle Blätter scannen**. Die neue Seite steht am Ende, ziehen Sie sie an ihren Platz.

<a id="question"></a>
### Skanolia fragt, ob es die Seite verbessern soll

![Frage, ob die Seite zugeschnitten werden soll, zwei Schaltflächen und ein Umschalter unter der Seite](obrazy/de/26-crop-question.png)

1. Klicken Sie unter der Seite auf **Vorher** und **Nachher** und vergleichen Sie.
2. Gut so? Klicken Sie auf die grüne Schaltfläche, zum Beispiel **So zuschneiden**.
3. Lieber nicht? Klicken Sie auf die Schaltfläche darunter, zum Beispiel **Ganz lassen**.

Ist sich das Programm sicher, verbessert es die Seite sofort und sagt es Ihnen. Mit **Rückgängig** nehmen Sie das zurück. Sehen Sie jede Seite an, auch wenn keine Frage kommt.

<a id="remove-page"></a>
### Eine Seite entfernen oder neu beginnen

1. Klicken Sie links auf die Miniatur, das kleine Bild der Seite.
2. Klicken Sie auf **Seite 2 entfernen**.
3. War das ein Versehen? Klicken Sie auf **Seite 2 zurückholen**.

Die Schaltflächen nennen die Nummer dieser Seite. Gibt es nur eine Seite, heißt die Schaltfläche **Entfernen**.

Möchten Sie alle Seiten verwerfen? Klicken Sie auf **Neu beginnen** und bestätigen Sie. **Rückgängig** holt die Seiten zurück. Das geht bis zum nächsten Scan oder bis Sie das Programm schließen.

## Speichern und Dokumente

<a id="save"></a>
### Ein Dokument benennen und speichern

![Feld für den Namen, angekreuztes Kästchen für die Suche nach Wörtern und die Schaltfläche PDF speichern](obrazy/de/17-save-name.png)

1. Geben Sie bei **Name** ein, was es ist.
2. Könnten Sie Name und Datum vergessen? Kreuzen Sie **Ich möchte später nach Wörtern vom Blatt suchen** an.
3. Klicken Sie auf **PDF speichern**.

Das Datum ergänzt das Programm selbst. Den Text vom Blatt liest Ihr Computer, ohne Internet. Er kann sich dabei irren.

Einen anderen Ordner wählen Sie mit **Ordner ändern**. Gibt es den Namen schon, hängt das Programm eine Nummer an. Die alte Datei überschreibt es nicht.

<a id="where-file"></a>
### Wo ist meine Datei?

![Das Wort Gespeichert, Dateiname und Ordner, darunter Schaltflächen zum Öffnen, Anzeigen und Kopieren der Datei](obrazy/de/06-saved.png)

1. Klicken Sie nach dem Speichern auf **Im Ordner anzeigen**. Die Datei ist dann markiert.
2. Später öffnen Sie **Meine Dokumente** und klicken auf das Dokument.
3. Klicken Sie auf **Im Ordner anzeigen**.

Normalerweise ist es der Ordner Dokumente › Skanolia. Dauerhaft ändern Sie ihn hier: **Einstellungen** › **Speichern** › **Ändern**.

Manchmal ist der Ordner Dokumente mit OneDrive verbunden. Dann kommt die Datei auch in die Cloud. Skanolia fragt Sie danach vor dem ersten Speichern.

<a id="find"></a>
### Ein Dokument vom letzten Monat finden

![Meine Dokumente: das neueste Dokument groß, ältere als Miniaturen, oben ein Suchfeld](obrazy/de/07-documents.png)

1. Öffnen Sie **Meine Dokumente**.
2. Tippen Sie oben ins Suchfeld: Name, Datum oder ein Wort vom Blatt.
3. Oder wählen Sie mit **Alle Tage** einen Zeitraum.
4. Klicken Sie auf das gefundene Dokument. Es öffnet sich.

Wörter vom Blatt findet Skanolia nur, wenn es den Text schon gelesen hat. Kreuzen Sie deshalb beim Speichern **Ich möchte später nach Wörtern vom Blatt suchen** an. Unter dem gefundenen Dokument steht dann dieses Wort, zum Beispiel **Auf dem Blatt: „Kaution“**.

![Nach der Suche mit einem Wort aus dem Mietvertrag bleibt ein Dokument, darunter steht das gesuchte Wort](obrazy/de/18-find-in-text.png)

Den Tag schreiben Sie zum Beispiel so: 19.12. oder „Dezember“. Gemeint ist der Tag, an dem Sie das Dokument gespeichert haben. Ein Wort vom Blatt braucht mindestens drei Zeichen.

<a id="read"></a>
### Ein Dokument öffnen und lesen

![Offenes Dokument: links Miniaturen der Seiten, in der Mitte das Blatt, rechts Schaltflächen](obrazy/de/27-reader-light.png)

1. Klicken Sie unter **Meine Dokumente** auf ein Dokument.
2. Zu einer anderen Seite kommen Sie mit den Miniaturen links.
3. Größer wird die Schrift mit der Plus-Lupe unter dem Blatt.
4. Mit **Im Vollbild lesen** sehen Sie nur noch das Blatt.
5. Mit **Lesen beenden** kommen Sie zurück.

Skanolia öffnet nur Dokumente, die es selbst gespeichert hat.

<a id="print"></a>
### Ein Dokument drucken

1. Öffnen Sie das Dokument unter **Meine Dokumente**.
2. Klicken Sie auf **Drucken**.
3. Bittet Skanolia um Strg + P? Drücken Sie die Tasten im geöffneten Programm.

Dieselbe Schaltfläche sehen Sie gleich nach dem Speichern.

Es druckt das Programm, mit dem Ihr Computer solche Dateien öffnet. Möchten Sie Drucker, Seiten oder Anzahl wählen? Klicken Sie auf **Mehr**, dann auf **In anderem Programm öffnen**. Drucken Sie von dort.

<a id="email"></a>
### Ein Dokument per E-Mail senden

1. Klicken Sie nach dem Speichern auf **Datei kopieren**.
2. Beginnen Sie in Ihrem E-Mail-Programm eine neue Nachricht.
3. Klicken Sie in das Textfeld der Nachricht und drücken Sie Strg + V.

Haben Sie das Dokument schon früher gespeichert? Öffnen Sie es, dort ist dieselbe Schaltfläche. Erscheint kein Anhang, klicken Sie auf **Im Ordner anzeigen**. Ziehen Sie die Datei dann in die Nachricht.

Eine große Datei kommt per E-Mail manchmal nicht durch. Kreuzen Sie dann beim Speichern **Auch eine kleinere Kopie zum Senden erstellen** an. Oder klicken Sie gleich danach auf **Zum Senden verkleinern**, falls Sie diese Schaltfläche sehen.

Ist die kleinere Datei fertig? Klicken Sie auf **Kleinere Datei kopieren** und fügen Sie sie in die Nachricht ein. Die volle Datei bleibt. Prüfen Sie vor dem Senden das Kleingedruckte in der kleineren.

<a id="delete"></a>
### Ein Dokument löschen und zurückholen

![Offenes Dokument im dunklen Design, rechts die Schaltfläche In den Papierkorb](obrazy/de/08-reader.png)

1. Öffnen Sie das Dokument unter **Meine Dokumente**.
2. Klicken Sie auf **In den Papierkorb**.
3. War das ein Versehen? Klicken Sie sofort auf **Rückgängig**.

**Rückgängig** verschwindet, wenn Sie noch etwas löschen oder den Bereich wechseln. Auch nach dem Schließen des Programms ist es weg. Suchen Sie die Datei dann im Papierkorb von Windows.

Der Originalscan bleibt im Programm. Soll er auch weg? Öffnen Sie **Einstellungen** › **Erweitert** und schalten Sie **Seltene Optionen zeigen** ein. Wählen Sie dann unter **Meine Dokumente** die Ansicht **Originale der Scans**.

Öffnen Sie dort den Scan und klicken Sie auf **In den Papierkorb**. Löschen Sie jede Seite einzeln. Alle Originale auf einmal löschen Sie so: [Die Programmdaten löschen](#erase). Dann sind auch Einstellungen und Erinnerungen weg.

## Werkzeuge

<a id="tools"></a>
### Wo die Werkzeuge sind

![Links die Liste der Werkzeuge, rechts die Seite, für die sie gelten](obrazy/de/20-tools.png)

1. Öffnen Sie **Werkzeuge**. Rechts sehen Sie eine Seite.
2. Brauchen Sie eine andere? Klicken Sie auf **Andere Seite** und wählen Sie sie aus.
3. Klicken Sie auf ein Werkzeug.

Dieselben Werkzeuge finden Sie unter **Start**. Sie gehen auch ohne Scanner.

<a id="text"></a>
### Text aus einem Scan kopieren

![Links ein Feld mit dem erkannten Text, rechts die Seite einer Rechnung](obrazy/de/11-text.png)

1. Wählen Sie unter **Werkzeuge** eine Seite und klicken Sie auf **Text aus Scan kopieren**.
2. Klicken Sie auf die grüne Schaltfläche **Text lesen**.
3. Vergleichen Sie den Text mit dem Blatt und verbessern Sie ihn.
4. Klicken Sie auf **Text kopieren**.
5. Fügen Sie den Text in einem anderen Programm mit Strg + V ein.

Möchten Sie den Text aller Seiten auf einmal? Klicken Sie statt Schritt 2 auf **Ganzes Dokument nehmen (3 Seiten)**.

Skanolia liest Polnisch, Englisch, Deutsch und Russisch. Bei Handschrift ist darauf kein Verlass. **Durchsuchbares PDF speichern** speichert nur diese eine Seite.

<a id="split"></a>
### Ein Dokument in einzelne Dateien teilen

![Seiten, auf drei Dateien verteilt, daneben der Ordnername und die Schaltfläche zum Speichern der drei Dateien](obrazy/de/28-split.png)

1. Öffnen Sie das Dokument unter **Meine Dokumente**.
2. Klicken Sie auf **Mehr**, dann auf **In einzelne Dateien teilen**.
3. Klicken Sie dort zwischen die Seiten, wo das nächste Schreiben beginnt.
4. War das ein Versehen? Klicken Sie auf **Mit Datei 1 verbinden**.
5. Klicken Sie auf **3 Dateien speichern**.

Die neuen Dateien kommen in einen neuen Ordner. Das ursprüngliche Dokument bleibt unverändert. Es muss mindestens 2 Seiten haben.

<a id="black-out"></a>
### Daten auf einer Kopie schwärzen

![Laborbefund mit schwarzen Feldern, daneben die Liste der gefundenen Nummern](obrazy/de/12-black-out.png)

1. Öffnen Sie ein Dokument, klicken Sie auf **Mehr**, dann auf **Daten auf Kopie schwärzen**.
2. Klicken Sie bei den gefundenen Nummern auf **Alle schwärzen** oder einzeln auf **Schwärzen**.
3. Ziehen Sie mit der Maus über Namen, Adressen und andere Angaben.
4. Klicken Sie auf **Seite in der Kopie ansehen**. Prüfen Sie die Seite und klicken Sie auf **Nächste Seite**.
5. Klicken Sie nach der letzten Seite auf **PDF-Kopie speichern**.

![Frage nach weiteren Stellen, Liste der Nummern, Schaltfläche PDF-Kopie speichern und Seite mit schwarzen Feldern](obrazy/de/21-black-out-copy.png)

Skanolia sucht nur lange Nummern und kann welche übersehen. Namen, Adressen, Unterschriften, Telefonnummern, Handschrift und alles andere markieren Sie selbst. Muss auf einer Seite nichts schwarz werden? Klicken Sie auf **Seite unverändert lassen**.

Soll eine Nummer sichtbar bleiben? Mit **Nummern sichtbar lassen** geht es weiter.

Es entsteht ein neues PDF nur aus Bildern der Seiten. Im Original steht weiterhin alles. Senden Sie die richtige Datei: Im Namen steht „Geschwärzte Kopie“. Gleich nach dem Speichern kopieren Sie sie mit **Datei kopieren**.

Beginnen Sie unter **Werkzeuge** mit einer einzelnen Seite? Den Rest holt **Ganzes Dokument nehmen (3 Seiten)** dazu, falls Sie diese Schaltfläche sehen.

Ist eine Seite beschädigt und lässt sich nicht öffnen? Klicken Sie auf **Kopie ohne diese Seite erstellen**. Die Kopie enthält dann die übrigen Seiten. Im Dateinamen steht die Nummer der fehlenden Seite.

Haben Sie nach dem Speichern einen Fehler entdeckt? Klicken Sie auf **Ändern und neu speichern**. Es entsteht eine weitere Datei. Löschen Sie die fehlerhafte aus dem Ordner, damit Sie sie nicht senden.

<a id="codes"></a>
### Einen QR-Code oder Strichcode lesen

1. Wählen Sie unter **Werkzeuge** die Seite mit dem Code.
2. Klicken Sie auf **QR- oder Strichcode lesen**.
3. Mit **Text kopieren** können Sie den Text woanders verwenden.

Internetadressen aus Codes öffnet Skanolia nicht. Prüfen Sie die Adresse, bevor Sie sie benutzen.

<a id="same"></a>
### Gleiche Scans finden

1. Klicken Sie unter **Werkzeuge** auf **Gleiche Scans finden**.
2. Klicken Sie auf **Scans vergleichen**.
3. Sehen Sie sich die Scans mit **Bleibt** an. Klicken Sie dann auf **Übrige löschen (2)**.
4. War das ein Versehen? Klicken Sie sofort auf **Rückgängig**.

Von gleichen Scans bleibt je einer. Auch Seiten gespeicherter Dokumente bleiben. Die übrigen kommen alle auf einmal in den Papierkorb. **Rückgängig** holt sie gemeinsam zurück.

Skanolia findet nur Scans, die genau gleich sind. Wird ein Blatt zweimal gescannt, entstehen meist zwei verschiedene Scans.

<a id="reminders"></a>
### Eine Erinnerung anlegen

![Felder für Titel und Tag, daneben ein Kalenderblatt und die Liste der Erinnerungen](obrazy/de/19-reminders.png)

1. Klicken Sie unter **Werkzeuge** auf **Erinnerungen**.
2. Geben Sie bei **Worum es geht** zum Beispiel „Stromrechnung“ ein.
3. Geben Sie den Tag ein, etwa 15.01.2027. Schneller: **Morgen**, **In einer Woche** oder **In einem Monat**.
4. Klicken Sie auf **Erinnerung hinzufügen**.
5. Ist die Sache erledigt, klicken Sie auf **Erledigt**.

Möglich ist auch 15. Januar 2027. Ein Datum mit Schrägstrichen geht nicht.

Skanolia erinnert Sie nur, wenn Sie das Programm öffnen. Das geschieht ab diesem Tag, bis Sie auf **Erledigt** klicken. Tragen Sie wichtige Termine auch in Ihren Kalender ein.

<a id="backup"></a>
### Eine Sicherungskopie erstellen

![Frage, wer die Kopie öffnen soll, Schaltfläche zum Erstellen und Liste des Inhalts](obrazy/de/13-backup.png)

1. Stecken Sie einen USB-Stick oder eine zweite Festplatte an.
2. Klicken Sie unter **Werkzeuge** auf **Sicherungskopie**.
3. Wählen Sie bei **Wer soll die Kopie öffnen?** die Antwort **Jeder, ohne Code**, wenn die Kopie zu Hause bleibt.
4. Klicken Sie auf **Kopie erstellen** und wählen Sie den USB-Stick.
5. Warten Sie auf **Die Kopie ist fertig und geprüft**.

Das Fenster zeigt, was in die Kopie kommt und was nicht. Diese Kopie ist nicht verschlüsselt: Wer sie findet, kann sie öffnen. Liegt der Ordner in der Cloud? Erstellen Sie eine [Kopie mit Code](#backup-code).

Kopieren Sie auch das Installationsprogramm von Skanolia auf den USB-Stick. Es hilft auf einem neuen Computer.

Von selbst erstellt das Programm keine Kopien. Wiederholen Sie das, zum Beispiel einmal im Monat.

<a id="backup-code"></a>
### Eine Kopie mit Code erstellen

Diese Kopie ist verschlüsselt. Nehmen Sie sie, wenn Sie den USB-Stick mitnehmen oder die Kopie in der Cloud speichern.

1. Öffnen Sie **Sicherungskopie**, wählen Sie **Nur wer den Code hat** und klicken Sie auf **Kopie erstellen**.
2. Schreiben Sie den ganzen Code auf einen Zettel. Fotografieren Sie ihn nicht.
3. Klicken Sie auf **Code ist notiert** und tippen Sie den Code vom Zettel ab.
4. Klicken Sie auf **Kopie erstellen** und wählen Sie einen Ort.
5. Warten Sie auf **Die Kopie ist fertig und geprüft**.

Derselbe Zettel öffnet auch spätere Kopien. Bewahren Sie ihn getrennt von ihnen auf. Auf diesem Computer öffnet Ihr Windows-Konto die Kopie ohne Code. Das geht, bis Sie die Programmdaten löschen.

Beim Aufschreiben des Codes können Sie auch **Eigenes Passwort hinzufügen** wählen. Dann öffnet der Code oder das Passwort die Kopie.

Möchten Sie den Code lieber drucken als abschreiben? Klicken Sie auf **Zettel zum Drucken speichern**, dann auf **Zum Drucken öffnen**. Klicken Sie nach dem Drucken auf **Diese Datei löschen**.

Sehen Sie die Frage **Der Code kommt in die Cloud**? Klicken Sie auf **Nicht speichern**, dann noch einmal auf **Zettel zum Drucken speichern**. Wählen Sie einen anderen Ordner, zum Beispiel auf einem USB-Stick ohne die Kopie.

<a id="restore"></a>
### Daten aus einer Kopie zurückholen

1. Stecken Sie den USB-Stick mit der Kopie an.
2. Klicken Sie unter **Werkzeuge** auf **Sicherungskopie**, dann auf **Aus einer Kopie zurückholen**.
3. Wählen Sie die Datei der Kopie.
4. Wird ein Code verlangt? Tippen Sie ihn ab und klicken Sie auf **Kopie öffnen**.
5. Klicken Sie auf **Fehlendes zurückholen**.

Zurück kommt, was auf diesem Computer fehlt. Vorhandene Dateien bleiben unverändert. Die Einstellungen kommen nur zurück, wenn hier noch keine Dokumente sind.

Die Verbindung zur KI ist danach ausgeschaltet. Fragen Sie die KI wieder zu einem Dokument, bittet Skanolia erneut um Ihre Zustimmung.

Auf einem neuen Computer [installieren Sie zuerst Skanolia](#install). Danach richten Sie Scanner, Ordner für Dokumente und Zugriff für KI neu ein.

Auf dem Computer, der die Kopie erstellt hat, wird meist kein Code verlangt. Auf einem neuen Computer steht **Aus einer Kopie zurückholen** auch unter **Start**, solange dort noch kein Dokument ist.

## Fragen an die KI

<a id="connect-ai"></a>
### Ein KI-Programm verbinden

![Liste von KI-Programmen mit Kästchen, die Schaltfläche KI-Programme verbinden und eine Beispielseite, wie die KI sie sieht](obrazy/de/22-connect-ai.png)

Skanolia hat keine eigene KI. Sie können ein KI-Programm verbinden, das schon auf diesem Computer ist. Alles andere geht auch ohne.

1. Öffnen Sie **Einstellungen** › **Mit KI verbinden**.
2. Kreuzen Sie Ihr Programm an und klicken Sie auf **KI-Programme verbinden**.
3. Beim ersten Mal: Lesen Sie, was die KI sieht. Einverstanden? Klicken Sie auf **Verbinden**.
4. Schließen Sie das KI-Programm und öffnen Sie es wieder.
5. Klicken Sie in Skanolia auf **Dokument zum Zeigen wählen**.

Bei mehreren Programmen ist zuerst keines angekreuzt. Kann ein Programm selbst Dateien auf dem Computer öffnen, steht dort eine Warnung. Noch kein KI-Programm? Skanolia zeigt, was Sie installieren können.

Ihr Programm fehlt in der Liste? Klicken Sie bei **Ein anderes Programm** auf **Einstellungen kopieren**. Fügen Sie sie in Ihrem Programm bei den MCP-Verbindungen ein und starten Sie es neu.

Ein einzelnes Dokument können Sie diesen Programmen nicht zeigen. Möglich ist nur [die ganze Bibliothek](#whole-library), und zwar für alle zugleich.

Programmnamen sind Marken ihrer Inhaber. Skanolia steht in keiner Verbindung zu ihnen.

<a id="ask-ai"></a>
### Die KI zu einem Dokument fragen

![Ihr Blatt neben derselben Seite mit schwarzen Feldern, rechts Fragen zur Auswahl](obrazy/de/14-ask-ai.png)

1. Öffnen Sie ein Dokument unter **Meine Dokumente** und klicken Sie auf **KI fragen**.
2. Prüfen Sie das Blatt unter **Das sieht Claude Desktop**. Weiter geht es mit **Seite 2 prüfen**.
3. Verdecken Sie, was nötig ist: Ziehen Sie mit der Maus darüber.
4. Wählen Sie eine Frage und klicken Sie auf **In Claude Desktop fragen**.
5. Drücken Sie im Fenster des KI-Programms die Eingabetaste.

Statt „Claude Desktop“ sehen Sie den Namen Ihres Programms. Ist es noch nicht verbunden, heißt die Schaltfläche **Verbinden und fragen**. In manche Programme müssen Sie die Frage einfügen. Skanolia sagt es Ihnen dann.

Die KI sieht den ganzen Scan mit den schwarzen Feldern, auch abgeschnittene Ränder. Von einem langen Dokument sieht sie die ersten 30 Seiten.

Fehlt die Schaltfläche **KI fragen**? Dann ist auf dem Computer kein KI-Programm, das sich verbinden lässt.

Fragt die KI nach dem Text, statt das Blatt zu lesen? Antworten Sie: „Es steht auf den Seiten, die ich in Skanolia zeige.“

KI kann sich irren. Prüfen Sie Beträge, Termine und Wichtiges im Schreiben selbst.

<a id="ai-waits"></a>
### Eine Seite wartet auf Ihre Entscheidung

Fragen können Sie erst, wenn jede Seite auf dem Bildschirm war oder weggelassen wurde. Die Schaltfläche **Seite 2 prüfen** führt zu der Seite, die Sie prüfen müssen.

1. Die Seite ist schlecht lesbar? Scannen Sie sie am besten deutlicher.
2. Soll die KI sie trotzdem sehen? Klicken Sie auf **Trotzdem zeigen**.
3. Sieht die Seite medizinisch aus und möchten Sie sie zeigen? Klicken Sie auf **KI zeigen**.
4. Diese von mehreren Seiten soll wegbleiben? Klicken Sie auf **Diese Seite weglassen**.

Nach **Trotzdem zeigen** sieht die KI auch Stellen, die Skanolia nicht lesen konnte. Sehen Sie dort zuerst nach, ob eine Nummer steht. Warnt Skanolia vor einem Satz, der sich an eine KI richtet? Prüfen Sie den Absender.

<a id="what-ai-sees"></a>
### Was die KI sieht

Über Skanolia sieht die KI die Seiten, die Sie zeigen. Dazu gehören Bild, Text, Titel und Tag. Bei der ganzen Bibliothek ist das anders. Dort wählt das KI-Programm selbst Seiten Ihrer Dokumente, ohne Vorschau.

Skanolia verdeckt Nummern und Codes, die es erkennt. Es kann etwas übersehen. Namen, Adressen, Beträge und Diagnosen verdeckt es nicht. Verdecken Sie sie selbst in der Vorschau.

Ein KI-Programm in der Cloud schickt die gezeigten Seiten an seine Firma. Die Firma kann damit ihre KI trainieren. Abschalten lässt sich das in den Datenschutzeinstellungen des KI-Programms. Was die Firma schon hat, kann Skanolia nicht löschen.

Manche KI-Programme öffnen selbst andere Dateien auf dem Computer, auch Scans. Verhindern kann Skanolia das nicht. Es warnt Sie davor neben dem Namen des Programms.

<a id="end-ai"></a>
### Den Zugriff der KI beenden

1. Öffnen Sie **Einstellungen** › **Mit KI verbinden**.
2. Suchen Sie **Das sieht Claude Desktop jetzt** und klicken Sie auf **Zugriff beenden**.
3. Brauchen Sie das Programm nicht mehr? Öffnen Sie **Programm trennen** und klicken Sie auf **Trennen**.

Dieselbe Schaltfläche gibt es dort, wo Sie die KI fragen. Der Zugriff auf ein Dokument endet nach einer Stunde auch von selbst. Bis dahin gilt er sogar, wenn Skanolia geschlossen ist.

Was die KI schon gelesen hat, bleibt in ihrem Programm. Zeigen Sie ihr ein neues Dokument, endet der Zugriff auf das vorige. Was die KI über Skanolia angesehen hat, zeigt die Liste **Was KI gesehen hat**.

Soll die KI ein Dokument über Skanolia nie sehen? Dann öffnen Sie es. Klicken Sie auf **Mehr**, dann auf **Vor KI verbergen**.

<a id="whole-library"></a>
### Der KI alle Dokumente zeigen

Für die meisten Fragen genügt ein Dokument. Hier wählt das KI-Programm selbst, welche Seiten es öffnet. Eine Vorschau gibt es nicht.

Zur Bibliothek gehören die Seiten der Dokumente unter **Meine Dokumente**. Ungespeicherte Seiten, dort gelöschte Dokumente und geschwärzte Kopien gehören nicht dazu.

Was Sie in einer Kopie geschwärzt haben, bleibt im Dokument unter **Meine Dokumente** lesbar. Soll die KI es nicht sehen? Verbergen Sie dieses Dokument mit **Vor KI verbergen**. Oder zeigen Sie statt der Bibliothek ein einzelnes anderes Dokument.

1. Verbinden Sie ein KI-Programm und öffnen Sie **Einstellungen** › **Mit KI verbinden**.
2. Klappen Sie **Ganze Bibliothek** auf und klicken Sie auf **Ganze Bibliothek zeigen**.
3. Lesen Sie die Frage. Einverstanden? Klicken Sie noch einmal auf **Ganze Bibliothek zeigen**.

Die Erlaubnis gilt 24 Stunden. Die KI sieht die Titel und höchstens 60 Seiten, 30 pro Stunde. Mit **Zugriff beenden** endet sie früher.

Ist die Grenze erreicht, erscheint neben dem Programmnamen **Mehr erlauben**. Nach Ihrer Bestätigung gelten neue 24 Stunden und weitere 60 Seiten.

Mit **Vor KI verbergen** verborgene Scans bleiben verborgen. Auch medizinische und schlecht lesbare Seiten gibt Skanolia nicht weiter. Es kann aber welche übersehen.

## Einstellungen und Datenschutz

<a id="language"></a>
### Sprache und Textgröße ändern

![Einstellungen: Aussehen des Fensters, Regler für die Textgröße, rechts die Liste der Bereiche](obrazy/de/15-settings.png)

1. Öffnen Sie **Einstellungen**.
2. Schieben Sie den Regler **Textgröße**. Der Satz darunter zeigt die neue Größe.
3. Klicken Sie auf **Sprache** und wählen Sie Polnisch, Englisch, Deutsch oder Russisch.

Auf der ersten Seite der Einstellungen wählen Sie ein helles oder dunkles Design. Mit **Ruhige Bewegung** gleitet auf dem Bildschirm nichts mehr.

<a id="privacy"></a>
### Kommen meine Scans ins Internet?

Skanolia hat keine Funktion, die Scans ins Internet schickt. Sie legen kein Konto an. Das Programm verbindet sich nur mit Scannern in Ihrem Netzwerk.

Eine Datei kann den Computer auf drei Wegen verlassen. Ist der Ordner mit einer Cloud wie OneDrive verbunden, schickt sie die Cloud. Zeigen Sie einem KI-Programm Seiten, schickt sie das KI-Programm. Oder Sie senden die Datei selbst.

Scans und Dokumente auf der Festplatte sind nicht verschlüsselt. Wer Ihr Windows-Konto benutzt, kann sie öffnen. Verschlüsselt ist nur der Text, den das Programm für die Suche speichert.

Wir haben .NET-Netzwerkereignisse bei synthetischen Tests und bei drei getrennten Seitenübertragungen von einem Canon TS3300 über HTTP erfasst. Dies ist eine Teilmessung.

<a id="erase"></a>
### Die Programmdaten löschen

1. Öffnen Sie **Einstellungen** › **Datenschutz**.
2. Klicken Sie bei **Programmdaten löschen** auf **Daten löschen**.
3. Lesen Sie die Frage und klicken Sie noch einmal auf **Daten löschen**.

Originalscans, gespeicherter Text, Listen, Scannernamen, Erinnerungen und Einstellungen sind dann endgültig weg. Gespeicherte Dokumente und Sicherungskopien bleiben. Das Programm schließt sich.

Sie können auch weniger löschen. **Text löschen** entfernt nur den Text für die Suche. **Liste leeren** leert **Meine Dokumente** und löscht den gespeicherten Text dieser Dokumente. Die Dateien bleiben im Ordner.

Haben Sie eine Sicherungskopie mit Code? Suchen Sie zuerst den Zettel oder das Passwort. Sind die Daten gelöscht, öffnet dieser Computer die Kopie nur noch damit.

<a id="keys"></a>
### Tasten statt Maus

| Tasten | Wirkung |
|---|---|
| Strg + Enter | Scannen |
| Strg + S | Dokument speichern |
| Esc | Scan stoppen, Frage schließen oder zurück |
| Strg + Z | Entfernen der Seite rückgängig machen |
| Alt + 1, Alt + 2, Alt + 3 | Start, Meine Dokumente, Werkzeuge |
| F1, Strg + Komma | Hilfe, Einstellungen |
| Strg + F | Suchen, im Bereich Meine Dokumente |
| Strg + Plus, Strg + Minus | Größer, kleiner |
| Strg + 0, Strg + 2 | Ganze Seite, Seitenbreite |
| F11 | Im Vollbild lesen, im geöffneten Dokument |
| Alt + ←, Alt + → | Gewählte Seite verschieben |

<a id="uninstall"></a>
### Deinstallieren und was dabei bleibt

1. Schließen Sie Skanolia.
2. Öffnen Sie in Windows Einstellungen › Apps › Installierte Apps.
3. Suchen Sie Skanolia und wählen Sie „Deinstallieren“.
4. Entscheiden Sie, ob Sie **Also delete my data from the app** ankreuzen.
5. Klicken Sie auf **Uninstall**.

| Was | Ohne Kreuz | Mit Kreuz |
|---|---|---|
| Gespeicherte Dokumente | bleiben | bleiben |
| Originalscans, Text für die Suche, Listen, Erinnerungen, Einstellungen | bleiben | sind endgültig weg |
| Sicherungskopien | bleiben | bleiben |

Auch dieses Fenster ist auf Englisch. **Also delete my data from the app** heißt: auch meine Daten aus dem Programm löschen.

Was bleibt, liegt im Ordner `%LOCALAPPDATA%\Skanolia`. Installieren Sie das Programm wieder, ist alles wieder da.

Haben Sie eine Sicherungskopie mit Code? Suchen Sie vor dem Ankreuzen den Zettel oder das Passwort. Sind die Daten gelöscht, öffnet dieser Computer die Kopie nur noch damit.

## Etwas funktioniert nicht

<a id="no-scanner"></a>
### Der Computer findet den Scanner nicht

![Scanner mit losem Kabel, die Meldung Kein Scanner gefunden und die Schaltfläche Erneut suchen](obrazy/de/09-no-scanner.png)

1. Schalten Sie den Drucker mit Scanner ein und warten Sie eine Minute.
2. Verbinden Sie ihn per USB-Kabel oder mit demselben WLAN wie den Computer.
3. Ist ein VPN an? Schalten Sie es kurz aus.
4. Klicken Sie auf **Erneut suchen**.
5. Immer noch nichts? Klicken Sie auf **Hilfe bei der Scannersuche**.

Skanolia gibt dann einen Tipp oder öffnet die Hilfe. Genauer prüfen Sie unter **Hilfe** › **Scanner und Computer prüfen**.

**Scannertreiber nötig** heißt: Windows kann mit dem Scanner noch nicht sprechen. Laden Sie den Treiber von der Website des Druckerherstellers und installieren Sie ihn. Stecken Sie danach das Kabel neu ein.

Einen Netzwerkscanner können Sie auch selbst hinzufügen: **Einstellungen** › **Scanner** › **Scanner über die Adresse hinzufügen**. Die Adresse steht auf der Anzeige des Druckers.

**Der Scanner ist beschäftigt**, tut aber nichts? Brechen Sie den Scan an seinem Bedienfeld ab und scannen Sie erneut.

**Die Verbindung ist nicht geschützt** heißt: Der Scanner sendet Scans unverschlüsselt. Sie können ihn dort trotzdem hinzufügen, mit `http://` vor der Adresse. Stimmen Sie nur in einem Netzwerk zu, dem Sie vertrauen. Andere im selben Netzwerk könnten die Scans sehen.

<a id="trust"></a>
### Skanolia fragt, ob das wirklich mein Scanner ist

Das Gerät meldet sich anders als Ihr Scanner. Es kann ein fremdes Gerät sein. Ihre Antwort gilt nur für die Adresse, die in der Frage steht.

1. Sie wissen nicht, was sich geändert hat? Klicken Sie auf **Nicht verbinden**.
2. Der Scanner wurde repariert oder neu eingerichtet? Klicken Sie auf **Diesem Scanner vertrauen**.

<a id="jam"></a>
### Papierstau

![Zerknittertes Blatt im Einzug, das Wort Papierstau und eine Schaltfläche zum Weiterscannen](obrazy/de/10-paper-jam.png)

1. Nehmen Sie das Blatt heraus, wie es die Anleitung des Druckers beschreibt.
2. Richten Sie die übrigen Blätter aus und legen Sie sie in den Einzug.
3. Klicken Sie auf **Ab Blatt 4 weiterscannen**. Die Nummer nennt das Programm.
4. Prüfen Sie am Ende, ob alle Seiten da sind.

Schon gescannte Seiten bleiben im Dokument. Hat sich gleich das erste Blatt gestaut, heißt die Schaltfläche **Erneut scannen**.

<a id="recovered"></a>
### Das Programm wurde vor dem Speichern geschlossen

1. Öffnen Sie Skanolia noch einmal.
2. Unter **Start** sehen Sie **Dokument fertigstellen**.
3. Klicken Sie auf **Seiten ansehen** und prüfen Sie sie.
4. Speichern Sie das Dokument.

Sie brauchen diese Seiten nicht? Klicken Sie auf **Neu beginnen**. Das Programm fragt nach, und direkt danach können Sie es rückgängig machen.

<a id="missing-file"></a>
### Das Programm findet eine Datei nicht

**Datei fehlt** erscheint, wenn eine Datei außerhalb von Skanolia verschoben oder umbenannt wurde. Klicken Sie auf dieses Dokument, dann sehen Sie die Schaltflächen.

1. Sie wissen, wo die Datei ist? Klicken Sie auf **Datei suchen** und wählen Sie sie.
2. Es gibt sie nicht mehr? Klicken Sie auf **Erneut speichern**, falls die Schaltfläche da ist.
3. Sie brauchen das Dokument nicht? Klicken Sie auf **Aus der Liste entfernen**.

<a id="no-help"></a>
### Nichts hat geholfen

[Schreiben Sie uns](../SUPPORT.md), auf Englisch oder Polnisch. Auch die Hilfeseite ist auf Englisch. Beschreiben Sie, was Sie tun möchten und was Sie auf dem Bildschirm sehen. Hängen Sie nie einen echten Scan oder das Foto eines Schreibens an.

## Was noch nicht geprüft ist

<a id="mac"></a>
### Läuft es auf einem Mac?

Die Mac-Version lief noch nie auf einem echten Mac. Sie kann bisher auch weniger. Sie scannt nur mit Netzwerkscannern, liest keinen Text und verbindet sich nicht mit KI. Dieses Handbuch beschreibt Windows.



<a id="unknown"></a>
### Was sonst noch offen ist

Diese Version wurde bisher mit einem Scanner ausprobiert, dem Canon TS3300. Er war im Netzwerk, das Blatt lag auf dem Glas, dazu Windows 11. Einzug, USB-Kabel, ein echtes KI-Programm und Windows 10 sind noch nicht geprüft. Beginnen Sie mit einem Blatt, auf dem nichts Wichtiges steht.

<!-- Próba: Canon TS3300, sieć, szyba, Windows 11, 29.12.2026 -->
