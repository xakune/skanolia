# Skanolia user guide

Skanolia scans your papers and saves them as PDF files on your computer. Each topic is one task. Find yours and start with step one.

Words in **bold** are what you see on the screen.

**Skanolia 1.0.1 · Windows x64** · Guide updated 2026-12-31

Scanning for the first time? Read just two topics: [How to install the program](#install) and [Scan one page](#one-page).

Getting started

- [How to install the program](#install)
- [Find your way around the window](#window)
- [Scan one page](#one-page)

More than one page

- [Several pages in one PDF](#many-pages)
- [Scan a stack of sheets with the feeder](#feeder)
- [Change the color, quality and paper size](#scan-settings)

Fix a page

- [The page is upside down](#rotate)
- [The page is crooked or has ugly edges](#crooked)
- [Skanolia asks if it should fix the page](#question)
- [Remove a page or start over](#remove-page)

Saving and documents

- [Name and save a document](#save)
- [Where is my file?](#where-file)
- [Find a document from last month](#find)
- [Open and read a document](#read)
- [Print a document](#print)
- [Send a document by email](#email)
- [Delete a document and undo it](#delete)

Tools

- [Where the tools are](#tools)
- [Copy text from a scan](#text)
- [Split a document into separate files](#split)
- [Black out details on a copy](#black-out)
- [Read a QR code or barcode](#codes)
- [Find identical scans](#same)
- [Set a reminder](#reminders)
- [Make a backup](#backup)
- [Make a backup with a code](#backup-code)
- [Restore data from a backup](#restore)

Questions for AI

- [Connect an AI app](#connect-ai)
- [Ask AI about a document](#ask-ai)
- [A page waits for your decision](#ai-waits)
- [What AI sees](#what-ai-sees)
- [End the AI's access](#end-ai)
- [Show AI all your documents](#whole-library)

Settings and privacy

- [Change the language and text size](#language)
- [Do my scans go to the internet?](#privacy)
- [Delete Skanolia's data](#erase)
- [Keys instead of the mouse](#keys)
- [Uninstall and see what stays](#uninstall)

Something isn't working

- [The computer can't find the scanner](#no-scanner)
- [Skanolia asks if this is really my scanner](#trust)
- [Paper jam](#jam)
- [The program closed before I saved](#recovered)
- [Skanolia can't find a file](#missing-file)
- [Nothing helped](#no-help)

What we haven't tested yet

- [Does it work on a Mac?](#mac)
- [What else is unknown?](#unknown)

## Getting started

<a id="install"></a>
### How to install the program

Before opening a file, [verify its SHA-256 checksum](../SECURITY.md#is-the-file-the-real-one).

1. Open the file you downloaded, `Skanolia-Setup.exe`.
2. Does Windows show a warning? Read what to do below these steps.
3. Leave **Icon on the desktop** checked if you want a shortcut.
4. Click **Install**.
5. Read the terms. You can save a copy. If you agree, select the checkbox and click **Continue**.
6. When it's done, click **Open Skanolia**.

**The EXE and MSI installers are unsigned. Windows may show an unknown publisher warning.** Before opening a file, [verify its SHA-256 checksum](../SECURITY.md#is-the-file-the-real-one). A checksum lets you compare file contents. It does not authenticate the publisher. Stop if the values differ, Windows blocks the installation or you are unsure. Keep security features enabled.

You need a computer with 64-bit Windows 11. The installer also accepts Windows 10 (version 22H2), but nobody has tested the program there yet. You don't need an administrator password.

Skanolia doesn't look for new versions by itself. When you download a newer one, run its installer. Your documents and settings stay.

[GitHub Releases](https://github.com/xakune/skanolia/releases)

<a id="window"></a>
### Find your way around the window

![The Home tab with a drawing of a scanner, a green Scan button, recent documents and a list of tools](obrazy/en/00-start.png)

The names of the tabs are at the top of the window.

| Tab | What you can do there |
|---|---|
| **Home** | scan a page, open a recent document or a tool |
| **My documents** | find, read and delete saved documents |
| **Tools** | copy text, black out details, make a backup |
| **Help** | read short tips and check your scanner |
| **Settings** | make the text larger, change the language and the folder |

With large text, **Help** and **Settings** may move to a second row. The buttons for fixing a page may then be under **Change this page**. Do you see **More below**? Click it to scroll down.

<a id="one-page"></a>
### Scan one page

![An open scanner with a sheet on it and a labeled marker, next to a green Scan button](obrazy/en/02-place-page.png)

1. Place the page on the glass, printed side down, corner at the marker.
2. Close the lid and click **Scan**.
3. Look at the page, then click **Save 1 page**.
4. Type a name, for example “Electricity bill”.
5. Click **Save PDF**.

When you see **Saved**, the file is on your disk. Take the sheet off the glass.

Do you see **Use this scanner** instead of **Scan**? Click it. You'll scan the page on the next screen.

Is the page blank? The sheet was probably printed side up. Turn it over and click **Scan again**.

To interrupt a scan, click **Stop**.

## More than one page

<a id="many-pages"></a>
### Several pages in one PDF

![Three small pages in a column, a large page in the middle and a save button beside it](obrazy/en/03-check-pages.png)

1. Scan the first page.
2. Click **Scan another page** and change the sheet on the glass.
3. Click **Scan page 2**. Repeat steps 2 and 3 for each remaining sheet.
4. To change the order, drag the pages in the list on the left.
5. Click **Save 3 pages**, type a name and save.

One document holds up to 100 pages.

Found one more sheet after saving? Click **Add more pages**. All the pages go into a new file, and the earlier file stays.

<a id="feeder"></a>
### Scan a stack of sheets with the feeder

![Sheets in a feeder, with choices for the feeder, sides, colors, quality and paper size](obrazy/en/04-feeder.png)

1. Take out any staples and straighten the sheets.
2. Load them the way the drawing on your scanner shows.
3. On **Home**, click **Scan settings** and choose **Feeder**.
4. Click **Scan all pages**.
5. Check the pages and save the document.

You see **Feeder** if your scanner has both a glass and a feeder. Only a feeder? Skip step 3.

Some network scanners can read both sides of a sheet. If yours does, choose **Both sides**.

<a id="scan-settings"></a>
### Change the color, quality and paper size

1. On **Home**, click **Scan settings**.
2. Choose the colors, the quality and the paper size.
3. Place your page and scan it.

At first, the quality is **High**, which suits small print and photos. **Standard** makes a smaller file. With **Shades of gray**, the page looks like a black-and-white photo. Skanolia shows only the settings your scanner has.

## Fix a page

<a id="rotate"></a>
### The page is upside down

1. Click the thumbnail of that page, the small picture on the left.
2. Click **Rotate** until you can read the text.

Can't see that button? Click **Change this page** first.

<a id="crooked"></a>
### The page is crooked or has ugly edges

![A crooked page with four handles in its corners, next to checkboxes for corrections](obrazy/en/05-adjust.png)

1. Click the thumbnail of the page (the small picture on the left), then **Adjust**.
2. Move the four corners to the corners of the sheet.
3. If you need to, check **Trim white edges** or **Lighten the paper**.
4. Compare **Before** and **After**.
5. Click **Done**.

Is some of the text missing? Push the sheet up to the marker and click **Scan again**. With several pages, the button also shows the page number. The old page stays until the new one is ready.

Does your scanner have only a feeder? Remove this page. Click **Scan more sheets**, then **Scan all pages**. The new page goes to the end, so drag it to its place.

<a id="question"></a>
### Skanolia asks if it should fix the page

![A question about cropping to the page, with two buttons and a switch below the page](obrazy/en/26-crop-question.png)

1. Click **Before** and **After** below the page to compare.
2. Does the change look good? Click the green button, for example **Crop like this**.
3. Rather leave it alone? Click the button below, for example **Keep it whole**.

When Skanolia is sure, it fixes the page right away and tells you. To reverse that, click **Undo**. Look at every page, even when there is no question.

<a id="remove-page"></a>
### Remove a page or start over

1. Click the thumbnail of the page, the small picture on the left.
2. Click **Remove page 2**.
3. Was that a mistake? Click **Restore page 2**.

The number on the buttons is the number of that page. If there is only one page, the button says **Remove page**.

Want to drop all the pages and begin again? Click **Start over** and confirm. **Undo** brings the pages back until you scan the next page or close the program.

## Saving and documents

<a id="save"></a>
### Name and save a document

![A name field, a checked box for searching by words and the Save PDF button](obrazy/en/17-save-name.png)

1. Under **Name**, type what it is.
2. Might you forget the name and date? Check **I want to search by words from the page later**.
3. Click **Save PDF**.

Skanolia adds the date for you. Your own computer reads the page, without the internet, and it can make mistakes.

To use another folder, click **Change folder**. If the name is taken, Skanolia adds a number. It never overwrites the old file.

<a id="where-file"></a>
### Where is my file?

![The word Saved, the file name and the folder, with buttons below to open, show and copy the file](obrazy/en/06-saved.png)

1. After saving, click **Show in folder**. Your file will be selected.
2. Later on, open **My documents** and click the document.
3. Click **Show in folder**.

It's usually the folder Documents › Skanolia. To change it for good, go to **Settings** › **Saving** › **Change**.

The Documents folder is sometimes linked to OneDrive. Then your file goes to the cloud, too. Skanolia asks you about this before the first save.

<a id="find"></a>
### Find a document from last month

![My documents, with the newest document shown large, older ones as thumbnails and a search box on top](obrazy/en/07-documents.png)

1. Open **My documents**.
2. In the search box, type the name, date or a word from the page.
3. Or click **Any date** and choose a time.
4. When you see your document, click it to open it.

Skanolia finds words from a page only if it has already read the text. That's why it helps to check **I want to search by words from the page later** when you save. The word you typed then appears below the document, for example **On the page: “deposit”**.

![After typing a word from an agreement, one document is left, with that word below it](obrazy/en/18-find-in-text.png)

Type the day like this: 12/19/2026, 2026-12-19 or “December”. It is the day you saved the document. A word from the page needs at least three characters.

<a id="read"></a>
### Open and read a document

![An open document with page thumbnails on the left, the page in the middle and buttons on the right](obrazy/en/27-reader-light.png)

1. In **My documents**, click a document.
2. To change the page, click its thumbnail on the left.
3. To enlarge the page, click the magnifying glass with a plus below it.
4. Click **Read on the full screen** to see only the page.
5. To leave, click **Stop reading**.

Skanolia opens only the documents it saved itself.

<a id="print"></a>
### Print a document

1. Open the document in **My documents**.
2. Click **Print**.
3. If Skanolia asks for Ctrl + P, press it in the program that opened.

You'll see the same button right after you save a document.

The program your computer uses for this kind of file does the printing. Want to choose the printer, the pages or the number of copies? Click **More**, then **Open in another app**, and print from there.

<a id="email"></a>
### Send a document by email

1. After saving, click **Copy file**.
2. Start a new message in your email.
3. Click inside the message and press Ctrl + V.

Did you save the document earlier? Open it: the same button is there. If no attachment appears, click **Show in folder** and drag the file into the message.

Email may refuse a big file. If so, check **Also make a smaller copy to send** when you save. Or click **Make a smaller copy** right after saving, if you see that button.

When the smaller copy is ready, click **Copy the smaller file** and paste it into the message. The full file stays, but check the small print in the smaller one before sending it.

<a id="delete"></a>
### Delete a document and undo it

![An open document in the dark theme, with the Move to Recycle Bin button on the right](obrazy/en/08-reader.png)

1. Open the document in **My documents**.
2. Click **Move to Recycle Bin**.
3. Was that a mistake? Click **Undo** right away.

**Undo** goes away when you delete something else, open another tab or close the program. After that, look for the file in the Windows Recycle Bin.

The original scan stays in Skanolia. Want to delete that, too? Open **Settings** › **Advanced** and turn on **Show rarely used options**. Then, in **My documents**, choose **Original scans**.

Open the scan there and click **Move to Recycle Bin**. Delete each page separately. To delete all originals at once, with your settings and reminders, see [Delete Skanolia's data](#erase).

## Tools

<a id="tools"></a>
### Where the tools are

![A list of tools on the left and, on the right, the page they will work on](obrazy/en/20-tools.png)

1. Open **Tools**. You'll see a page on the right.
2. Need a different one? Click **Another page** and choose it.
3. Click a tool.

The same tools are on **Home**. They also work without a scanner.

<a id="text"></a>
### Copy text from a scan

![Recognized text in a box on the left and the page of a bill on the right](obrazy/en/11-text.png)

1. In **Tools**, choose a page and click **Copy text from a scan**.
2. Click the green **Read text** button.
3. Compare the text with the page and fix any mistakes.
4. Click **Copy text**.
5. In another program, press Ctrl + V to paste the text.

Want the text of all the pages at once? Instead of step 2, click **Take the whole document (3 pages)**.

Skanolia reads Polish, English, German and Russian. Don't count on it to read handwriting. **Save searchable PDF** saves just this one page.

<a id="split"></a>
### Split a document into separate files

![Pages divided into three files, next to the folder name and a button that saves the three files](obrazy/en/28-split.png)

1. Open the document in **My documents**.
2. Click **More**, then **Split into separate files**.
3. Click between two pages, where the next letter begins.
4. Was that a mistake? Click **Join with file 1**.
5. Click **Save 3 files**.

The new files go into a new folder. The original document stays as it was. It needs at least 2 pages.

<a id="black-out"></a>
### Black out details on a copy

![A page of test results with black fields, next to a list of the numbers found](obrazy/en/12-black-out.png)

1. Open a document, click **More**, then **Black out data on a copy**.
2. For the numbers found, click **Black out all of them**, or **Black out** next to a single one.
3. Drag the mouse over names, addresses and other details.
4. Click **See this page in the copy**, look it over and click **Next page**.
5. After the last page, click **Save PDF copy**.

![The question about other fields, a list of numbers, the Save PDF copy button and the page with black fields](obrazy/en/21-black-out-copy.png)

Skanolia looks only for long numbers, and it can miss some. Mark names, addresses, signatures, phone numbers, handwriting and everything else yourself. Nothing to black out on a page? Click **Leave this page as it is**.

Should a number stay visible? Click **Leave the numbers visible** to go on.

You get a new PDF made only of page pictures, and the original still shows everything. Send the right file: its name includes “Blacked-out copy”. To copy it right after saving, click **Copy file**.

Starting from a single page in **Tools**? To add the rest, click **Take the whole document (3 pages)**, if you see that button.

Is a page damaged, so it can't be opened? Click **Make the copy without this page**. The copy will hold the other pages. Its file name will include the number of the missing one.

Noticed a mistake after saving? Click **Change and save again**. This makes another file, and the one with the mistake stays in the folder. Delete it so you don't send it.

<a id="codes"></a>
### Read a QR code or barcode

1. In **Tools**, choose the page with the code.
2. Click **Read a QR code or barcode**.
3. Click **Copy text** if you want to use the text somewhere else.

Skanolia doesn't open web addresses from codes. Check the address before you use it.

<a id="same"></a>
### Find identical scans

1. In **Tools**, click **Find identical scans**.
2. Click **Compare the scans**.
3. Look at the scans marked **Stays**. To remove the rest, click **Delete the others (2)**.
4. Was that a mistake? Click **Undo** right away.

One of each set of identical scans stays. So does every scan that is a page of a saved document. The others go to the Recycle Bin all at once, and **Undo** brings them back together.

Skanolia finds only scans that are exactly the same. One sheet scanned twice usually gives two different scans.

<a id="reminders"></a>
### Set a reminder

![Fields for a title and a day, with a calendar page and a list of saved reminders beside them](obrazy/en/19-reminders.png)

1. In **Tools**, click **Reminders**.
2. Under **What it is about**, type for example “Electricity bill”.
3. Type the day, for example 2027-01-15, or click **Tomorrow**, **In a week** or **In a month**.
4. Click **Add the reminder**.
5. When it's taken care of, click **Done**.

You can also write January 15, 2027. A date with slashes won't work.

Skanolia reminds you only when you open it. It does so from that day until you click **Done**. Write important dates in your calendar, too.

<a id="backup"></a>
### Make a backup

![A question about who can open the backup, the Make a backup button and a list of what it holds](obrazy/en/13-backup.png)

1. Plug in a USB stick or a second disk.
2. In **Tools**, click **Backup**.
3. Under **Who can open this backup?**, choose **Anyone, without a code** if the backup will stay at home.
4. Click **Make a backup** and choose the USB stick.
5. Wait until you see **The backup is ready and checked**.

The window shows what the backup will hold and what it won't. This backup isn't encrypted, so anyone who finds it can open it. Is the folder in the cloud? Make a [backup with a code](#backup-code).

Put the Skanolia installer on the USB stick too. It helps on a new computer.

Skanolia doesn't make backups by itself. Make a new one now and then, for example once a month.

<a id="backup-code"></a>
### Make a backup with a code

This backup is encrypted. Choose it if you carry the USB stick around or keep the backup in the cloud.

1. In **Backup**, choose **Only someone with the code** and click **Make a backup**.
2. Write the whole code on a card. Don't take a photo of it.
3. Click **The code is on the card** and type the code from the card.
4. Click **Make a backup** and choose a place.
5. Wait until you see **The backup is ready and checked**.

The same card opens your later backups, too. Keep it apart from them. On this computer, in your Windows account, the backup opens without the code. That ends when you delete Skanolia's data.

While you're writing down the code, you can also choose **Add your own password**. Then either the code or the password opens the backup.

Rather print it? Instead of writing the code down, click **Save the card to print**, then **Open to print**. After printing, click **Delete this file**.

Do you see **The code will go to the cloud**? Click **Don't save**, then **Save the card to print** again. Choose another folder, for example on a USB stick that doesn't hold the backup.

<a id="restore"></a>
### Restore data from a backup

1. Plug in the USB stick with the backup.
2. In **Tools**, click **Backup**, then **Restore from a backup**.
3. Choose the backup file.
4. If Skanolia asks for a code, type it and click **Open the backup**.
5. Click **Restore what is missing**.

You get back what is missing on this computer. The files you have now don't change. The settings come back only if there are no documents here yet.

The connection to AI will be off afterwards. The next time you ask AI about a document, Skanolia asks for your consent again.

On a new computer, first [install Skanolia](#install). After restoring, set up the scanner, the folder for documents and access for AI again.

On the computer that made the backup, Skanolia usually doesn't ask for the code. On a new computer, **Restore from a backup** is also on **Home** until there are documents.

## Questions for AI

<a id="connect-ai"></a>
### Connect an AI app

![A list of AI apps with checkboxes, the Connect AI apps button and an example of a page as AI will see it](obrazy/en/22-connect-ai.png)

Skanolia has no AI of its own. You can connect an AI app that's already on this computer. Without one, everything else works the same.

1. Open **Settings** › **Connect to AI**.
2. Check your app and click **Connect AI apps**.
3. The first time, read what the AI will see. Do you agree? Click **Connect**.
4. Close the AI app and open it again.
5. In Skanolia, click **Choose a document to show**.

If there are several apps, none is checked at first. Next to an app that can open files on your computer by itself, you'll see a warning. No AI app yet? The screen suggests what you can install.

Is your app missing from the list? Under **Another app**, click **Copy settings**. Paste them in your app where MCP connections are added, and start it again.

You can't show a single document to these apps. You can only give them [the whole library](#whole-library), all of them at once.

App names are trademarks of their owners. Skanolia is not affiliated with them.

<a id="ask-ai"></a>
### Ask AI about a document

![Your page beside the same page with black fields, and questions to choose from on the right](obrazy/en/14-ask-ai.png)

1. Open a document in **My documents** and click **Ask AI**.
2. Look at **What Claude Desktop will see**. To reach the next page, click **Check page 2**.
3. To cover something, drag the mouse over it.
4. Choose a question and click **Ask in Claude Desktop**.
5. In the AI app's window, press Enter.

You'll see the name of your own app instead of “Claude Desktop”. If it isn't connected yet, the button says **Connect and ask**. In some apps you have to paste the question. Skanolia tells you when.

AI sees the whole scan with the black fields, including any edges you cropped away. From a long document it sees the first 30 pages.

No **Ask AI** button? Then this computer has no AI app that can be connected.

Does AI ask for the text instead of reading the page? Reply: “It is on the pages I shared in Skanolia.”

AI can be wrong. Check amounts, dates and anything important in the letter itself.

<a id="ai-waits"></a>
### A page waits for your decision

You can ask only when every page has been on the screen or was left out. The **Check page 2** button takes you to the page you need to check.

1. Is the page hard to read? Scan it again, more clearly, if you can.
2. Should AI see it anyway? Click **Show anyway**.
3. Looks medical, and you want to show it? Click **Show it to AI**.
4. Want to show only the other pages? Click **Leave this page out**.

After **Show anyway**, AI also sees the places Skanolia couldn't read. There may be a number there, so look at the page first. If Skanolia warns you about a sentence written to an AI, check who sent the letter.

<a id="what-ai-sees"></a>
### What AI sees

Through Skanolia, AI sees the pages you show it: their picture, text, title and day. The whole library is different. There the AI app picks pages of your documents itself, and you get no preview.

Skanolia covers the numbers and codes it recognizes. It can miss some. It doesn't cover names, addresses, amounts or diagnoses. Cover them in the preview.

A cloud AI app sends the pages you show it to the company that makes it. That company may train its AI on them. You turn that off in the privacy settings of that app. Skanolia can't delete what the company already has.

Some AI apps open other files on your computer by themselves, scans included. Skanolia can't stop them. It warns you about this next to the app's name.

<a id="end-ai"></a>
### End the AI's access

1. Open **Settings** › **Connect to AI**.
2. Find **Claude Desktop sees this now** and click **End access**.
3. Don't use that app anymore? Expand **Disconnect an app** and click **Disconnect**.

The same button is on the screen where you ask AI. Access to a document also ends by itself after an hour. Until then it works even when Skanolia is closed.

What AI has already read stays in that app. When you show it a new document, access to the earlier one ends. The **What AI saw** list shows what AI has looked at through Skanolia.

Is there a document AI should never see through Skanolia? Open it, click **More**, then **Hide from AI**.

<a id="whole-library"></a>
### Show AI all your documents

One document is enough for most questions. Here the AI app chooses by itself which pages it opens. There is no preview.

The library holds the pages of the documents in **My documents**. It doesn't include unsaved pages, documents deleted from that list or blacked-out copies.

Details you blacked out in a copy are still visible in the document on that tab. Should AI not see them? Hide that document with **Hide from AI**, or show one other document instead of the library.

1. Connect an AI app and open **Settings** › **Connect to AI**.
2. Expand **The whole library** and click **Show the whole library**.
3. Read the question. Do you agree? Click **Show the whole library** again.

This lasts 24 hours. AI sees the titles and up to 60 pages, at most 30 an hour. To stop sooner, click **End access**.

When the AI app reaches the limit, **Allow more** appears next to its name. After you confirm, it gets another 24 hours and 60 more pages.

Scans you hid with **Hide from AI** stay hidden. Skanolia also holds back pages it takes for medical or couldn't read well. It may miss some, though.

## Settings and privacy

<a id="language"></a>
### Change the language and text size

![Settings with the look of the window, a text size slider and a list of sections on the right](obrazy/en/15-settings.png)

1. Open **Settings**.
2. Move the **Text size** slider. The sentence below it shows the new size.
3. Click **Language** and choose Polish, English, German or Russian.

On the first screen of the settings, you can choose a light or dark look. **Calm motion** stops things from sliding on the screen.

<a id="privacy"></a>
### Do my scans go to the internet?

Skanolia has no feature that sends scans to the internet. You don't create an account. It connects only to scanners on your own network.

A file can leave your computer in three ways. A cloud service such as OneDrive sends it if the folder is linked to it. An AI app sends it when you show it pages. Or you send it yourself.

The scans and documents on your disk aren't encrypted. Anyone who uses your Windows account can open them. Only the text kept for searching is encrypted.

We monitored .NET network events during synthetic tests and during three separate page acquisitions from a Canon TS3300 over HTTP. This is a partial measurement.

<a id="erase"></a>
### Delete Skanolia's data

1. Open **Settings** › **Privacy**.
2. Next to **Delete Skanolia data**, click **Delete data**.
3. Read the question and click **Delete data** again.

The original scans, kept text, lists, scanner names, reminders and settings will be gone for good. Saved documents and backups stay. Skanolia will close.

You can delete less. **Delete the text** removes only the text used for searching. **Clear the list** empties **My documents** and removes the kept text of those documents. The files stay in their folder.

Do you have a backup with a code? First find the card or the password. Once the data is deleted, this computer can't open the backup without them.

<a id="keys"></a>
### Keys instead of the mouse

| Keys | What they do |
|---|---|
| Ctrl + Enter | Scan |
| Ctrl + S | Save the document |
| Esc | Stop the scan, close a question or go back |
| Ctrl + Z | Undo removing the page |
| Alt + 1, Alt + 2, Alt + 3 | Home, My documents, Tools |
| F1, Ctrl + comma | Help, Settings |
| Ctrl + F | Search, on the My documents tab |
| Ctrl + plus, Ctrl + minus | Larger, smaller |
| Ctrl + 0, Ctrl + 2 | Whole page, Page width |
| F11 | Read on the full screen, in an open document |
| Alt + ←, Alt + → | Move the chosen page |

<a id="uninstall"></a>
### Uninstall and see what stays

1. Close Skanolia.
2. In Windows, open Settings › Apps › Installed apps.
3. Find Skanolia and choose “Uninstall”.
4. Decide whether to check **Also delete my data from the app**.
5. Click **Uninstall**.

| What | Box unchecked | Box checked |
|---|---|---|
| Saved documents | stay | stay |
| Original scans, text for searching, lists, reminders, settings | stay | gone for good |
| Backups | stay | stay |

What stays is in the folder `%LOCALAPPDATA%\Skanolia`. If you install the program again, you'll see it all again.

Do you have a backup with a code? Before you check the box, find the card or the password. Without them, this computer can no longer open it.

## Something isn't working

<a id="no-scanner"></a>
### The computer can't find the scanner

![A scanner with its cable unplugged, the words No scanner found and the Search again button](obrazy/en/09-no-scanner.png)

1. Turn on the printer with the scanner and wait a minute.
2. Connect it with a USB cable or to the same Wi-Fi as the computer.
3. If you use a VPN, turn it off for a moment.
4. Click **Search again**.
5. Still nothing? Click **Help me find the scanner**. Skanolia gives you a tip or opens Help.

For a closer check, open **Help** › **Check the scanner and the computer**.

**Scanner driver needed** means that Windows can't talk to the scanner yet. Get the driver from the printer maker's website and install it. Then reconnect the cable.

You can also add a network scanner yourself: **Settings** › **Scanners** › **Add a scanner by its address**. The address is on the printer's display.

**The scanner is busy**, but it isn't doing anything? Cancel the scan on its panel, then scan again.

**This scanner doesn't protect the connection** means that the scanner sends scans without encryption. You can still add it in the same place, with `http://` before the address. Agree only on a network you trust, because someone else on it could see the scans.

<a id="trust"></a>
### Skanolia asks if this is really my scanner

The device identifies itself differently than your scanner did. It could be someone else's device. Your answer applies only to the address in the question.

1. Not sure what changed? Click **Don't connect**.
2. Was the scanner repaired or set up again? Click **Trust this scanner**.

<a id="jam"></a>
### Paper jam

![A crumpled sheet in the feeder, the words Paper jam and a button to continue scanning](obrazy/en/10-paper-jam.png)

1. Take the sheet out the way your printer's manual says.
2. Straighten the other sheets and put them in the feeder.
3. Click **Continue from sheet 4**. Skanolia fills in the number.
4. At the end, check that you have all the pages.

Pages scanned earlier stay in the document. If the very first sheet got stuck, the button says **Scan again**.

<a id="recovered"></a>
### The program closed before I saved

1. Open Skanolia again.
2. On **Home** you'll see **Finish your document**.
3. Click **See the pages** and check them.
4. Save the document.

Don't need those pages? Click **Start over**. Skanolia asks first, and you can undo it right afterwards.

<a id="missing-file"></a>
### Skanolia can't find a file

You see **File is gone** when a file was moved or renamed outside Skanolia. Click that document to see the buttons.

1. Do you know where it is? Click **Find the file** and choose it.
2. Is the file gone? Click **Save it again**, if you see that button.
3. Don't need the document? Click **Remove from the list**.

<a id="no-help"></a>
### Nothing helped

[Tell us](../SUPPORT.md) what you want to do and what you see on the screen. Don't attach a real scan or a photo of a letter.

## What we haven't tested yet

<a id="mac"></a>
### Does it work on a Mac?

The Mac version hasn't been run on a real Mac yet. It also does less for now. It scans only with a network scanner, doesn't read text and doesn't connect to AI. This guide describes Windows.



<a id="unknown"></a>
### What else is unknown?

So far this version has been tried with one scanner, a Canon TS3300. It was on the network, with a page on the glass and Windows 11. A feeder, a USB cable, a real AI app and Windows 10 haven't been tried yet. Start with a page that has nothing important on it.

<!-- Próba: Canon TS3300, sieć, szyba, Windows 11, 29.12.2026 -->
