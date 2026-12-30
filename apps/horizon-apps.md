<p>
<img src="../assets/art/app-horizon-apps.svg" alt="Horizon Apps: A small shop that never shouts" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.7.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Installs, updates and removes the other Horizon apps. Open it, and it shows what's new. Close it, and it's gone.

<a href="../assets/screens/horizon-apps.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/horizon-apps-light.webp"><img src="../assets/screens/horizon-apps.webp" alt="The Horizon Apps window" width="100%"></picture></a>


<h2 id="differs">How it differs</h2>

- **Looks only when you open it**
  Compared with: Checks and updates in the background.

- **Lists the Horizon apps, and nothing else**
  Compared with: Recommends, advertises and ranks.

- **Signs in once with GitHub, and never sees your password**
  Compared with: Needs a store account.

- **Is private, because Horizon is a personal project**
  Compared with: Is open to everyone.


<h2 id="made">What went into it</h2>

**Sign in without a password**

The app shows a short code, and you confirm it on GitHub's own page. What it receives can only read one place, the one with the finished apps. It's stored encrypted for your Windows account.

**Every download is checked**

Each app has a fingerprint, its SHA-256 checksum. The file is checked again after it has been copied to its protected place, so a file swapped on the way would be noticed.

**All or nothing**

If any step of an update fails, the old version goes back. Even an app that is open can be updated, this one included.

**The update that worked and said it didn't**

Asked to update itself, the app did so perfectly, then reported that Windows hadn't allowed it. Windows had given it the version number of the copy still running in memory. Now it checks the file itself, closes, and opens again as the new version.

**One plus sign**

Some downloads failed with "access denied", and others didn't. The cause was a single character in a web address, which was converted when it should have been left alone. It took a real download on a real laptop to find it.


<h2 id="limits">What it doesn't do</h2>

It doesn't update Windows, drivers or other programs, and it can't remove itself. The fingerprint shows that a download arrived unchanged. It doesn't replace a digital signature, which the apps don't have yet.


<h2 id="testing">Testing</h2>

**Done**

- [x] Signing in, installing, updating, damaged downloads and uninstalling, with a simulated GitHub
- [x] Signing in to the real GitHub, and installing two apps from it
- [x] Updating itself on a Windows machine in the cloud

**Still to do**

- [ ] Updating itself on a real PC
- [ ] Uninstalling an app from a real PC


<p>
<a href="welcome.md"><img src="../assets/art/previous-welcome.svg" alt="Previous: Welcome" width="49%"></a>&nbsp;<a href="calculator.md"><img src="../assets/art/next-calculator.svg" alt="Next: Calculator" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
