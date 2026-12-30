<p>
<img src="../assets/art/app-sunrise.svg" alt="Sunrise: Four seconds of good morning" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.4.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

You sign in, and Sol is asleep on the horizon. The sun rises, Sol wakes up, stretches and looks around, and the picture fades into your desktop.

<a href="../assets/screens/sunrise.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/sunrise-light.webp"><img src="../assets/screens/sunrise.webp" alt="The Sunrise window" width="100%"></picture></a>


<h2 id="differs">How it differs</h2>

- **Plays while Windows loads your other programs, and ends at any key or click**
  Compared with: May make you wait for it.

- **Closes completely after about four seconds**
  Compared with: May keep running afterwards.

- **Needs neither**
  Compared with: May need administrator rights, or change system files.

- **Doesn't play at sign-in if you switched animations off in Windows**
  Compared with: May ignore your settings.


<h2 id="made">What went into it</h2>

**The first idea didn't work**

The plan was to show Sol while Windows itself starts. That would have meant changing protected startup files, so the sunrise moved to the moment right after you sign in.

**Perfect timing**

Windows starts ordinary startup programs a few seconds after the desktop appears, which is too late for a sunrise. A scheduled task starts this one earlier, and it then waits until the desktop is really visible.

**It must never be in the way**

Any key ends it. Any error ends it silently. And if it ever gets stuck, a separate watchdog closes it.

**From 4 to over 20 pictures a second**

The first version stuttered over Remote Desktop. Now only the rows that contain a changed dot are drawn again.

**A hidden signature**

The sun and the water have the same proportions as the Horizon logo. So the last picture is the logo, with a cat.


<h2 id="limits">What it doesn't do</h2>

It doesn't play when you only unlock the PC. With several screens, Sol appears on the main one and the others show the night sky.


<h2 id="testing">Testing</h2>

**Done**

- [x] Automatic checks of the story, the timing and several screen shapes, and playback on a real screen

**Still to do**

- [ ] A real sign-in, from start to finish
- [ ] Several screens at once, and 4K


<p>
<a href="print-and-scan.md"><img src="../assets/art/previous-print-and-scan.svg" alt="Previous: Print and Scan" width="49%"></a>&nbsp;<a href="pc-care.md"><img src="../assets/art/next-pc-care.svg" alt="Next: PC Care" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
