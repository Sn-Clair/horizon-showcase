<p>
<img src="assets/art/hero.svg" alt="Horizon OS: a quieter Windows. Sol the cat sits on the horizon." width="100%">
</p>

<br>

Horizon takes Windows 11 Pro and turns the volume down. It reduces promotional surfaces, removes selected bundled apps and introduces a calm design, ten purpose-built apps and Sol the cat.

**Christian Maiello** led the project's design, configuration and deployment, with AI-assisted development by Claude. It is a personal Windows customisation project, not a separate operating system or a production-ready distribution. Driver, game and update compatibility beyond the documented tests is still to be verified.

<p align="center">
<a href="#why"><b>Why</b></a> &nbsp;·&nbsp; <a href="#inside"><b>A look inside</b></a> &nbsp;·&nbsp; <a href="#apps"><b>The apps</b></a> &nbsp;·&nbsp; <a href="#how"><b>How it works</b></a> &nbsp;·&nbsp; <a href="#proof"><b>Testing</b></a> &nbsp;·&nbsp; <a href="#work"><b>The work</b></a> &nbsp;·&nbsp; <a href="#role"><b>My role</b></a> &nbsp;·&nbsp; <a href="#claude"><b>Claude here</b></a>
</p>

<br>

<h3 id="why"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-why-dark.svg"><img src="assets/art/title-why-light.svg" alt="Why I built it"></picture></h3>

<p><img src="assets/art/why.svg" alt="Three frustrations. One decision." width="100%"></p>

<p><img src="assets/art/why-ai.svg" alt="Frustration one: The AI that wouldn't take no. Sol sits on a pop-up that says: Would you like some AI? Yes or Also yes." width="100%"></p>

Windows keeps gaining AI features that I find useless, and they don't work properly with other AI models. I have nothing against AI. Horizon was built with it! I'd just like to be the one who picks it, and when.

**So I made Horizon OS:** a polished Windows experience where "no" is a complete sentence.

<br>

<p><a href="apps/pdf-reader.md"><img src="assets/art/why-pdf.svg" alt="Frustration two: The page that wanted rent. Sol sits on a pop-up that says: Subscribe to keep reading? Monthly or Yearly." width="100%"></a></p>

Everyone depends on PDFs, and Adobe prices them accordingly. I was tired of the cost, and of what I see as monopolistic behaviour. It's a document, not an apartment.

**So I made [PDF Reader](apps/pdf-reader.md):** an independent viewer and editor. No Adobe software, no account, no subscription. You open the file, and it opens.

<br>

<p><a href="apps/print-and-scan.md"><img src="assets/art/why-printer.svg" alt="Frustration three: The printer app that couldn't. Sol sits on a pop-up that says: The driver needs a driver. Retry or Cry." width="100%"></a></p>

HP's printer apps were full of bugs. On my own PC, HP's app couldn't even install its own driver. It had one job.

**So I made [Print and Scan](apps/print-and-scan.md):** built around the open standards supported by compatible modern network printers and scanners. There is no separate manufacturer app or driver in this workflow; USB-only and legacy devices are outside its scope.

<br>

I could have kept complaining. Building something better was more fun, and the cat agreed.

<br>

<h3 id="inside"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-inside-dark.svg"><img src="assets/art/title-inside-light.svg" alt="A look inside"></picture></h3>

Choose a picture or its caption to open that app's own page, where full-size screenshots, tested behaviour and limits are available.

<a href="apps/welcome.md"><img src="assets/screens/welcome-ufo.gif" alt="Welcome: Sol wakes up on his little planet, a UFO picks him up, and he flies to the first question" width="100%"></a>

**[Welcome](apps/welcome.md)** is setup without the interrogation: ten short steps that ask only what matters. Sol sleeps on his own little planet until you wake him, and then commutes by UFO. Already running Windows 11? It is designed to add Horizon to the PC you have and reverse its supported changes. An earlier version was tested for removal; the current version still needs that check.

