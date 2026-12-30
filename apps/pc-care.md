<p>
<img src="../assets/art/app-pc-care.svg" alt="PC Care: Maintenance without the mystery" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 2.6.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Startup programs, drivers, system health, privacy settings and unwanted apps, all in one place. It was first two separate apps, which were joined and extended.

<a href="../assets/screens/pc-care.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/pc-care-light.webp"><img src="../assets/screens/pc-care.webp" alt="The PC Care window" width="100%"></picture></a>

It looks out on northern lights over a quiet lake, because checking on drivers is stressful enough.

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical PC optimiser | Horizon PC Care |
| --- | --- |
| Promises a boost with one click | Lists what it will change, and asks first |
| May change settings without a way back | Remembers each earlier value, and puts exactly that one back |
| May install drivers from its own collection | Compares yours with official sources, opens the official page and leaves the decision to you |
| Often treats the newest driver as the best | Calls an update safe only once it has been out for 14 days |

It finds devices that were unplugged long ago and drivers that nothing uses any more, and removes the ones you choose. A copy of each driver is kept, so it can come back.

It also shows more startup entries than Task Manager does, and reads each drive's temperature, remaining life and warnings.

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>One list of settings</b><br><br>The same file drives PC Care, Welcome and the Windows image. It follows the recommended profiles of two well-known tools, Chris Titus' WinUtil and O&O ShutUp10. PC Care checks both for news once a day when you open the page, but never switches anything on by itself.</td>
    <td width="50%" valign="top"><b>Trust, then verify</b><br><br>After every switch, the app reads the setting back from Windows. It never shows a change that didn't really happen.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Respect for other people's changes</b><br><br>If something else has changed a setting in the meantime, undoing leaves it alone.</td>
    <td width="50%" valign="top"><b>A sharper sense of "empty"</b><br><br>An empty list can mean "nothing there" or "couldn't look". The app treats those as two different answers, so it never reports success by mistake.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

It never downloads or installs drivers. Microsoft apps that it removes don't come back by themselves, but most can be installed again from the Microsoft Store. Some manufacturers' sites refuse automatic checks, so for those it only offers a link.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] 54 checks with administrator rights in the virtual machine trial of Horizon v14
- [x] Drive health compared with Windows' own figures on three real drives
- [x] An unused driver removed on a Windows machine in the cloud, and put back from its copy

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] Removing old graphics drivers on a real PC
- [ ] The full administrator test on a real PC
- [ ] Failing drives, which have only been simulated

    </td>
  </tr>
</table>

<br>

<p>
<a href="sunrise.md"><img src="../assets/art/previous-sunrise.svg" alt="Previous: Sunrise" width="49%"></a>&nbsp;<a href="terminal.md"><img src="../assets/art/next-terminal.svg" alt="Next: Terminal" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
