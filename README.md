<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/hero-dark.svg">
  <img src="assets/art/hero-light.svg" alt="Horizon OS: a quieter Windows. Sol the cat sits in front of a rising sun." width="100%">
</picture>
</p>

<br>

Horizon is Windows 11 Pro without the noise: no ads, no Copilot, no Edge, and no apps you didn't ask for. In their place come a calm look, eleven small apps, and Sol the cat. Underneath it's still Microsoft's Windows, so updates, drivers and games work as usual.

It's a personal project in Windows customisation, systems integration and deployment, by **Christian Maiello**, built with Claude.

[A look inside](#inside) &nbsp;·&nbsp; [The apps](#apps) &nbsp;·&nbsp; [How it works](#how) &nbsp;·&nbsp; [What's proven](#proof) &nbsp;·&nbsp; [My part](#role)

<br>

<h2 id="inside"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-inside-dark.svg"><img src="assets/art/title-inside-light.svg" alt="A look inside"></picture></h2>

<a href="assets/screens/welcome.png"><img src="assets/screens/welcome-panel.webp" alt="Welcome, choosing a background, with Sol sitting on the left" width="100%"></a>

**Welcome** asks how you'd like your PC, slide by slide. It also moves Horizon into a Windows you already have, and back out again.

<table>
  <tr>
    <td width="50%" valign="top"><a href="assets/screens/pc-care.png"><img src="assets/screens/pc-care-panel.webp" alt="PC Care with its privacy switches" width="100%"></a><br><b>PC Care</b><br>Startup, drivers, health and privacy. Every switch can be undone.</td>
    <td width="50%" valign="top"><a href="assets/screens/terminal.png"><img src="assets/screens/terminal-panel.webp" alt="Terminal with the Horizon sun made of dots, and Sol typing on a laptop" width="100%"></a><br><b>Terminal</b><br>A Linux look, with Sol at work in the corner.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="assets/screens/clock.png"><img src="assets/screens/clock-panel.webp" alt="Clock with timers drawn as setting suns" width="100%"></a><br><b>Clock</b><br>Every timer is a setting sun.</td>
    <td width="50%" valign="top"><a href="assets/screens/horizon-apps.png"><img src="assets/screens/horizon-apps-panel.webp" alt="Horizon Apps listing the apps with their versions" width="100%"></a><br><b>Horizon Apps</b><br>Installs the others and keeps them up to date.</td>
  </tr>
</table>

<br>

<h2 id="apps"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-apps-dark.svg"><img src="assets/art/title-apps-light.svg" alt="Eleven small apps"></picture></h2>

They share one look and one code library. Each is a single file, built with the compiler that Windows already has.

<table>
  <tr>
    <td width="33%" align="center" valign="top"><br><img src="assets/logos/calculator.svg" width="56" alt=""><br><b>Calculator</b><br>Calculates while you type<br><br></td>
    <td width="33%" align="center" valign="top"><br><img src="assets/logos/clock.svg" width="56" alt=""><br><b>Clock</b><br>Alarms, timers and a stopwatch<br><br></td>
    <td width="33%" align="center" valign="top"><br><img src="assets/logos/pdf-reader.svg" width="56" alt=""><br><b>PDF Reader</b><br>Reads and edits PDFs in tabs<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><img src="assets/logos/print-and-scan.svg" width="56" alt=""><br><b>Print and Scan</b><br>Network printing without a driver<br><br></td>
    <td align="center" valign="top"><br><img src="assets/logos/sunrise.svg" width="56" alt=""><br><b>Sunrise</b><br>A short sunrise when you sign in<br><br></td>
    <td align="center" valign="top"><br><img src="assets/logos/pc-care.svg" width="56" alt=""><br><b>PC Care</b><br>Looks after settings and drivers<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><img src="assets/logos/terminal.svg" width="56" alt=""><br><b>Terminal</b><br>PowerShell with a Linux look<br><br></td>
    <td align="center" valign="top"><br><img src="assets/logos/iso-mount.svg" width="56" alt=""><br><b>ISO Mount</b><br>Opens an ISO file as a drive<br><br></td>
    <td align="center" valign="top"><br><img src="assets/logos/connector-check.svg" width="56" alt=""><br><b>Connector Check</b><br>Watches a graphics card's power plug<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><img src="assets/logos/welcome.svg" width="56" alt=""><br><b>Welcome</b><br>Sets up Horizon with you<br><br></td>
    <td align="center" valign="top"><br><img src="assets/logos/horizon-apps.svg" width="56" alt=""><br><b>Horizon Apps</b><br>Installs and updates the rest<br><br></td>
    <td align="center" valign="top"><br><img src="assets/art/sol.svg" width="56" alt=""><br><b>Sol</b><br>Not an app. He's the cat<br><br></td>
  </tr>
</table>

<br>

<h2 id="how"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-how-dark.svg"><img src="assets/art/title-how-light.svg" alt="How it fits together"></picture></h2>

There are two ways in: a fresh installation from a custom ISO, or Welcome on a PC you already use. Both read the same list of settings, so they never disagree.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/map-dark.svg">
  <img src="assets/art/map-light.svg" alt="Shared settings feed Welcome and PC Care, which change a PC you already use. The official Windows 11 disc, the shared settings and the eleven apps go into the ISO build, which is tried in a virtual PC and then installs a new PC. Horizon Apps updates the apps on both." width="100%">
</picture>
</p>

<br>

| Part | How it's made |
| --- | --- |
| **Deployment** | A PowerShell pipeline that turns official Microsoft media into a custom installation image |
| **Settings** | One shared list for the ISO, Welcome and PC Care, with documented ways back |
| **Apps** | Eleven C# programs on a shared WPF library |
| **Updates** | A private release repository with a catalogue, versions and SHA-256 integrity checks |
| **Upkeep** | Build scripts, a handbook, decision records, structural checks and app tests |

<br>

<h2 id="proof"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-proof-dark.svg"><img src="assets/art/title-proof-light.svg" alt="What has been proven"></picture></h2>

- [x] ISO v14 passed its recorded trial in a virtual machine on 25 December 2026
- [x] Welcome moved Horizon into a real laptop and back out, with an earlier release
- [x] Downloads are checked for integrity, sign-in tokens are protected by Windows, and releases are versioned

**Still to come**

- [ ] The way back, tested again with the current Welcome
- [ ] Installing from a real USB stick, on more kinds of hardware
- [ ] A reproducible build with automated checks
- [ ] Signed releases, and a write-up of the security trade-offs
- [ ] A short demo of the setup, the app manager and the way back

Defender and Windows Update stay on by design. Some privacy and security settings of Windows are changed, and this is not a security certification. A checksum shows that a file matches its catalogue, not who published it. The apps are currently unsigned.

<br>

<h2 id="role"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-role-dark.svg"><img src="assets/art/title-role-light.svg" alt="My part in it"></picture></h2>

I defined the product direction and the Windows configuration, guided the development with Claude, iterated on the user experience, and reviewed how it's deployed, tested and distributed. Horizon combines my practical background in IT support and integration with AI-assisted software development.

**Made with** Windows 11 · PowerShell · C# · WPF · Git · GitHub Releases · virtual machines

<br>

<h2 id="scope"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-scope-dark.svg"><img src="assets/art/title-scope-light.svg" alt="The small print"></picture></h2>

This is the showcase of a private, personal project. Horizon is based on Windows 11 and isn't a separate operating system. Windows is a Microsoft product, and no ISO, installer, app or licence is offered here. Horizon isn't claimed to work on every PC, or to be ready for production.

The pictures use mostly sample data, and the one of Horizon Apps is redrawn from the app's own layout.

<br>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/goodnight-dark.svg">
  <img src="assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