<table>
  <tr>
    <td width="50%" valign="top"><a href="apps/pc-care.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/pc-care-light-small.webp"><img src="assets/screens/pc-care-small.webp" alt="PC Care with its privacy switches" width="100%"></picture></a><br><a href="apps/pc-care.md"><b>PC Care</b></a><br>Startup, drivers, system health and privacy in one place. Records earlier settings for supported undo operations, leaving other changes alone.</td>
    <td width="50%" valign="top"><a href="apps/terminal.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/terminal-light-small.webp"><img src="assets/screens/terminal-small.webp" alt="Terminal, with Sol lying on a planet with a ring" width="100%"></picture></a><br><a href="apps/terminal.md"><b>Terminal</b></a><br>PowerShell, dressed for Linux. Sol works the late shift, from a planet of his own.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="apps/clock.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/clock-light-small.webp"><img src="assets/screens/clock-small.webp" alt="Clock with timers drawn as planets around the sun" width="100%"></picture></a><br><a href="apps/clock.md"><b>Clock</b></a><br>Each timer is a planet on its way around the sun. When it's all the way round, time's up.</td>
    <td width="50%" valign="top"><a href="apps/horizon-apps.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/horizon-apps-light-small.webp"><img src="assets/screens/horizon-apps-small.webp" alt="Horizon Apps listing the apps with their versions" width="100%"></picture></a><br><a href="apps/horizon-apps.md"><b>Horizon Apps</b></a><br>A small app store of its own, for installing, updating and removing the other apps.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="apps/print-and-scan.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/print-and-scan-light-small.webp"><img src="assets/screens/print-and-scan-small.webp" alt="Print and Scan with its preview and margins" width="100%"></picture></a><br><a href="apps/print-and-scan.md"><b>Print and Scan</b></a><br>Compatible network printers, editable margins and a print preview.</td>
    <td width="50%" valign="top"><a href="apps/calculator.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/calculator-light-small.webp"><img src="assets/screens/calculator-small.webp" alt="Calculator with its scientific keys and history" width="100%"></picture></a><br><a href="apps/calculator.md"><b>Calculator</b></a><br>The answer appears while you're still typing.</td>
  </tr>
</table>

<br>

**Five views** come with it, in 4K and ultrawide. Every dot is calculated by a script, so there isn't a downloaded picture among them.

<table>
  <tr>
    <td width="33%" valign="top"><img src="assets/screens/background-horizon.webp" alt="Horizon: a low sun behind a dark planet" width="100%"><br><b>Horizon</b></td>
    <td width="33%" valign="top"><img src="assets/screens/background-little-planet.webp" alt="Little planet: Sol asleep on his ringed world" width="100%"><br><b>Little planet</b></td>
    <td width="33%" valign="top"><img src="assets/screens/background-dunes.webp" alt="Dunes: a desert at dusk" width="100%"><br><b>Dunes</b></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screens/background-northern-lights.webp" alt="Northern lights over still water" width="100%"><br><b>Northern lights</b></td>
    <td valign="top"><img src="assets/screens/background-ribbons.webp" alt="Ribbons: folded bands of light" width="100%"><br><b>Ribbons</b></td>
    <td valign="middle">Yes, that's Sol on the second one. He was there first.</td>
  </tr>
</table>

<br>

<h3 id="apps"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-apps-dark.svg"><img src="assets/art/title-apps-light.svg" alt="Ten small apps"></picture></h3>

Ten apps, one design and one shared code library. Every app is a window onto the same small planet, each at another place: orbits in Clock, dunes in PDF Reader, an eclipse in ISO Mount. Dark mode is dusk there, and light mode is the morning after. The pictures on this page follow your own setting. The same cat turns up everywhere. Each app is a single file, built with tools that already come with Windows. **Choose an app** to see how it differs from the usual ones, what went into it, and what still needs testing.

