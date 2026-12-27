<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-sunrise-dark.svg">
  <img src="../assets/art/app-sunrise-light.svg" alt="Sunrise: Four seconds of good morning" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.4, December 2026

You sign in, and Sol is asleep on the horizon. The sun rises, Sol wakes up, stretches and looks around, and the picture fades into your desktop.

<a href="../assets/screens/sunrise.png"><img src="../assets/screens/sunrise-panel.webp" alt="The Sunrise window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical startup extra | Horizon Sunrise |
| --- | --- |
| May make you wait for it | Plays while Windows loads your other programs, and ends at any key or click |
| May keep running afterwards | Closes completely after about four seconds |
| May need administrator rights, or change system files | Needs neither |
| May ignore your settings | Doesn't play at sign-in if you switched animations off in Windows |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**The first idea didn't work.** The plan was to show Sol while Windows itself starts. That would have meant changing protected startup files, so the sunrise moved to the moment right after you sign in.

**Perfect timing.** Windows starts ordinary startup programs a few seconds after the desktop appears, which is too late for a sunrise. A scheduled task starts this one earlier, and it then waits until the desktop is really visible.

**It must never be in the way.** Any key ends it. Any error ends it silently. And if it ever gets stuck, a separate watchdog closes it.

**From 4 to over 20 pictures a second.** The first version stuttered over Remote Desktop. Now only the rows that contain a changed dot are drawn again.

**A hidden signature.** The sun and the water have the same proportions as the Horizon logo. So the last picture is the logo, with a cat.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It doesn't play when you only unlock the PC. With several screens, Sol appears on the main one and the others show the night sky.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Automatic checks of the story, the timing and several screen shapes, and playback on a real screen
- [ ] A real sign-in, from start to finish
- [ ] Several screens at once, and 4K

<br>

[Previous: Print and Scan](print-and-scan.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: PC Care](pc-care.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
