<p>
<img src="../assets/art/app-sunrise.svg" alt="Sunrise: Four seconds of good morning" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.4.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

You sign in, and Sol is asleep on the horizon. The sun rises, Sol wakes up, stretches and looks around, and the picture fades into your desktop.

<a href="../assets/screens/sunrise.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/sunrise-light.webp"><img src="../assets/screens/sunrise.webp" alt="The Sunrise window" width="100%"></picture></a>

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical startup extra | Horizon Sunrise |
| --- | --- |
| May make you wait for it | Plays while Windows loads your other programs, and ends at any key or click |
| May keep running afterwards | Closes completely after about four seconds |
| May need administrator rights, or change system files | Needs neither |
| May ignore your settings | Doesn't play at sign-in if you switched animations off in Windows |

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>The first idea didn't work</b><br><br>The plan was to show Sol while Windows itself starts. That would have meant changing protected startup files, so the sunrise moved to the moment right after you sign in.</td>
    <td width="50%" valign="top"><b>Perfect timing</b><br><br>Windows starts ordinary startup programs a few seconds after the desktop appears, which is too late for a sunrise. A scheduled task starts this one earlier, and it then waits until the desktop is really visible.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>It must never be in the way</b><br><br>Any key ends it. Any error ends it silently. And if it ever gets stuck, a separate watchdog closes it.</td>
    <td width="50%" valign="top"><b>From 4 to over 20 pictures a second</b><br><br>The first version stuttered over Remote Desktop. Now only the rows that contain a changed dot are drawn again.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><b>A hidden signature</b><br><br>The sun and the water have the same proportions as the Horizon logo. So the last picture is the logo, with a cat.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

It doesn't play when you only unlock the PC. With several screens, Sol appears on the main one and the others show the night sky.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] Automatic checks of the story, the timing and several screen shapes, and playback on a real screen

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] A real sign-in, from start to finish
- [ ] Several screens at once, and 4K

    </td>
  </tr>
</table>

<br>

<p>
<a href="print-and-scan.md"><img src="../assets/art/previous-print-and-scan.svg" alt="Previous: Print and Scan" width="49%"></a>&nbsp;<a href="pc-care.md"><img src="../assets/art/next-pc-care.svg" alt="Next: PC Care" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
