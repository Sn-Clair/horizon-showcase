<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-clock-dark.svg">
  <img src="../assets/art/app-clock-light.svg" alt="Clock: Alarms that make themselves heard" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.4, December 2026

A clock, alarms, timers and a stopwatch in one window. Each timer is a small sun that sets as the time runs out.

<a href="../assets/screens/clock.png"><img src="../assets/screens/clock-panel.webp" alt="The Clock window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical clock app | Horizon Clock |
| --- | --- |
| Rings through a Windows notification, which can be switched off or hidden | Rings in a small window of its own, on top of your other windows, without taking over the keyboard |
| Brings its own alarm sounds | Plays the alarm sounds of the sound scheme you chose in Windows |
| May keep running in the background | Stays only while something still has to ring, and otherwise closes completely |
| Wants times typed one particular way | Understands 7:30, 730, 7:30 pm, 90s or 1 h 20 min |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**Moments, not countdowns.** The app never stores "12 minutes left". It stores the exact moment when something is due. A timer therefore stays right after the PC has slept or restarted, and a change to summer time can't move it.

**Honest about being late.** If an alarm was missed by more than ten minutes, because the PC was asleep for example, Clock tells you quietly instead of ringing at the wrong time.

**Good manners.** While a timer runs, the PC doesn't go to sleep by itself. When Windows shuts down, the app steps aside instead of blocking it.

**Tests that don't wait.** Every part that deals with time is told what time it is. So the full test takes about 20 seconds instead of hours, and it runs without a sound.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

An alarm can't wake a PC that is asleep or switched off. After a restart, alarms ring only once Clock has been opened, unless you switch on "Start with Windows". The app says so on its Alarms page.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] Automatic checks of alarms, timers and time zones, and a test that operates the real window
- [x] A real alarm, heard by a real person
- [ ] The alarm window on top of a full-screen game
- [ ] A PC that goes to sleep with an alarm set

<br>

[Previous: Calculator](calculator.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: PDF Reader](pdf-reader.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
