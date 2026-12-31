<!-- lang: de -->
![Skanolia · Als PDF scannen. Im Text suchen. · Windows x64](docs/obrazy/okladka-de.png)

[English](README.md) · [Polski](README.pl.md) · **Deutsch** · [Русский](README.ru.md)

**[Versionen](https://github.com/xakune/skanolia/releases)**　·　[Handbuch](podrecznik/de.md)　·　[Technik (EN)](ENGINEERING.md)　·　[Hilfe (EN)](SUPPORT.md)

## Dokumente direkt auf dem PC scannen, prüfen und durchsuchen.

Skanolia erstellt durchsuchbare PDFs. Ihre Scans bleiben auf Ihrem PC. Kostenlos für Privatpersonen und Unternehmen, ohne Werbung und ohne Konto.

> **Skanolia 1.0.1 Public Preview** · **[Für Windows x64 herunterladen](https://github.com/xakune/skanolia/releases/tag/v1.0.1)**

### 01　Mietvertrag scannen

Prüfen Sie Scanner und Papierformat. Auch die letzten Dokumente und Werkzeuge finden Sie auf dem Startbildschirm.

![Scanner und zuletzt verwendete Dokumente im dunklen Design](docs/obrazy/1-skanuj-de.png)

*Die Bildschirmfotos zeigen Beispieldaten. Klicken Sie zum Vergrößern auf ein Bild.*

### 02　Drei Seiten, eine Datei

Prüfen Sie die Reihenfolge, drehen oder beschneiden Sie die Seiten. Aktivieren Sie beim Speichern die Texterkennung für durchsuchbare PDFs.

![Vorschau eines dreiseitigen Vertrags im hellen Design](docs/obrazy/2-sprawdz-de.png)

### 03　Die Klausel zur Kaution finden

Suchen Sie nach **Kaution**, um den Vertrag anhand seines Inhalts zu finden. Filtern Sie nach Datum oder schwärzen Sie sensible Angaben auf einer Kopie.

![Dokumente mit Beispieldateien und Datum](docs/obrazy/3-dokumenty-de.png)

<details>
<summary>Suchergebnis anzeigen</summary>

![Die Suche nach Kaution findet den Mietvertrag](docs/obrazy/4-szukaj-de.png)

</details>

## Technische Details

Die Texterkennung läuft lokal. Bleibt das Ergebnis leer, kann Skanolia eine temporäre Kopie mit höherem Kontrast verarbeiten. Das Original bleibt erhalten.

**[Architektur und Tests (EN)](ENGINEERING.md)** · [Versionsverlauf (EN)](CHANGELOG.md) · [Datenschutz (EN)](PRIVACY.md)

## Installation unter Windows

**Welche Datei brauche ich?**

- Für den eigenen PC　**`Skanolia-Setup.exe`**
- Für Administratoren　**[`Skanolia.msi`](DEPLOY.md)**

**Voraussetzungen**

- Einen Computer mit 64-Bit-Windows 11 und einem Prozessor von Intel oder AMD. Der Installer nimmt auch Windows 10 (Version 22H2) an. Dort hat das Programm aber noch niemand geprüft.
- Einen Drucker mit Scanner, per USB-Kabel oder im selben Heimnetz. Manche brauchen einen Treiber des Herstellers.

Sie brauchen kein Konto und kein Administratorkennwort. Das Programm spricht Deutsch, der Installer nur Englisch und Polnisch.

**Die EXE- und MSI-Installationsdateien haben keine digitale Signatur. Windows kann vor einem unbekannten Herausgeber warnen.** Vor dem Öffnen [prüfen Sie die SHA-256-Prüfsumme](SECURITY.md#is-the-file-the-real-one). Die Prüfsumme bestätigt nicht die Identität des Herausgebers. Brechen Sie bei einer Abweichung, einer Sperre durch Windows oder bei Unsicherheit ab. Lassen Sie die Schutzfunktionen aktiviert.

1. Laden Sie `Skanolia-Setup.exe` von der [Seite mit den Versionen](https://github.com/xakune/skanolia/releases/tag/v1.0.1).
2. Öffnen Sie die Datei und klicken Sie auf „Install“.
3. Lesen Sie die Bedingungen. Sie können eine Kopie speichern. Wenn Sie zustimmen, markieren Sie das Kästchen und klicken Sie auf **Continue**.
4. Suchen Sie Skanolia im Startmenü.

Für viele Computer gibt es `Skanolia.msi`. [Anleitung für Administratoren (Englisch)](DEPLOY.md).

## Datenschutz und Einschränkungen

Skanolia speichert Scans lokal auf Ihrem Computer. Die Dateien sind unverschlüsselt. Ihr Windows-Konto schützt den Zugriff.

Ein verbundenes KI-Programm kann Seiten an seinen Anbieter senden. Skanolia verdeckt erkannte Nummern, kann aber welche übersehen. Namen verdeckt es nicht. Mehr dazu auf Englisch: [Datenschutz](PRIVACY.md).

Beim Test mit dem Canon TS3300 wurde das Bild vom Vorlagenglas über unverschlüsseltes HTTP übertragen. Vor dem OCR-Update wurden bei 300 dpi alle neun Prüfbegriffe auf einem einfachen Ausdruck erkannt, auf einem anderen Blatt kein Wort. Synthetische Tests nach dem Update zeigen weiterhin Fehler bei gestreiftem Hintergrund. Prüfen Sie das Ergebnis und bewahren Sie das Original auf.

<details>
<summary>Was ist noch nicht geprüft?</summary>

- Weitere Scanner. Ausprobiert wurde einer: Canon TS3300 im Netzwerk, Blatt auf dem Glas, Windows 11. Einzug und USB-Kabel sind nicht geprüft.
- Windows 10 und die Verbindung mit echten KI-Programmen.
- Die Mac-Version auf einem echten Mac. Sie nutzt nur Netzwerkscanner, ohne Texterkennung und KI.
- Der gesamte Netzwerkverkehr der Anwendung. Wir haben .NET-Netzwerkereignisse bei synthetischen Tests und bei drei getrennten Seitenübertragungen von einem Canon TS3300 über HTTP erfasst. Dies ist eine Teilmessung.
- Die deutschen und russischen Texte, durch Muttersprachler.

Bewahren Sie wichtige Papiere auch woanders auf.

</details>

## Hilfe und Nutzungsbedingungen

Sehen Sie im [Handbuch](podrecznik/de.md) nach oder [schreiben Sie uns](SUPPORT.md) auf Englisch oder Polnisch. Hängen Sie nie einen echten Scan an.

Der Quellcode ist nicht öffentlich. Sie dürfen das Programm weder verändern noch verkaufen. Teilen Sie den Link zu den offiziellen Versionen. [Nutzungsbedingungen auf Englisch](EULA.md)

---

Autor und Herausgeber **Sebastian Tylkowski** · support@xakune.com
