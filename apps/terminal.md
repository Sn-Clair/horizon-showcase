<p>
<img src="../assets/art/app-terminal.svg" alt="Terminal: PowerShell with a view" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.8.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

A clean terminal window with the look of a Linux desktop, for the PowerShell that Windows already has. It opens with a short animation, and Sol lies on a planet with a ring, typing along.

<a href="../assets/screens/terminal.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/terminal-light.webp"><img src="../assets/screens/terminal.webp" alt="The Terminal window" width="100%"></picture></a>


<h2 id="differs">How it differs</h2>

- **Opens with light beams, a cipher that solves itself or falling letters, which form the Horizon logo**
  Compared with: Opens with an empty window.

- **Is a single file that you can copy anywhere**
  Compared with: Usually has to be installed.

- **Asks first, because each line would run at once**
  Compared with: May paste several lines without asking.

- **Has Sol, who types along, chases a bird, and falls asleep after two minutes**
  Compared with: Is all business.

Microsoft's Windows Terminal is still the better choice if you need tabs or split panes. This one is smaller, calmer and has a cat.


<h2 id="made">What went into it</h2>

**A real terminal underneath**

The app uses the same Windows feature as other modern terminals to run a shell. Everything after that is its own work: reading the control codes, keeping the screen and its history, and drawing every row.

**An animation that costs nothing**

PowerShell starts at the same moment, behind the animation. The first key you press ends the show.

**The burger incident**

The first logo made of characters looked more like a burger than a sunset. The current one is drawn with braille dots, eight to each character.

**A considerate cat**

Sol stays behind the text, and leaves at once when a line needs the space.

**Quiet safety**

Pasted text loses hidden control codes, programs can't change your clipboard, and PowerShell is always started from its full path, so a download can't pose as it.


<h2 id="limits">What it doesn't do</h2>

There are no tabs or split windows. Mouse clicks don't reach the programs inside, and icon fonts aren't included.


<h2 id="testing">Testing</h2>

**Done**

- [x] Automatic checks of the code, of a real PowerShell session and of the window

**Still to do**

- [ ] Text editors inside the terminal, WSL and PowerShell 7
- [ ] Accents and other special characters, typed on a real keyboard


<p>
<a href="pc-care.md"><img src="../assets/art/previous-pc-care.svg" alt="Previous: PC Care" width="49%"></a>&nbsp;<a href="iso-mount.md"><img src="../assets/art/next-iso-mount.svg" alt="Next: ISO Mount" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
