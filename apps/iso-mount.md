<p>
<img src="../assets/art/app-iso-mount.svg" alt="ISO Mount: From 99 seconds to a blink" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.5.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Opens a disc image as a drive, right away. There's no driver and no service, just a feature that Windows already has, reached by a shorter path.

<a href="../assets/screens/iso-mount.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/iso-mount-light.webp"><img src="../assets/screens/iso-mount.webp" alt="The ISO Mount window" width="100%"></picture></a>

You drop the file on an eclipse. The dark disc in front of the sun is, of course, also a disc.


<h2 id="differs">How it differs</h2>

When you double-click an ISO that came from the internet, Windows can scan the whole file before it opens. ISO Mount asks the same part of Windows directly, so that wait disappears. Measured on one PC:

| File | Double-click in Windows | ISO Mount |
| --- | --- | --- |
| 438 MB, not marked as downloaded | 0.2 seconds | under 0.1 seconds |
| 438 MB, marked as downloaded | 99 seconds | under 0.1 seconds |
| 247 MB, marked as downloaded | not finished after 2 minutes | under 0.1 seconds |
| Windows 11 image, 8.4 GB, downloaded | not measured | 1.7 seconds |

Unlike many other mounting tools, it installs no driver and needs no administrator rights.


<h2 id="safe">Is that safe?</h2>

Mounting only makes the files visible, and starts nothing. Microsoft Defender stays on, and still checks a program on the drive when you open it. Windows also still knows that it came from the internet. What you skip is the scan of everything in advance, so scan the file yourself first if you don't trust where it came from.


<h2 id="made">What went into it</h2>

**Finding the real cause**

The project replaced a tool whose driver was needed only to avoid this wait. Measuring showed that mounting was never the slow part.

**No shortcuts with security**

Removing the "downloaded" mark from the file would have been an easy trick. The app never does that, because the mark is what keeps Windows careful.

**Falling into our own trap**

The first right-click entry had the very wait the app was made to avoid. Whenever Windows itself starts a program with a downloaded ISO, it checks the file first. Five other ways to add an entry ended in the same check. Now Explorer hands the file over directly, and a downloaded ISO of 900 MB opened within about five seconds in the test.

**Ejecting properly**

Windows' usual eject command takes away the drive letter but keeps the file locked. This app really lets go of the file, and asks first if something on the drive is still open.


<h2 id="limits">What it doesn't do</h2>

It opens ISO files, and IMG files with the same content. Windows can't read BIN/CUE, NRG, MDF or CCD, so this app can't either.


<h2 id="testing">Testing</h2>

**Done**

- [x] Automatic checks of mounting, listing and ejecting, and of files that can't work
- [x] The official Windows 11 image
- [x] The right-click entry with a downloaded ISO, clicked in a real Explorer on a machine in the cloud

**Still to do**

- [ ] Images on a network drive or a USB stick


<p>
<a href="terminal.md"><img src="../assets/art/previous-terminal.svg" alt="Previous: Terminal" width="49%"></a>&nbsp;<a href="welcome.md"><img src="../assets/art/next-welcome.svg" alt="Next: Welcome" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