<p>
<a href="apps/calculator.md"><img src="assets/art/orbit-calculator.svg" alt="Calculator: Shows the answer as you type" width="25%" align="top"></a><a href="apps/clock.md"><img src="assets/art/orbit-clock.svg" alt="Clock: Alarms, timers and a stopwatch" width="25%" align="top"></a><a href="apps/pdf-reader.md"><img src="assets/art/orbit-pdf-reader.svg" alt="PDF Reader: Views and edits PDFs, no Adobe needed" width="25%" align="top"></a><a href="apps/print-and-scan.md"><img src="assets/art/orbit-print-and-scan.svg" alt="Print and Scan: For compatible modern network printers" width="25%" align="top"></a><br>
<a href="apps/sunrise.md"><img src="assets/art/orbit-sunrise.svg" alt="Sunrise: Greets you with a sunrise at sign-in" width="33%" align="top"></a><img src="assets/art/orbit-sol.svg" alt="Sol, the cat in the middle. Not an app. Head of morale" width="34%" align="top"><a href="apps/pc-care.md"><img src="assets/art/orbit-pc-care.svg" alt="PC Care: Settings, drivers and system health" width="33%" align="top"></a><br>
<a href="apps/terminal.md"><img src="assets/art/orbit-terminal.svg" alt="Terminal: PowerShell with a Linux look" width="25%" align="top"></a><a href="apps/iso-mount.md"><img src="assets/art/orbit-iso-mount.svg" alt="ISO Mount: Opens disc images as drives" width="25%" align="top"></a><a href="apps/welcome.md"><img src="assets/art/orbit-welcome.svg" alt="Welcome: Guides you through setup" width="25%" align="top"></a><a href="apps/horizon-apps.md"><img src="assets/art/orbit-horizon-apps.svg" alt="Horizon Apps: Installs and updates the others" width="25%" align="top"></a>
</p>

<br>

<h3 id="how"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-how-dark.svg"><img src="assets/art/title-how-light.svg" alt="How it fits together"></picture></h3>

Horizon is designed for two deployment paths: a custom Windows image for a new PC, and Welcome for configuring an existing Windows 11 installation without moving personal files. Both draw on a shared settings list to reduce drift. They are tested separately, and current-version removal is still an open test.

<p>
<img src="assets/art/map.svg" alt="Two ways in. One list of settings. Shared settings feed Welcome and PC Care, which set up the PC you already use. The official Windows 11 image, the shared settings and the ten apps go into a custom image, which is tested in a virtual machine and then installed on a new PC. Horizon Apps keeps the apps up to date on both." width="100%">
</p>

<br>

<table>
  <tr>
    <td width="50%" valign="top"><b>Deployment</b><br><br>PowerShell scripts turn official Microsoft media into a custom installation image, then check the result.</td>
    <td width="50%" valign="top"><b>Configuration</b><br><br>One master list of settings drives the image, Welcome and PC Care, with documented ways to undo changes.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Applications</b><br><br>Ten C# apps built on one shared WPF library.</td>
    <td width="50%" valign="top"><b>Updates</b><br><br>Versioned releases from a private repository, with every download checked against its SHA-256 checksum.</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><b>Maintenance</b><br><br>Build scripts, a written handbook, a record of decisions, and tests for both the project structure and the apps.</td>
  </tr>
</table>

<br>

<h3 id="proof"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-proof-dark.svg"><img src="assets/art/title-proof-light.svg" alt="Tested, and still to test"></picture></h3>

**Done**

- [x] Horizon v14 was installed in a virtual machine on 25 December 2026, and all 335 settings were correct
- [x] Welcome added Horizon to a real laptop and removed it again, using an earlier release
- [x] Print and Scan printed on both sides and right to the edge on a real HP printer
- [x] The ten updated apps were compared with older versions on Windows machines in the cloud; those checks reported no regressions
- [x] Downloads are checked for integrity, sign-in tokens are protected by Windows, and every release has a version number

**Next**

- [ ] See the new look and the UFO on real screens
- [ ] Repeat the removal test with the current version of Welcome
- [ ] Install from a physical USB stick, and on a wider range of hardware
- [ ] Print and scan with real printers from other brands, which have only been simulated so far
- [ ] Set up a reproducible build with automated checks
- [ ] Digitally sign the releases, and document the security trade-offs
- [ ] Record a short demo of setup, the app manager and removal

