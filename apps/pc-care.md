<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-pc-care-dark.svg">
  <img src="../assets/art/app-pc-care-light.svg" alt="PC Care: Maintenance without the mystery" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 2.1.13, December 2026

Startup programs, drivers, system health, privacy settings and unwanted apps, all in one place. It was first two separate apps, which were joined and extended.

<a href="../assets/screens/pc-care.png"><img src="../assets/screens/pc-care-panel.webp" alt="The PC Care window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical PC optimiser | Horizon PC Care |
| --- | --- |
| Promises a boost with one click | Lists what it will change, and asks first |
| May change settings without a way back | Remembers each earlier value, and puts exactly that one back |
| May install drivers from its own collection | Compares yours with official sources, opens the official page and leaves the decision to you |
| Often treats the newest driver as the best | Calls an update safe only once it has been out for 14 days |

It also shows more startup entries than Task Manager does, and reads each drive's temperature, remaining life and warnings.

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**One list of settings.** The same file drives PC Care, Welcome and the Windows image. It follows the recommended profiles of two well-known tools, Chris Titus' WinUtil and O&O ShutUp10. PC Care checks both for news once a day when you open the page, but never switches anything on by itself.

**Trust, then verify.** After every switch, the app reads the setting back from Windows. It never shows a change that didn't really happen.

**Respect for other people's changes.** If something else has changed a setting in the meantime, undoing leaves it alone.

**A sharper sense of "empty".** An empty list can mean "nothing there" or "couldn't look". The app treats those as two different answers, so it never reports success by mistake.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It never downloads or installs drivers. Microsoft apps that it removes don't come back by themselves, but most can be installed again from the Microsoft Store. Some manufacturers' sites refuse automatic checks, so for those it only offers a link.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] 54 checks with administrator rights in the virtual machine trial of Horizon v14
- [x] Drive health compared with Windows' own figures on three real drives
- [ ] The full administrator test on a real PC
- [ ] Failing drives, which have only been simulated

<br>

[Previous: Sunrise](sunrise.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Terminal](terminal.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
