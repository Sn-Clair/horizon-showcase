<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-pdf-reader-dark.svg">
  <img src="../assets/art/app-pdf-reader-light.svg" alt="PDF Reader: View and edit PDFs, no Adobe needed" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.5, December 2026

Opens PDFs as tabs in one window, and edits them too. It was made out of frustration with Adobe's pricing, and with viewers that open a separate window for every file.

<a href="../assets/screens/pdf-reader.png"><img src="../assets/screens/pdf-reader-panel.webp" alt="The PDF Reader window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical free PDF reader | Horizon PDF Reader |
| --- | --- |
| Often reserves changing text for a paid plan | Changes, moves and removes text and pictures, with no subscription |
| May ask for an account or promote online services | Has no account and works without the internet, so your files stay on your PC |
| Sometimes opens a window for each file | Keeps everything in tabs, which can be reordered and reopened |
| May run scripts hidden inside a PDF | Leaves script support out on purpose |

You can also highlight, draw, add notes, fill in forms, place a picture of your signature, and turn, move, delete, add or combine pages.

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**A proven engine.** Pages are read and changed by PDFium, the open-source engine that Google Chrome uses too. Windows' own PDF component can only draw pages. Everything around the engine was made for Horizon: the tabs, tools, search, undo and saving.

**Careful saving.** Nothing in your file changes until you press Save. The new version is then written next to the old one and swapped in at the end, so a crash can't leave you with half a PDF.

**The missing letter problem.** Many PDFs contain only the letters they use. When you type a new one, the app reads its own work back, tries another font if a letter is missing, and tells you if none fits.

**A shutdown that waits.** An early version lost unsaved changes when Windows shut down. Now the app asks Windows to wait, and asks you what to do.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

- It can't read text in scanned pages, and can't add or remove a password.
- Text is changed line by line, and doesn't flow on to the next line.
- Drawing over text hides it but doesn't remove it. To remove it, delete the text itself.
- The signature is a picture, not a digital signature with a certificate.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Automatic checks of the engine, the real window, installing and shutting down
- [x] 11 existing manuals opened, changed in memory and compared, without visible differences
- [ ] Printing on paper
- [ ] Digitally signed PDFs made by other programs

<br>

[Previous: Clock](clock.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Print and Scan](print-and-scan.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
