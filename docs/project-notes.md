# Horizon — project notes

[Back to the showcase](../README.md)

## Why it exists

The project began with three everyday frustrations: AI features the user did not choose, the cost of PDF tools, and a manufacturer printer app that failed to install its own driver on the author's PC. The resulting design choices were opt-in control, an independent PDF utility and a network printing workflow based on supported open standards.

<p><img src="../assets/art/why.svg" alt="Three frustrations. One decision." width="100%"></p>

## Implementation

There are two designed deployment paths: a custom image for a new PC, and Welcome to configure an existing Windows 11 installation without moving personal files. Both draw on shared settings to reduce drift. They are tested separately. The current version's removal test is still open.

- PowerShell scripts customise official Windows media and check the result.
- One list of settings drives the image, Welcome and PC Care, with documented supported undo paths.
- Ten C# applications share a WPF library.
- Releases are versioned and downloads are checked against SHA-256 checksums.
- Build scripts, a handbook, decision documentation and project/application tests support maintenance.

## Testing

**Done**

- [x] Horizon v14 was installed in a virtual machine on 25 December 2026, and all 335 settings were correct
- [x] Welcome added Horizon to a real laptop and removed it again, using an earlier release
- [x] Print and Scan printed on both sides and right to the edge on a real HP printer
- [x] The ten updated apps were compared with older versions on Windows machines in the cloud; those checks reported no regressions
- [x] Downloads are checked for integrity, sign-in tokens are protected by Windows, and releases use version numbers

**Next**

- [ ] See the new look and the UFO on real screens
- [ ] Repeat the removal test with the current version of Welcome
- [ ] Install from a physical USB stick, and on a wider range of hardware
- [ ] Print and scan with real printers from other brands, which have only been simulated so far
- [ ] Set up a reproducible build with automated checks
- [ ] Digitally sign the releases, and document the security trade-offs
- [ ] Record a short demo of setup, the app manager and removal

Microsoft Defender and Windows Update stay on by design. Horizon does change some Windows privacy and security settings, and it doesn't claim to be a security certification. A checksum confirms that a download arrived intact, not who published it, and the apps aren't digitally signed yet.



## Development story

The main repository went from its first commit to its 118th in just under 54 hours, between 24 and 26 December 2026. In that time the Windows image reached version 14, and every app had a working first version or better.

The project was developed through iterative collaboration between Chris and Claude. Chris chose the design direction, reviewed results and noticed that the earlier Welcome implementation left behind apps removed by the full image. Claude assisted with code, tests and documentation. A review of version 13 identified 36 findings; 33 were addressed and three retained intentionally. Another review found roughly 20 further issues. The emphasis was on keeping supported changes reversible and documenting untested behaviour, not simply on speed.

[Back to Horizon](../README.md)