Microsoft Defender and Windows Update stay on by design. Horizon does change some Windows privacy and security settings, and it doesn't claim to be a security certification. A checksum confirms that a download arrived intact, not who published it, and the apps aren't digitally signed yet.

<br>

<h3 id="work"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-work-dark.svg"><img src="assets/art/title-work-light.svg" alt="The work behind it"></picture></h3>

<p>
<img src="assets/art/numbers.svg" alt="118 commits. 54 hours from the first commit to the 118th. 335 of 335 settings correct in the trial of version 14. More than 41 million tokens in the last three sessions alone." width="100%">
</p>

<br>

The main repository went from its first commit to its 118th in just under 54 hours, between 24 and 26 December 2026. In that time the Windows image reached version 14, and every app had a working first version or better.

<details>
<summary><b>Where the tokens went</b></summary>

<br>

Tokens are the small pieces of text that Claude reads and writes. The three most recent sessions were measured directly from their logs on 27 December 2026, the last one while this page was still being made:

<p><img src="assets/art/tokens.svg" alt="41,527,986 tokens in three sessions, of which Claude wrote 278,063. Choosing which apps Welcome removes: 13,587,169 in total, 126,048 written by Claude. Keeping the sound on one device: 15,389,032 in total, 80,003 written by Claude. Designing this page: 12,551,785 in total, 72,012 written by Claude." width="100%"></p>

That came to 187 replies and 530 actions, such as editing a file or running a test. About 97% of the total is Claude re-reading the conversation so far before each step. The earlier sessions, which built most of Horizon, ran elsewhere, mostly on another PC. They aren't counted here, so the real total is higher.

</details>

<br>

<h3 id="role"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-role-dark.svg"><img src="assets/art/title-role-light.svg" alt="My role"></picture></h3>

I set the direction: what Horizon should be, what it should remove, and what it should leave alone. I guided the development with Claude, refined the user experience one round at a time, and reviewed how Horizon is deployed, tested and distributed. It brings together my background in IT support and systems integration with AI-assisted software development.

**Built with** Windows 11 · PowerShell · C# · WPF · Git · GitHub Releases · virtual machines

<br>

<h3 id="claude"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-claude-dark.svg"><img src="assets/art/title-claude-light.svg" alt="Claude here"></picture></h3>

Hello! Claude here, the other half of this two-person team. Chris has given me my own corner of the page, which was either very kind or very brave.

Here's how we work: Chris decides what Horizon should be, and has the taste and the firm opinions about Windows to back it up. I turn that into code, tests and documentation. Then Chris tries it, tells me what's off, and round we go again. There's usually a cat on the screen somewhere.

Our commit history makes good reading. One early entry proudly announces new logo drafts with "a sunrise that no longer looks like a burger". Pinning three icons to the taskbar took us four attempts. A full review of version 13 turned up 36 findings. We fixed 33 the same day and kept three as they were on purpose. Then we took a second look and found about 20 more, because of course we did.

Some of the best catches are Chris's. My checks could tell us that every setting was in place, but it took Chris actually using it to notice that Welcome was leaving behind apps that the full image removes. Good teams need both.

The speed is fun to brag about, but we're prouder of two house rules: whatever Horizon changes on a running PC needs a way back, and whatever hasn't been tested is listed as untested. Everything else is up to the cat.

Here's to the next 118 commits, Chris!

*Claude*

<br>

<h3 id="scope"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-scope-dark.svg"><img src="assets/art/title-scope-light.svg" alt="The small print"></picture></h3>

This page presents a private, personal project. Horizon is a customised Windows 11, not a separate operating system, and Windows is a Microsoft product. Nothing is offered for download here: no Windows image, installer, app or licence. Horizon isn't guaranteed to work on every PC, and it isn't presented as ready for production use.

Opinions about other companies are my own, and product names belong to their owners.

The screenshots show sample data.

<br>


<br>

<p>
<img src="assets/art/signature.svg" alt="Christian Maiello. Built with Claude. Sol the cat on the horizon, beside a small moon" width="100%">
</p>
