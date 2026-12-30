<p>
<img src="../assets/art/app-print-and-scan.svg" alt="Print and Scan: A brand-independent approach for compatible network printers" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.7.1 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Prints and scans over your home network using the standards supported by compatible modern printers and scanners, without a separate manufacturer driver or app. Brand-independent does not mean every printer is supported. It began when HP's own app couldn't install its own driver.

<a href="../assets/screens/print-and-scan.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/print-and-scan-light.webp"><img src="../assets/screens/print-and-scan.webp" alt="The Print and Scan window" width="100%"></picture></a>

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical manufacturer's app | Horizon Print and Scan |
| --- | --- |
| Works with that brand only | Uses open standards supported by compatible modern network devices |
| Often installs drivers and helper programs | Is a single file that talks to the printer directly |
| May ask for an account | Has no account and no tracking, and everything stays on your own network |
| Shows options by model | Asks the printer what it can do, and offers only that |

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>Speaking the printer's language</b><br><br>Printing uses IPP, scanning uses eSCL, and printers are found with mDNS. These are the standards behind driverless printing with Mopria and AirPrint. The app prepares each page itself, in a format that such printers accept.</td>
    <td width="50%" valign="top"><b>Ask, never assume</b><br><br>On every connection the printer is asked about paper sizes, borderless printing, both sides, colour, ink levels, the glass and the document feeder. The app uses the device's advertised capabilities rather than assuming every option is available.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Finding it again</b><br><br>Routers like to give printers new addresses. The app remembers the printer's name instead, so it still finds it.</td>
    <td width="50%" valign="top"><b>Knowing when to say "look first"</b><br><br>If a printer goes silent after it has received everything, the app doesn't claim that printing failed. It asks you to check the paper, so you don't print twice.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Your margins, not ours</b><br><br>Pages can be fitted, filled, printed at their real size or at any percentage, with margins to the millimetre and nine places on the paper. The preview and print use the same drawing code. Custom margins and placement have been tested with a simulated device; physical measurement is still needed.</td>
    <td width="50%" valign="top"><b>One right-click away</b><br><br>PDFs, pictures and text files can be printed from Explorer's menu, while a double-click still opens whatever you chose for it. Our first attempt quietly changed that double-click for two kinds of files. A test noticed before anyone else did.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><b>Trusting nobody</b><br><br>Anything on a network can call itself a printer. Answers are therefore limited in size and treated as plain data.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

It doesn't work with printers connected only by USB, or with older ones that need their own driver. Word and Excel files have to be saved as PDF first.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] Both sides, and borderless to all four edges, on paper with a real HP printer
- [x] Printing and scanning with two simulated printers of another brand
- [x] Own margins, sizes and positions with a simulated printer, and the right-click menu on a real Windows

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] Own margins on paper
- [ ] Real printers from other brands
- [ ] Scanning real pages through the document feeder

    </td>
  </tr>
</table>

<br>

<p>
<a href="pdf-reader.md"><img src="../assets/art/previous-pdf-reader.svg" alt="Previous: PDF Reader" width="49%"></a>&nbsp;<a href="sunrise.md"><img src="../assets/art/next-sunrise.svg" alt="Next: Sunrise" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
