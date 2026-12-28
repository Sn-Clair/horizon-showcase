<p>
<img src="../assets/art/app-print-and-scan.svg" alt="Print and Scan: One app, built for any brand" width="100%">
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.5.0, December 2026

Prints and scans over your home network, with no driver and no software from the printer's manufacturer. It began when HP's own app couldn't install its own driver.

<a href="../assets/screens/print-and-scan.png"><img src="../assets/screens/print-and-scan.webp" alt="The Print and Scan window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical manufacturer's app | Horizon Print and Scan |
| --- | --- |
| Works with that brand only | Uses open standards that recent network printers share, whatever the brand |
| Often installs drivers and helper programs | Is a single file that talks to the printer directly |
| May ask for an account | Has no account and no tracking, and everything stays on your own network |
| Shows options by model | Asks the printer what it can do, and offers only that |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**Speaking the printer's language.** Printing uses IPP, scanning uses eSCL, and printers are found with mDNS. These are the standards behind driverless printing with Mopria and AirPrint. The app prepares each page itself, in a format that such printers accept.

**Ask, never assume.** On every connection the printer is asked about paper sizes, borderless printing, both sides, colour, ink levels, the glass and the document feeder. A strict printer refuses a job that mentions something it doesn't know, so the app never does.

**Finding it again.** Routers like to give printers new addresses. The app remembers the printer's name instead, so it still finds it.

**Knowing when to say "look first".** If a printer goes silent after it has received everything, the app doesn't claim that printing failed. It asks you to check the paper, so you don't print twice.

**Your margins, not ours.** Pages can be fitted, filled, printed at their real size or at any percentage, with margins to the millimetre and nine places on the paper. The preview and the print are drawn by the same code, so what you see is what comes out.

**One right-click away.** PDFs, pictures and text files can be printed from Explorer's menu, while a double-click still opens whatever you chose for it. Our first attempt quietly changed that double-click for two kinds of files. A test noticed before anyone else did.

**Trusting nobody.** Anything on a network can call itself a printer. Answers are therefore limited in size and treated as plain data.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It doesn't work with printers connected only by USB, or with older ones that need their own driver. Word and Excel files have to be saved as PDF first.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Both sides, and borderless to all four edges, on paper with a real HP printer
- [x] Printing and scanning with two simulated printers of another brand
- [x] Own margins, sizes and positions with a simulated printer, and the right-click menu on a real Windows
- [ ] Own margins on paper
- [ ] Real printers from other brands
- [ ] Scanning real pages through the document feeder

<br>

[Previous: PDF Reader](pdf-reader.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Sunrise](sunrise.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<img src="../assets/art/goodnight.svg" alt="Good night. Sol asleep on the horizon" width="100%">
</p>
