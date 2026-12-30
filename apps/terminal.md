<p>
<img src="../assets/art/app-terminal.svg" alt="Terminal: PowerShell with a view" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.8.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

A clean terminal window with the look of a Linux desktop, for the PowerShell that Windows already has. It opens with a short animation, and Sol lies on a planet with a ring, typing along.

<a href="../assets/screens/terminal.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/terminal-light.webp"><img src="../assets/screens/terminal.webp" alt="The Terminal window" width="100%"></picture></a>

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical terminal | Horizon Terminal |
| --- | --- |
| Opens with an empty window | Opens with light beams, a cipher that solves itself or falling letters, which form the Horizon logo |
| Usually has to be installed | Is a single file that you can copy anywhere |
| May paste several lines without asking | Asks first, because each line would run at once |
| Is all business | Has Sol, who types along, chases a bird, and falls asleep after two minutes |

Microsoft's Windows Terminal is still the better choice if you need tabs or split panes. This one is smaller, calmer and has a cat.

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>A real terminal underneath</b><br><br>The app uses the same Windows feature as other modern terminals to run a shell. Everything after that is its own work: reading the control codes, keeping the screen and its history, and drawing every row.</td>
    <td width="50%" valign="top"><b>An animation that costs nothing</b><br><br>PowerShell starts at the same moment, behind the animation. The first key you press ends the show.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>The burger incident</b><br><br>The first logo made of characters looked more like a burger than a sunset. The current one is drawn with braille dots, eight to each character.</td>
    <td width="50%" valign="top"><b>A considerate cat</b><br><br>Sol stays behind the text, and leaves at once when a line needs the space.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><b>Quiet safety</b><br><br>Pasted text loses hidden control codes, programs can't change your clipboard, and PowerShell is always started from its full path, so a download can't pose as it.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

There are no tabs or split windows. Mouse clicks don't reach the programs inside, and icon fonts aren't included.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] Automatic checks of the code, of a real PowerShell session and of the window

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] Text editors inside the terminal, WSL and PowerShell 7
- [ ] Accents and other special characters, typed on a real keyboard

    </td>
  </tr>
</table>

<br>

<p>
<a href="pc-care.md"><img src="../assets/art/previous-pc-care.svg" alt="Previous: PC Care" width="49%"></a>&nbsp;<a href="iso-mount.md"><img src="../assets/art/next-iso-mount.svg" alt="Next: ISO Mount" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
