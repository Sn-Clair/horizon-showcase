<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-terminal-dark.svg">
  <img src="../assets/art/app-terminal-light.svg" alt="Terminal: PowerShell with a view" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.4.3, December 2026

A clean terminal window with the look of a Linux desktop, for the PowerShell that Windows already has. It opens with a short animation, and Sol types along in the corner.

<a href="../assets/screens/terminal.png"><img src="../assets/screens/terminal-panel.webp" alt="The Terminal window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical terminal | Horizon Terminal |
| --- | --- |
| Opens with an empty window | Opens with light beams, a cipher that solves itself or falling letters, which form the Horizon logo |
| Usually has to be installed | Is a single file that you can copy anywhere |
| May paste several lines without asking | Asks first, because each line would run at once |
| Is all business | Has Sol, who types along, chases a bird, and falls asleep after two minutes |

Microsoft's Windows Terminal is still the better choice if you need tabs or split panes. This one is smaller, calmer and has a cat.

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**A real terminal underneath.** The app uses the same Windows feature as other modern terminals to run a shell. Everything after that is its own work: reading the control codes, keeping the screen and its history, and drawing every row.

**An animation that costs nothing.** PowerShell starts at the same moment, behind the animation. The first key you press ends the show.

**The burger incident.** The first logo made of characters looked more like a burger than a sunset. The current one is drawn with braille dots, eight to each character.

**A considerate cat.** Sol stays behind the text, and leaves at once when a line needs the space.

**Quiet safety.** Pasted text loses hidden control codes, programs can't change your clipboard, and PowerShell is always started from its full path, so a download can't pose as it.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

There are no tabs or split windows. Mouse clicks don't reach the programs inside, and icon fonts aren't included.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Automatic checks of the code, of a real PowerShell session and of the window
- [ ] Text editors inside the terminal, WSL and PowerShell 7
- [ ] Accents and other special characters, typed on a real keyboard

<br>

[Previous: PC Care](pc-care.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: ISO Mount](iso-mount.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
