<!-- lang: en -->
![Skanolia · Scan to PDF. Search by keyword. · Windows x64](docs/obrazy/okladka-en.png)

**English** · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Русский](README.ru.md)

**[Releases](https://github.com/xakune/skanolia/releases)**　·　[User guide](podrecznik/en.md)　·　[Engineering](ENGINEERING.md)　·　[Support](SUPPORT.md)

## Scan, review and search on your own PC.

Skanolia turns paper into searchable PDFs. Your scans stay on your computer. Free for personal and business use, with no ads or account required.

> **Skanolia 1.0.1 Public Preview** · **[Download for Windows x64](https://github.com/xakune/skanolia/releases/tag/v1.0.1)**

### 01　Scan a rental agreement

Start with the scanner and paper size in view. Recent files and tools are one click away.

![Scanner and recent documents in the dark sea theme](docs/obrazy/1-skanuj-en.png)

*Screenshots use sample data. Select an image to see the details.*

### 02　Three pages, one file

Check the page order, rotate a sheet or adjust the crop. Enable text recognition when saving to make the PDF searchable.

![A three-page contract ready to save in the light theme](docs/obrazy/2-sprawdz-en.png)

### 03　Find the clause you remember

Type **deposit** to find the agreement by its contents. You can also filter by date and redact a separate copy before sharing it.

![Document library with sample files, thumbnails and dates](docs/obrazy/3-dokumenty-en.png)

<details>
<summary>Show the search result</summary>

![A search for deposit returns the sample rental agreement](docs/obrazy/4-szukaj-en.png)

</details>

## How it works

OCR runs locally. If a document returns no words, Skanolia can retry with higher contrast on a temporary copy. The original scan stays intact.

**[Engineering notes and test results](ENGINEERING.md)** · [Version history](CHANGELOG.md) · [Privacy](PRIVACY.md)

## Install on Windows

**Which file should I choose?**

- For your own PC　**`Skanolia-Setup.exe`**
- For administrators　**[`Skanolia.msi`](DEPLOY.md)**

**Requirements**

- A computer with 64-bit Windows 11 and an Intel or AMD processor. The installer also accepts Windows 10 (version 22H2), which has not been tested yet.
- A printer with a scanner, connected by USB cable or to the same home network. Some need a driver from their maker.

You don't need an account or an administrator password.

**The EXE and MSI installers are unsigned. Windows may show an unknown publisher warning.** Before opening a file, [verify its SHA-256 checksum](SECURITY.md#is-the-file-the-real-one). A checksum lets you compare file contents. It does not authenticate the publisher. Stop if the values differ, Windows blocks the installation or you are unsure. Keep security features enabled.

1. Download `Skanolia-Setup.exe` from [Releases](https://github.com/xakune/skanolia/releases/tag/v1.0.1).
2. Open the file and click “Install”.
3. Read the terms. You can save a copy. If you agree, select the checkbox and click **Continue**.
4. Find Skanolia in the Start menu.

For many computers: `Skanolia.msi`. [Administrator guide](DEPLOY.md).

## Privacy and limitations

Skanolia saves scans on your computer. Your Windows account controls access to the files. Skanolia does not encrypt them.

A connected AI app may send the pages to its company. Skanolia covers numbers it recognizes, but it can miss some, and it doesn't cover names. More in the [privacy notice](PRIVACY.md).

In tests with a Canon TS3300 we acquired a flatbed image over unencrypted HTTP. Before the OCR update, at 300 dpi all nine targets were found on a plain printout and no words on another sheet. Synthetic tests after the update still show errors on striped backgrounds. Verify the result before use and retain the original.

<details>
<summary>Test coverage before release</summary>

- Hardware testing covered the flatbed of one networked Canon TS3300 on Windows 11. Feeders and USB connections remain untested.
- Windows 10 and live integrations with external AI applications remain untested.
- The macOS build has not been tested on Apple hardware. It supports network scanners only and has no OCR or AI integration.
- Network coverage is partial. We monitored .NET network events during synthetic tests and during three separate page acquisitions from a Canon TS3300 over HTTP. This is a partial measurement.
- Native-speaker review of the German and Russian translations is pending.

Keep a separate backup of important documents.

</details>

## Support and terms

Look in the [user guide](podrecznik/en.md), then [tell us](SUPPORT.md). Never attach a real scan.

Skanolia is closed source. You may use it free of charge at home and at work. Do not modify or sell it. Share the official release link. [Terms of use](EULA.md)

---

Author and publisher **Sebastian Tylkowski** · support@xakune.com
