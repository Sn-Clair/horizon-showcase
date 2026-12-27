<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-iso-mount-dark.svg">
  <img src="../assets/art/app-iso-mount-light.svg" alt="ISO Mount: From 99 seconds to a blink" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.5, December 2026

Opens a disc image as a drive, right away. There's no driver and no service, just a feature that Windows already has, reached by a shorter path.

<a href="../assets/screens/iso-mount.png"><img src="../assets/screens/iso-mount-panel.webp" alt="The ISO Mount window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

When you double-click an ISO that came from the internet, Windows can scan the whole file before it opens. ISO Mount asks the same part of Windows directly, so that wait disappears. Measured on one PC:

| File | Double-click in Windows | ISO Mount |
| --- | --- | --- |
| 438 MB, not marked as downloaded | 0.2 seconds | under 0.1 seconds |
| 438 MB, marked as downloaded | 99 seconds | under 0.1 seconds |
| 247 MB, marked as downloaded | not finished after 2 minutes | under 0.1 seconds |
| Windows 11 image, 8.4 GB, downloaded | not measured | 1.7 seconds |

Unlike many other mounting tools, it installs no driver and needs no administrator rights.

<br>

<h2 id="safe"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-safe-dark.svg"><img src="../assets/art/title-safe-light.svg" alt="Is that safe?"></picture></h2>

Mounting only makes the files visible, and starts nothing. Microsoft Defender stays on, and still checks a program on the drive when you open it. Windows also still knows that it came from the internet. What you skip is the scan of everything in advance, so scan the file yourself first if you don't trust where it came from.

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**Finding the real cause.** The project replaced a tool whose driver was needed only to avoid this wait. Measuring showed that mounting was never the slow part.

**No shortcuts with security.** Removing the "downloaded" mark from the file would have been an easy trick. The app never does that, because the mark is what keeps Windows careful.

**Ejecting properly.** Windows' usual eject command takes away the drive letter but keeps the file locked. This app really lets go of the file, and asks first if something on the drive is still open.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It opens ISO files, and IMG files with the same content. Windows can't read BIN/CUE, NRG, MDF or CCD, so this app can't either.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Automatic checks of mounting, listing and ejecting, and of files that can't work
- [x] The official Windows 11 image
- [ ] Images on a network drive or a USB stick

<br>

[Previous: Terminal](terminal.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Connector Check](connector-check.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
