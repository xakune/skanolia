<!-- lang: en -->
# Privacy

[Polski](PRIVACY.pl.md) · Version 1.0.1, release candidate, **30 December 2026**

Your scans stay on your computer unless you or a program you chose puts them somewhere else. The program does not send scans to the publisher during ordinary scanning. Do not attach them to support requests.

This notice describes the program on Windows. The Mac version hasn't been run on a real Mac yet. It also does less for now. It scans only with a network scanner, doesn't read text and doesn't connect to AI.

## What does Skanolia keep?

| What | Where | Encrypted? |
|---|---|---|
| Your documents | the folder you chose, at first Documents › Skanolia | no |
| Original scans, unsaved pages, lists, remembered scanners, settings, reminders, the list of what AI saw | `%LOCALAPPDATA%\Skanolia\Documents` | no |
| Text read from your pages, used for the search | the same place, file `texts-v1.bin` | yes, by Windows |
| A log of errors, without file names and without text from your documents | `%LOCALAPPDATA%\Skanolia\Logs` | no |

Your Windows account protects these files. Programs running in your account can read them, and that includes the encrypted text.

### Text for the search

When Skanolia reads the text of a page, it keeps the words so that the search can find the document. This is on from the start, for up to 10,000 pages. Windows encrypts this file with the key of your account. Another account, or another computer with a copy of the file, can't open it. The text doesn't go into backups, into the error log or to AI apps through Skanolia.

You can turn off “Search by words on the pages” under Settings › Privacy. This deletes the text. “Delete the text” there deletes it and leaves the search on. As with other deleted files, traces may stay on the disk.

### PDF files and tools

- A searchable PDF and a TXT file contain the text of the page. Windows Search may index them.
- A copy with blacked-out data is a new PDF made of pictures, with no text underneath. The original, earlier files, backups and the kept text still hold the data. Suggestions can miss a number. The program doesn't look for names, addresses or handwriting, so look at every page.
- Text you copy goes to the clipboard. Skanolia asks Windows to leave it out of the clipboard history. Other programs can still read it.
- When you print, Skanolia hands the file to the program Windows uses for that kind of file. It may be a browser or another company's program, with its own rules.
- If a save is interrupted, a folder with a name like `.skanolia-….part` may stay beside your documents. It can hold the whole document. The next save to that folder removes it.

### Deleting

A deleted scan or document leaves the list at once. It goes to the Recycle Bin when you delete the next one, leave the list or close the program. Until then “Undo” works. The tool “Find identical scans” works the same way and deletes all the scans you don't need at once. When you delete a document, its original scans stay. To delete a single original, turn on “Show rarely used options” under Settings › Advanced. Then open “My documents”.

“Delete data” under Settings › Privacy is intended to remove local application data. Check the result and any errors. This does not erase copies held by other providers. Documents you saved and backups stay. The uninstaller asks about the same data; the box is empty at first.

## What goes over the network?

Skanolia talks to scanners on your home network, also in the background: it looks for them, asks if they are ready and receives pages. It has no account, no usage tracking and no crash reports, and it doesn't look for new versions by itself. We monitored .NET network events during synthetic tests and during three separate page acquisitions from a Canon TS3300 over HTTP. This is a partial measurement.

When Skanolia connects to a scanner itself, pages usually travel encrypted. When you first use a network scanner, Skanolia keeps a fingerprint of its key on this computer. Later it recognizes the scanner by that key. It refuses a device with another key at the same address until you click “Trust this scanner”. Until then, no page is scanned from that device. The first connection can't be verified.

Skanolia connects to a scanner without encryption only after you enter its address and agree. It then keeps that address. Others on your network can read or change such pages.

Windows can also receive a page, through the driver of the scanner. That happens when a scanner works only through Windows, or when it refuses Skanolia and is also added in Windows. Windows and the driver then decide whether the page travels encrypted. Skanolia doesn't check it. It only remembers that the last page came this way.

Scanner drivers and Windows itself are separate programs with their own rules.

**Cloud folders.** A file saved in a folder synced by OneDrive, Dropbox, Google Drive or iCloud is uploaded by that service. Skanolia asks once for each such folder it recognizes. For a backup without a code and for the page with the code, it asks every time. It can't recognize all such folders.

## Is a backup encrypted?

You choose.

- **“Anyone, without a code”** isn't encrypted. Anyone who has the file can open it. If you save it in a folder that Skanolia recognizes as a cloud folder, it asks first and offers a backup with a code.
- **“Only someone with the code”** is encrypted. A code from a paper card opens it, or a password if you set one. Without them, only the Windows account that made it can open the backup, and only until you delete the program's data there. We can't help.

