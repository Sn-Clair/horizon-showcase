<p>
<img src="../assets/art/app-horizon-apps.svg" alt="Horizon Apps: A small shop that never shouts" width="100%">
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.3.0, December 2026

Installs, updates and removes the other Horizon apps. Open it, and it shows what's new. Close it, and it's gone.

<a href="../assets/screens/horizon-apps.png"><img src="../assets/screens/horizon-apps.webp" alt="The Horizon Apps window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical app store | Horizon Apps |
| --- | --- |
| Checks and updates in the background | Looks only when you open it |
| Recommends, advertises and ranks | Lists the Horizon apps, and nothing else |
| Needs a store account | Signs in once with GitHub, and never sees your password |
| Is open to everyone | Is private, because Horizon is a personal project |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**Sign in without a password.** The app shows a short code, and you confirm it on GitHub's own page. What it receives can only read one place, the one with the finished apps. It's stored encrypted for your Windows account.

**Every download is checked.** Each app has a fingerprint, its SHA-256 checksum. The file is checked again after it has been copied to its protected place, so a file swapped on the way would be noticed.

**All or nothing.** If any step of an update fails, the old version goes back. Even an app that is open can be updated, this one included.

**The update that worked and said it didn't.** Asked to update itself, the app did so perfectly, then reported that Windows hadn't allowed it. Windows had given it the version number of the copy still running in memory. Now it checks the file itself, closes, and opens again as the new version.

**One plus sign.** Some downloads failed with "access denied", and others didn't. The cause was a single character in a web address, which was converted when it should have been left alone. It took a real download on a real laptop to find it.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It doesn't update Windows, drivers or other programs, and it can't remove itself. The fingerprint shows that a download arrived unchanged. It doesn't replace a digital signature, which the apps don't have yet.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Signing in, installing, updating, damaged downloads and uninstalling, with a simulated GitHub
- [x] Signing in to the real GitHub, and installing two apps from it
- [x] Updating itself on a Windows machine in the cloud
- [ ] Updating itself on a real PC
- [ ] Uninstalling an app from a real PC

<br>

[Previous: Welcome](welcome.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Calculator](calculator.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<img src="../assets/art/goodnight.svg" alt="Good night. Sol asleep on the horizon" width="100%">
</p>
