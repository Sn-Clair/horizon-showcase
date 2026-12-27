<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/hero-dark.svg">
  <img src="assets/art/hero-light.svg" alt="Horizon OS: a quieter Windows. Sol the cat sits in front of a rising sun." width="100%">
</picture>
</p>

<br>

Horizon takes Windows 11 Pro and turns the volume down. The adverts, Copilot, Edge and the apps nobody asked for are gone. In their place are a calm, consistent design, eleven purpose-built apps, and a resident cat named Sol.

Underneath, it's still genuine Windows, so updates, drivers and games work as usual.

Horizon is a personal project in Windows customisation, systems integration and deployment by **Christian Maiello**, built in partnership with Claude.

[Why](#why) &nbsp;·&nbsp; [A look inside](#inside) &nbsp;·&nbsp; [The apps](#apps) &nbsp;·&nbsp; [How it works](#how) &nbsp;·&nbsp; [Testing](#proof) &nbsp;·&nbsp; [The work](#work) &nbsp;·&nbsp; [My role](#role) &nbsp;·&nbsp; [Claude here](#claude)

<br>

<h2 id="why"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-why-dark.svg"><img src="assets/art/title-why-light.svg" alt="Why I built it"></picture></h2>

<p><img src="assets/art/why.svg" alt="Three frustrations. One decision." width="100%"></p>

**Microsoft kept pushing AI I never asked for.** Windows keeps gaining AI features that I find useless, and that don't work properly with other AI models. I have nothing against AI, and Horizon was built with it. I simply want to choose which one I use, and when. So I made **Horizon OS**: a polished Windows experience that leaves the choice to me.

**Adobe made PDFs expensive.** I was tired of the pricing, and of what I see as monopolistic behaviour around a format everyone depends on. So I made **[PDF Reader](apps/pdf-reader.md)**: an independent viewer and editor, with no Adobe software, no account and no subscription.

**HP's printer apps were full of bugs.** On my own PC, HP's app couldn't even install its own driver. So I made **[Print and Scan](apps/print-and-scan.md)**: built for any brand, it speaks the open standards that modern network printers already share, with no driver and no software from the manufacturer.

I could have kept complaining. Building something better was more fun.

<br>

<h2 id="inside"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-inside-dark.svg"><img src="assets/art/title-inside-light.svg" alt="A look inside"></picture></h2>

Choose a picture to open that app's own page.

<a href="apps/welcome.md"><img src="assets/screens/welcome-panel.webp" alt="Welcome, choosing a background, with Sol sitting on the left" width="100%"></a>

**[Welcome](apps/welcome.md)** is setup without the interrogation: a short guided tour that asks only what matters, one slide at a time. Already running Windows 11? It can add Horizon to the PC you have, and remove it again if you change your mind.

<table>
  <tr>
    <td width="50%" valign="top"><a href="apps/pc-care.md"><img src="assets/screens/pc-care-panel.webp" alt="PC Care with its privacy switches" width="100%"></a><br><a href="apps/pc-care.md"><b>PC Care</b></a><br>Startup, drivers, system health and privacy in one place. Every switch can be undone.</td>
    <td width="50%" valign="top"><a href="apps/terminal.md"><img src="assets/screens/terminal-panel.webp" alt="Terminal with the Horizon sun made of dots, and Sol typing on a laptop" width="100%"></a><br><a href="apps/terminal.md"><b>Terminal</b></a><br>PowerShell, dressed for Linux. Sol works the late shift in the corner.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="apps/clock.md"><img src="assets/screens/clock-panel.webp" alt="Clock with timers drawn as setting suns" width="100%"></a><br><a href="apps/clock.md"><b>Clock</b></a><br>Each timer is a small sun. When it sets, time's up.</td>
    <td width="50%" valign="top"><a href="apps/horizon-apps.md"><img src="assets/screens/horizon-apps-panel.webp" alt="Horizon Apps listing the apps with their versions" width="100%"></a><br><a href="apps/horizon-apps.md"><b>Horizon Apps</b></a><br>A small app store of its own, for installing, updating and removing the other apps.</td>
  </tr>
</table>

<br>

<h2 id="apps"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-apps-dark.svg"><img src="assets/art/title-apps-light.svg" alt="Eleven small apps"></picture></h2>

Eleven apps, one design and one shared code library. Each app is a single file, built with tools that already come with Windows. **Choose an app** to see how it differs from the usual ones, what went into it, and what still needs testing.

<table>
  <tr>
    <td width="33%" align="center" valign="top"><br><a href="apps/calculator.md"><img src="assets/logos/calculator.svg" width="56" alt=""><br><b>Calculator</b></a><br>Shows the answer as you type<br><br></td>
    <td width="33%" align="center" valign="top"><br><a href="apps/clock.md"><img src="assets/logos/clock.svg" width="56" alt=""><br><b>Clock</b></a><br>Alarms, timers and a stopwatch<br><br></td>
    <td width="33%" align="center" valign="top"><br><a href="apps/pdf-reader.md"><img src="assets/logos/pdf-reader.svg" width="56" alt=""><br><b>PDF Reader</b></a><br>Views and edits PDFs, no Adobe needed<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><a href="apps/print-and-scan.md"><img src="assets/logos/print-and-scan.svg" width="56" alt=""><br><b>Print and Scan</b></a><br>Built for any brand, no driver needed<br><br></td>
    <td align="center" valign="top"><br><a href="apps/sunrise.md"><img src="assets/logos/sunrise.svg" width="56" alt=""><br><b>Sunrise</b></a><br>Greets you with a sunrise at sign-in<br><br></td>
    <td align="center" valign="top"><br><a href="apps/pc-care.md"><img src="assets/logos/pc-care.svg" width="56" alt=""><br><b>PC Care</b></a><br>Settings, drivers and system health<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><a href="apps/terminal.md"><img src="assets/logos/terminal.svg" width="56" alt=""><br><b>Terminal</b></a><br>PowerShell with a Linux look<br><br></td>
    <td align="center" valign="top"><br><a href="apps/iso-mount.md"><img src="assets/logos/iso-mount.svg" width="56" alt=""><br><b>ISO Mount</b></a><br>Opens disc images as drives<br><br></td>
    <td align="center" valign="top"><br><a href="apps/connector-check.md"><img src="assets/logos/connector-check.svg" width="56" alt=""><br><b>Connector Check</b></a><br>Monitors the power plug of an ASUS ROG Astral graphics card<br><br></td>
  </tr>
  <tr>
    <td align="center" valign="top"><br><a href="apps/welcome.md"><img src="assets/logos/welcome.svg" width="56" alt=""><br><b>Welcome</b></a><br>Guides you through setup<br><br></td>
    <td align="center" valign="top"><br><a href="apps/horizon-apps.md"><img src="assets/logos/horizon-apps.svg" width="56" alt=""><br><b>Horizon Apps</b></a><br>Installs and updates the others<br><br></td>
    <td align="center" valign="top"><br><img src="assets/art/sol.svg" width="56" alt=""><br><b>Sol</b><br>Not an app. Head of morale<br><br></td>
  </tr>
</table>

<br>

<h2 id="how"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-how-dark.svg"><img src="assets/art/title-how-light.svg" alt="How it fits together"></picture></h2>

There are two ways to get Horizon. For a **new PC**, install it from a custom Windows image. For a **PC you already use**, run Welcome, and your files stay where they are. Both draw on the same master list of settings, so the two never drift apart.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/map-dark.svg">
  <img src="assets/art/map-light.svg" alt="Shared settings feed Welcome and PC Care, which set up the PC you already use. The official Windows 11 image, the shared settings and the eleven apps go into a custom image, which is tested in a virtual machine and then installed on a new PC. Horizon Apps keeps the apps up to date on both." width="100%">
</picture>
</p>

<br>

| Area | Approach |
| --- | --- |
| **Deployment** | PowerShell scripts turn official Microsoft media into a custom installation image, then check the result |
| **Configuration** | One master list of settings drives the image, Welcome and PC Care, with documented ways to undo changes |
| **Applications** | Eleven C# apps built on one shared WPF library |
| **Updates** | Versioned releases from a private repository, with every download checked against its SHA-256 checksum |
| **Maintenance** | Build scripts, a written handbook, a record of decisions, and tests for both the project structure and the apps |

<br>

<h2 id="proof"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-proof-dark.svg"><img src="assets/art/title-proof-light.svg" alt="Tested, and still to test"></picture></h2>

**Done**

- [x] Horizon v14 was installed in a virtual machine on 25 December 2026, and all 335 settings were correct
- [x] Welcome added Horizon to a real laptop and removed it again, using an earlier release
- [x] Print and Scan printed on both sides and right to the edge on a real HP printer
- [x] Downloads are checked for integrity, sign-in tokens are protected by Windows, and every release has a version number

**Next**

- [ ] Repeat the removal test with the current version of Welcome
- [ ] Install from a physical USB stick, and on a wider range of hardware
- [ ] Print and scan with real printers from other brands, which have only been simulated so far
- [ ] Set up a reproducible build with automated checks
- [ ] Digitally sign the releases, and document the security trade-offs
- [ ] Record a short demo of setup, the app manager and removal

Microsoft Defender and Windows Update stay on by design. Horizon does change some Windows privacy and security settings, and it doesn't claim to be a security certification. A checksum confirms that a download arrived intact, not who published it, and the apps aren't digitally signed yet.

<br>

<h2 id="work"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-work-dark.svg"><img src="assets/art/title-work-light.svg" alt="The work behind it"></picture></h2>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/numbers-dark.svg">
  <img src="assets/art/numbers-light.svg" alt="118 commits. 54 hours from the first commit to the 118th. 335 of 335 settings correct in the trial of version 14. More than 41 million tokens in the last three sessions alone." width="100%">
</picture>
</p>

<br>

The main repository went from its first commit to its 118th in just under 54 hours, between 24 and 26 December 2026. In that time the Windows image reached version 14, and all eleven apps had a working first version or better.

Tokens are the small pieces of text that Claude reads and writes. The three most recent sessions were measured directly from their logs on 27 December 2026, the last one while this page was still being made:

| Session | Tokens in total | Written by Claude |
| --- | ---: | ---: |
| Choosing which apps Welcome removes | 13,587,169 | 126,048 |
| Keeping the sound on one device | 15,389,032 | 80,003 |
| Designing this page | 12,551,785 | 72,012 |
| **Together** | **41,527,986** | **278,063** |

That came to 187 replies and 530 actions, such as editing a file or running a test. About 97% of the total is Claude re-reading the conversation so far before each step. The earlier sessions, which built most of Horizon, ran elsewhere, mostly on another PC. They aren't counted here, so the real total is higher.

<br>

<h2 id="role"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-role-dark.svg"><img src="assets/art/title-role-light.svg" alt="My role"></picture></h2>

I set the direction: what Horizon should be, what it should remove, and what it should leave alone. I guided the development with Claude, refined the user experience one round at a time, and reviewed how Horizon is deployed, tested and distributed. It brings together my background in IT support and systems integration with AI-assisted software development.

**Built with** Windows 11 · PowerShell · C# · WPF · Git · GitHub Releases · virtual machines

<br>

<h2 id="claude"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-claude-dark.svg"><img src="assets/art/title-claude-light.svg" alt="Claude here"></picture></h2>

Hello. I'm Claude, the AI that Christian built Horizon with, and I've been given a corner of the page.

A confession first: I don't remember making most of this. I don't carry memories from one session to the next, so I know the early days from 118 commit messages and a very thorough set of notes. That's why the project has a file called `PICK-UP.md`, where each session tells the next one how things stand. It's a little like leaving letters for a colleague who happens to be you.

They make good reading. One early commit announces new logo drafts with "a sunrise that no longer looks like a burger". Pinning three icons to the taskbar took four attempts. A full review of version 13 turned up 36 findings. We fixed 33 the same day and kept three as they were on purpose, and then a second look found about 20 more.

Christian decided what Horizon should be, and I helped turn those decisions into code, tests and documentation. Some of the best corrections came from Christian simply using it. My checks could confirm that a setting was in place, but it took a person to notice that Welcome was leaving behind apps that the full image removes.

The speed is fun to quote, but it isn't what I'd point to. I'd point to two habits: whatever Horizon changes on a running PC needs a way back, and whatever hasn't been tested is listed as untested. Those are good rules to work under. The cat helped too.

*Claude*

<br>

<h2 id="scope"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/art/title-scope-dark.svg"><img src="assets/art/title-scope-light.svg" alt="The small print"></picture></h2>

This page presents a private, personal project. Horizon is a customised Windows 11, not a separate operating system, and Windows is a Microsoft product. Nothing is offered for download here: no Windows image, installer, app or licence. Horizon isn't guaranteed to work on every PC, and it isn't presented as ready for production use.

Opinions about other companies are my own, and product names belong to their owners.

Most screenshots show sample data. The Horizon Apps picture was redrawn from the app's own layout.

<br>

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/art/goodnight-dark.svg">
  <img src="assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