The page with the code that you print is an ordinary PDF. Delete the file after printing. Don't keep it in the cloud together with the backup. The number of the card, the dates and the number and sizes of the scans can be read without the code.

Backups don't run by themselves. A backup holds the original scans, your documents, reminders and settings. It also holds the full scans of documents you blacked out. Don't give it to someone who should only see the blacked-out copy.

After you restore a backup, access for AI is off, and Skanolia asks for your consent again.

## What does an AI app see?

Through Skanolia, nothing, until you connect it and show it something. An app that opens files by itself can read your scans even when it isn't connected. Skanolia has no AI of its own. Its connector runs on your computer and has no network code.

- The app gets the document you show it, for 60 minutes or until you click “End access”. That means the text, smaller pictures, the title and the day, for up to 30 pages. This also works while Skanolia is closed.
- Apps you pasted the copied settings into share one access. You cannot show them a single document, only the whole library, to all of them at once.
- Showing the whole library is a separate choice. For 24 hours the app picks pages itself from the documents in “My documents”, and you get no preview. It can see up to 200 titles and 60 pages, at most 30 an hour. When it reaches the limit, you can click “Allow more”. That is a new consent: another 24 hours, with the limit counted from the start.
- The library doesn't include unsaved pages, the originals of documents deleted from the list or blacked-out copies. If you blacked out a listed document in a separate copy, AI may see its full page. If it shouldn't, show it just one document or hide that scan from AI. Skanolia doesn't hand over hidden scans, or pages it takes for medical or couldn't read well. It can miss some.
- **An app that can run commands, such as ChatGPT with Codex, Claude Code, VS Code, Cursor or Gemini CLI, can open the unencrypted scan files directly, without Skanolia.** The limits above don't apply to that.

A cloud AI sends what it gets to its company. That company may keep it outside the European Economic Area. Depending on your plan and settings, it may also use it to improve its models. Read its terms first. Skanolia can't limit or delete what was sent.

Before a page is handed over, Skanolia covers the numbers and codes it recognizes and the places it couldn't read. It can miss some. It doesn't cover names, addresses, amounts or diagnoses. AI sees them unless you cover them. AI sees the whole scan with the covered places, including edges you cropped in the document. You can send a question about a document only after every page was on the screen or left out. The pages of the whole library go without a preview.

Text hidden in a scan can try to mislead an AI app. Skanolia can't prevent that.

“What AI saw” lists for 30 days which pages were given out, without their content. To connect an app, Skanolia adds an entry to its settings file and keeps copies of the earlier file beside it, the last three. Such a copy may hold passwords the app had there. The copies stay until you delete them. Claude Code changes its own file with its own command, so there is no copy for it. Disconnecting ends the access at once. An entry added through a link (VS Code, LM Studio) or by hand stays in that app until you remove it there.

App names are trademarks of their owners. Skanolia is not affiliated with them.

## When you write to us

Sebastian Tylkowski is the controller for data used to handle your message. For privacy and support enquiries, contact support@xakune.com.

We accept reports by email only. Sharing data is voluntary. We need a reply address, your description and the technical details necessary to resolve the issue. Do not send real scans, passwords, keys or other people's data. We do not publish reporter details.

We provide support, investigate errors and secure the program in our legitimate interest in resolving problems and protecting users (GDPR Article 6(1)(f)). Where handling a complaint is necessary to perform a contract with you, Article 6(1)(b) applies. If a legal duty requires action or record keeping, Article 6(1)(c) applies to that duty. Establishing, exercising or defending claims serves our legitimate interest in protecting our rights (Article 6(1)(f)).

### Recipients and retention

OVHcloud hosts the mailbox through Zimbra. We do not forward mail to another mailbox. We close cases after a final reply or completion of the work. We retain support correspondence, complaints and security reports for 12 months after closure so that we can revisit the solution if the problem recurs.

The 12 months apply to our case correspondence. The email service filters messages for spam and malware. Reporting a filtering error may result in the provider and its partners reviewing message content and metadata. Blocked messages are subject to separate rules under the [OVHcloud Zimbra terms in Polish](https://contract.eu.ovhapis.com/1.0/pdf/Zimbra-pl.pdf).

If an incident must be documented, a dispute resolved or a legal duty met, we retain only necessary information. The duration depends on the time needed to document and handle the incident, the conclusion of proceedings, applicable limitation periods or statutory retention requirements. We delete unnecessary data once the reason for retention ends.

You also have the right to data portability where the GDPR provides for it. You can request access, correction, erasure or restriction of processing under the GDPR. **Where processing relies on legitimate interests, you may object on grounds relating to your particular situation.** Contact us at the address above. You can also complain to the competent supervisory authority, in Poland the President of UODO.

## Download page

Downloading installers or fixes from GitHub Releases connects your browser to GitHub. See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
