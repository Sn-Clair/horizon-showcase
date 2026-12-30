# Print and Scan

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.7.1 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Prints and scans over your home network using the standards supported by compatible modern printers and scanners, without a separate manufacturer driver or app. Brand-independent does not mean every printer is supported. It began when HP's own app couldn't install its own driver.

<a href="../assets/screens/print-and-scan.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/print-and-scan-light.webp"><img src="../assets/screens/print-and-scan.webp" alt="The Print and Scan window" width="100%"></picture></a>


<h2 id="differs">How it differs</h2>

- **Uses open standards supported by compatible modern network devices**
  Compared with: Works with that brand only.

- **Is a single file that talks to the printer directly**
  Compared with: Often installs drivers and helper programs.

- **Has no account and no tracking, and everything stays on your own network**
  Compared with: May ask for an account.

- **Asks the printer what it can do, and offers only that**
  Compared with: Shows options by model.


<h2 id="made">What went into it</h2>

**Speaking the printer's language**

Printing uses IPP, scanning uses eSCL, and printers are found with mDNS. These are the standards behind driverless printing with Mopria and AirPrint. The app prepares each page itself, in a format that such printers accept.

**Ask, never assume**

On every connection the printer is asked about paper sizes, borderless printing, both sides, colour, ink levels, the glass and the document feeder. The app uses the device's advertised capabilities rather than assuming every option is available.

**Finding it again**

Routers like to give printers new addresses. The app remembers the printer's name instead, so it still finds it.

**Knowing when to say "look first"**

If a printer goes silent after it has received everything, the app doesn't claim that printing failed. It asks you to check the paper, so you don't print twice.

**Your margins, not ours**

Pages can be fitted, filled, printed at their real size or at any percentage, with margins to the millimetre and nine places on the paper. The preview and print use the same drawing code. Custom margins and placement have been tested with a simulated device; physical measurement is still needed.

**One right-click away**

PDFs, pictures and text files can be printed from Explorer's menu, while a double-click still opens whatever you chose for it. Our first attempt quietly changed that double-click for two kinds of files. A test noticed before anyone else did.

**Trusting nobody**

Anything on a network can call itself a printer. Answers are therefore limited in size and treated as plain data.


<h2 id="limits">What it doesn't do</h2>

It doesn't work with printers connected only by USB, or with older ones that need their own driver. Word and Excel files have to be saved as PDF first.


<h2 id="testing">Testing</h2>

**Done**

- [x] Both sides, and borderless to all four edges, on paper with a real HP printer
- [x] Printing and scanning with two simulated printers of another brand
- [x] Own margins, sizes and positions with a simulated printer, and the right-click menu on a real Windows

**Still to do**

- [ ] Own margins on paper
- [ ] Real printers from other brands
- [ ] Scanning real pages through the document feeder


<p>
<a href="pdf-reader.md"><img src="../assets/art/previous-pdf-reader.svg" alt="Previous: PDF Reader" width="49%"></a>&nbsp;<a href="sunrise.md"><img src="../assets/art/next-sunrise.svg" alt="Next: Sunrise" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
