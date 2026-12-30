<p>
<img src="../assets/art/app-pdf-reader.svg" alt="PDF Reader: View and edit PDFs, no Adobe needed" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.5.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Opens PDFs as tabs in one window, and edits them too. It was made out of frustration with Adobe's pricing, and with viewers that open a separate window for every file.

<a href="../assets/screens/pdf-reader.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/pdf-reader-light.webp"><img src="../assets/screens/pdf-reader.webp" alt="The PDF Reader window" width="100%"></picture></a>


<h2 id="differs">How it differs</h2>

- **Changes, moves and removes text and pictures, with no subscription**
  Compared with: Often reserves changing text for a paid plan.

- **Has no account and works without the internet, so your files stay on your PC**
  Compared with: May ask for an account or promote online services.

- **Keeps everything in tabs, which can be reordered and reopened**
  Compared with: Sometimes opens a window for each file.

- **Leaves script support out on purpose**
  Compared with: May run scripts hidden inside a PDF.

You can also highlight, draw, add notes, fill in forms, place a picture of your signature, and turn, move, delete, add or combine pages.


<h2 id="made">What went into it</h2>

**A proven engine**

Pages are read and changed by PDFium, the open-source engine that Google Chrome uses too. Windows' own PDF component can only draw pages. Everything around the engine was made for Horizon: the tabs, tools, search, undo and saving.

**Careful saving**

Nothing in your file changes until you press Save. The new version is then written next to the old one and swapped in at the end, so a crash can't leave you with half a PDF.

**The missing letter problem**

Many PDFs contain only the letters they use. When you type a new one, the app reads its own work back, tries another font if a letter is missing, and tells you if none fits.

**Friends with the printer**

Ctrl+P hands the page to <a href="print-and-scan.md">Print and Scan</a>, including changes you haven't saved yet. If that app isn't there, Windows' own print window opens instead.

**A shutdown that waits**

An early version lost unsaved changes when Windows shut down. Now the app asks Windows to wait, and asks you what to do.


<h2 id="limits">What it doesn't do</h2>

- It can't read text in scanned pages, and can't add or remove a password.
- Text is changed line by line, and doesn't flow on to the next line.
- Drawing over text hides it but doesn't remove it. To remove it, delete the text itself.
- The signature is a picture, not a digital signature with a certificate.


<h2 id="testing">Testing</h2>

**Done**

- [x] Automatic checks of the engine, the real window, installing and shutting down
- [x] 11 existing manuals opened, changed in memory and compared, without visible differences

**Still to do**

- [ ] Printing on paper
- [ ] Digitally signed PDFs made by other programs


<p>
<a href="clock.md"><img src="../assets/art/previous-clock.svg" alt="Previous: Clock" width="49%"></a>&nbsp;<a href="print-and-scan.md"><img src="../assets/art/next-print-and-scan.svg" alt="Next: Print and Scan" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
