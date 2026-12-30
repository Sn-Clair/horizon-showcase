# Horizon OS

<p><img src="assets/art/hero.svg" alt="Horizon OS, a quieter Windows: a warm sunset and Sol the cat on the horizon." width="100%"></p>

**Windows 11, with a more considered everyday experience.**

Horizon is a personal systems integration project by **Christian Maiello**, built with AI-assisted development by Claude. It combines a customised Windows 11 Pro installation, ten purpose-built desktop apps and a visual system inspired by sunsets and a little planet inhabited by Sol.

The goal is to make the experience calmer, give users more control over unwanted features and bring ordinary utilities together. The underlying operating system is still Windows. Hardware, game, driver and update compatibility beyond the documented tests remains to be verified.

[Explore the apps](#apps) · [Architecture](#architecture) · [Testing](#testing) · [My role](#my-role)

## The experience

### PC Care

<a href="apps/pc-care.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/pc-care-light.webp"><img src="assets/screens/pc-care.webp" alt="PC Care on Windows, showing privacy and debloat settings, with Sol beneath the northern lights." width="100%"></picture></a>

[Explore PC Care →](apps/pc-care.md). Startup, drivers, system health and privacy in one place. Earlier values are recorded for supported undo operations, without overwriting changes made elsewhere.

### Print and Scan

<a href="apps/print-and-scan.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/print-and-scan-light.webp"><img src="assets/screens/print-and-scan.webp" alt="Print and Scan on Windows, showing a page preview, device options and custom margins." width="100%"></picture></a>

[Explore Print and Scan →](apps/print-and-scan.md). An independent interface for compatible modern network printers and scanners, using their advertised capabilities instead of assuming every device supports the same options. USB-only and legacy devices are outside its scope.

### Welcome

<a href="apps/welcome.md"><img src="assets/screens/welcome-ufo.gif" alt="The Welcome sequence: Sol awakens on a planet and travels by UFO to the first setup question." width="100%"></a>

[Explore Welcome →](apps/welcome.md). Ten setup steps designed for an existing Windows 11 installation as well as a fresh deployment. An earlier release was tested for removal; current-version removal is still an open test.

## Apps

The ten C# apps share a WPF library and one visual language. Each has a dedicated page with actual Windows screenshots, implementation details and limits.

- **[Welcome](apps/welcome.md)** — configuration and guided setup.
- **[PC Care](apps/pc-care.md)** — maintenance and privacy controls.
- **[Horizon Apps](apps/horizon-apps.md)** — app installation, updates and removal.
- **[Terminal](apps/terminal.md)** — a PowerShell environment with a Linux-inspired look.
- **[ISO Mount](apps/iso-mount.md)** — mount disc images as drives.
- **[Print and Scan](apps/print-and-scan.md)** — supported network printer and scanner workflows.
- **[PDF Reader](apps/pdf-reader.md)** — an independent document viewer and editor.
- **[Calculator](apps/calculator.md)** — live evaluation and scientific keys.
- **[Clock](apps/clock.md)** — timers, alarms and a stopwatch.
- **[Sunrise](apps/sunrise.md)** — a sunrise at sign-in.

<p><a href="apps/clock.md"><picture><source media="(prefers-color-scheme: light)" srcset="assets/screens/clock-light.webp"><img src="assets/screens/clock.webp" alt="Clock app on Windows, with timers represented as planets orbiting the sun." width="100%"></picture></a></p>

[See the complete visual tour and wallpaper collection](docs/visual-tour.md).

## Architecture

<img src="assets/art/map.svg" alt="Architecture diagram: shared configuration feeds the existing-PC workflow and the custom Windows image; Horizon Apps manages applications for both." width="100%">

- **Deployment:** PowerShell scripts customise official Windows media for a fresh installation.
- **Configuration:** a shared settings list reduces drift between the image, Welcome and PC Care.
- **Applications:** ten C# apps built on a shared WPF library.
- **Updates:** versioned releases with SHA-256 integrity checks.

[Read the implementation and design notes](docs/project-notes.md).

## Testing

**Documented results**

- Horizon v14: 335 of 335 settings matched in the virtual machine installation trial on 25 December 2026.
- An earlier Welcome release: addition and removal tested on a real laptop.
- Print and Scan: duplex and borderless printing tested on one real HP printer.
- All ten updated apps: compared with earlier versions on Windows cloud machines.

**Still open:** current-version removal, physical USB installation and broader hardware testing, other physical printer brands, reproducible automated builds, signing, and a recorded demonstration.

Microsoft Defender and Windows Update remain enabled by design. Horizon changes some privacy and security settings; it is not a security certification. SHA-256 checks provide an integrity check, not publisher authentication. The apps are not digitally signed.

[Full testing scope and limitations](docs/project-notes.md#testing).

## My role

I set the product direction, defined which Windows features to retain or remove, guided AI-assisted implementation and refined the user experience through repeated review. I also reviewed the deployment and testing approach and used the evolving build to identify behaviour that static checks missed.

This project brings together my IT support and systems integration background with AI-assisted software development: converting requirements into deployable changes, reviewing outcomes and distinguishing actual evidence from assumptions.

**Tools:** Windows 11 · PowerShell · C# · WPF · Git · GitHub Releases · virtual machines

[Read the development story and design decisions](docs/project-notes.md).

## Scope

Horizon is a customised Windows 11 installation, not an independent operating system or a production-ready distribution. This showcase offers no Windows image, installer, app or licence for download. Product names belong to their owners. Screenshots use sample data.

<p><img src="assets/art/signature.svg" alt="Christian Maiello. Built with Claude. Sol sits beneath a small moon." width="100%"></p>
