<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-connector-check-dark.svg">
  <img src="../assets/art/app-connector-check-light.svg" alt="Connector Check: Six pins, watched one by one" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.4, December 2026

Some powerful graphics cards use a plug with six power pins. If one makes poor contact, the others carry too much current, and the plug can melt. This app shows the current on each pin, and warns you if something looks wrong.

It supports the ASUS ROG Astral RTX 5080 and 5090 and the ROG Matrix RTX 5090, and has been tried on one of them. Most other cards don't measure the pins separately, so no program could show this.

<a href="../assets/screens/connector-check.png"><img src="../assets/screens/connector-check-panel.webp" alt="The Connector Check window" width="100%"></a>

The picture shows simulated measurements.

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| The manufacturer's tool | Horizon Connector Check |
| --- | --- |
| Is a large tuning suite, with this as one function | Does this one thing |
| Can change how the card runs | Can only read, because the code for writing was left out on purpose |
| Has to be installed | Is a single file, with no ASUS software needed |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**Reading what isn't documented.** ASUS doesn't explain how to read this sensor. Three open-source projects show how: LibreHardwareMonitor, 12vhpwr-guard and astral-hwmon. Their findings agree, and they made this app possible. No code was copied from them.

**Safety by omission.** The sensor shares its wires with chips that control the card's voltage, where a wrong command could destroy the card. So the app contains no way to send one, and it asks only cards on its list.

**Knowing when not to judge.** At low power, uneven pins mean very little. The app waits for a heavy load before it gives a verdict.

**Plain words.** It says "Your connector looks good" or "Too much current on pin 3", and then what to do about it.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It watches only while it's open, and it never shuts anything down by itself. A good result is no guarantee. It means that the current was shared well while the app was watching.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] The rules for good, uneven, missing and excessive current, with simulated measurements
- [x] Reading a real card with little to do, where the total was close to NVIDIA's own figure
- [ ] A real card under heavy load
- [ ] The warning during a full-screen game

<br>

[Previous: ISO Mount](iso-mount.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Welcome](welcome.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
