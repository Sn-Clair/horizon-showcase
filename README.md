<p align="center">
  <img src="assets/horizon.png" alt="Horizon OS — a quiet Windows 11, with its own look and apps" width="100%">
</p>

<p align="center">
  <b>Windows customisation · Systems integration · Windows deployment</b>
</p>

<p align="center">
  A personal engineering project by Christian Maiello, built with Claude.<br>
  Windows 11 Pro underneath. A calmer, more cohesive experience on top.
</p>

<p align="center">
  <a href="#the-experience">The experience</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#verification-and-safety">Verification</a> ·
  <a href="#my-contribution">My contribution</a>
</p>

> **Portfolio showcase:** Horizon is a private personal project, not a separate operating system or a publicly distributed Windows ISO. Screenshots show the existing interfaces, including sample data used for demonstration. No installer is offered here.

## The experience

Horizon began with a practical question: can a standard Windows installation feel quieter and more intentional without replacing Windows itself? The result is a scripted Windows configuration, a coordinated visual identity and a family of eleven small utilities. Sol, the cat, gives the setup its character.

<table>
  <tr>
    <td width="50%"><img src="assets/welcome.png" alt="Welcome setup interface"><br><b>Welcome</b><br>Guided setup and migration into an existing Windows installation.</td>
    <td width="50%"><img src="assets/pc-care.png" alt="PC Care privacy settings"><br><b>PC Care</b><br>A single place for system settings, privacy, startup and maintenance.</td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/horizon-apps.png" alt="Horizon app manager"><br><b>Horizon Apps</b><br>Installs and updates the utility suite from private GitHub releases (sample catalogue shown).</td>
    <td width="50%"><img src="assets/clock.png" alt="Horizon clock timers"><br><b>Clock</b><br>Shared visual identity applied to everyday tools.</td>
  </tr>
</table>

## What I built

| Area | Implementation |
| --- | --- |
| **Deployment** | PowerShell pipeline for a custom Windows installation image, starting with official Microsoft media. |
| **System configuration** | Shared settings consumed by the ISO builder and runtime tools, with documented restoration paths. |
| **Applications** | Eleven C# utilities, a shared WPF component library, and coordinated visual assets. |
| **Distribution** | Separate private release repository, app catalogue, versioned binaries and SHA-256 integrity checks. |
| **Maintainability** | Build scripts, source documentation, decision records, structural checks and application tests. |

## Architecture

```mermaid
flowchart TD
    A["Official Windows 11 media"] --> D["PowerShell ISO build"]
    B["Shared configuration"] --> D
    B --> E["Welcome / PC Care"]
    C["C# + shared WPF components"] --> F["Application builds"]
    F --> D
    F --> G["Private GitHub releases"]
    D --> H["Virtual machine validation"]
    G --> I["Horizon Apps updater"]
    E --> J["Existing Windows installation"]
    H --> K["Custom Windows installation"]
    I --> J
    I --> K
```

The same configuration is used across installation and runtime tools. Application releases remain separate from the operating system build.

## Verification and safety

| Status | Evidence |
| --- | --- |
| **Documented** | ISO v14 passed its recorded virtual machine trial on 25 December 2026. |
| **Documented** | Welcome migration and restoration were tested on a laptop with an earlier release. |
| **Implemented** | App download integrity checks; Windows-protected sign-in token storage; versioned releases. |
| **Pending** | Repeat restoration test for current Welcome, real USB installation, wider hardware validation. |
| **Pending** | Automated build gates and cryptographic release signing. |

Defender and Windows Update are retained by design. Some Windows privacy and security settings are changed; the project is not a security certification. A checksum verifies integrity against its catalogue, not the identity of the publisher. The executables are currently unsigned.

## My contribution

I defined the product direction and Windows configuration, guided the development with Claude, iterated on the user experience, and reviewed the deployment, testing and distribution approach. Horizon combines my practical IT support and integration background with AI-assisted software development.

**Tools:** Windows 11 · PowerShell · C# · WPF · Git · GitHub Releases · Virtual machines

## Next milestones

- [ ] Repeat current-version restoration and upgrade tests.
- [ ] Establish a reproducible build and verification pipeline.
- [ ] Improve release authenticity and document security trade-offs.
- [ ] Record a short demo of the setup, app manager and rollback.

## Project scope

Personal, private engineering project. Windows is a Microsoft product. No Microsoft installation media or licence is being distributed here. No claims of compatibility with every PC, or of production readiness, are made.
