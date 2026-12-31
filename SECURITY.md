<!-- lang: en -->
# Security

[Polski](SECURITY.pl.md)

## How do I report a security hole?

Email support@xakune.com privately with the subject “Skanolia security”. Do not post details of the vulnerability publicly.

Tell us the version, what you did and what happened. Use made-up pages, never a real scan.

We will reply by email after reviewing your report. We describe fixes in the official release. We do not publish reporter details.

## Which version gets fixes?

The newest one. Skanolia doesn't look for new versions by itself, so visit [Releases](https://github.com/xakune/skanolia/releases) from time to time. To hear about them by email, choose Watch › Custom › Releases on this page (needs a GitHub account).

## Is the file the real one?

Every file has a checksum, a long row of 64 letters and digits. Compare two such rows.

1. Download `SHA256SUMS.txt` from the release page and open it. Find the line with the name `Skanolia-Setup.exe`.
2. Open the Start menu, type PowerShell and press Enter.
3. Copy the line below, paste it into the new window and press Enter.
4. Compare the result with the line you found in step 1. Capital and small letters count as the same.

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath "$env:USERPROFILE\Downloads\Skanolia-Setup.exe").Hash
```

For MSI deployment, repeat the steps with `Skanolia.msi`. Verify `EULA.txt` before acceptance as well. Choose the matching line for each file.

Red text usually means that the file isn't in your Downloads folder. Are the rows different? Don't open the file. Download it again.

Not sure how to do this? Ask someone who knows computers, or wait for a signed version.

A checksum lets you compare file contents. It does not authenticate the publisher. Stop if the values differ, Windows blocks the installation or you are unsure. Keep security features enabled.

## What are the known limits?

**On your computer**

- Skanolia doesn't encrypt your scans, documents and settings. Windows encrypts the text kept for the search, but programs in your account can still open it.
- The parts that read pages and codes run apart from the window, with a time and memory limit. They still have the same rights to files as your account.
- A backup made without a code can be damaged or replaced by someone else. Skanolia notices damage, not forgery. Restore only backups you trust.
- Suggestions for blacking out can miss a number. The program doesn't look for names, addresses or handwriting. The original stays.

**With scanners**

- Skanolia remembers the key of a network scanner when you first use it. That first connection can't be verified.
- If a device with another key answers at your scanner's address, Skanolia refuses it and asks you. No page is scanned from that device until you answer. Your own scanner looks the same after a repair or a reset. If nothing like that happened, click “Don't connect”.
- Any device on the network can give any name, so a name proves nothing. A scanner that was reset may appear in the list as a new one.
- A scanner without encryption sends pages that others on the same network can read or change. Skanolia connects to one only after you enter its address and agree. It recognizes such a scanner only by its address and by what it says about itself.
- When a scanner refuses Skanolia and is also added in Windows, Windows may receive the page through its driver. Whether that page travels encrypted then depends on Windows and the driver. Skanolia doesn't check it.
- Nobody has tried these protections on real scanners yet.

**With AI apps**

- Covering numbers can miss some. It isn't a guarantee. Names, addresses and amounts stay visible unless you cover them. You can send a question about a document only after you have looked at every page or left it out.
- If you show the whole library, the AI app picks pages itself from the documents in “My documents”, and you get no preview. If you blacked out a document in a separate copy, AI may see its full page.
- Hidden text in a scan can try to mislead a connected app. Skanolia can't rule that out.
- An app that can run commands can open your scans without Skanolia.

**About this version**

- It has no digital signature.
- Nobody outside the project has reviewed the code.
- The Mac version hasn't been run on a real Mac yet. It scans only with a network scanner, doesn't read text and doesn't connect to AI.
