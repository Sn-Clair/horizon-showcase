<p>
<img src="../assets/art/app-clock.svg" alt="Clock: Alarms that make themselves heard" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.4.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

A clock, alarms, timers and a stopwatch in one window. Each timer is a small planet on its way around the sun.

<a href="../assets/screens/clock.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/clock-light.webp"><img src="../assets/screens/clock.webp" alt="The Clock window" width="100%"></picture></a>

The light on a planet's path is the time that is left. On the clock page, the planets are the hands.

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical clock app | Horizon Clock |
| --- | --- |
| Rings through a Windows notification, which can be switched off or hidden | Rings in a small window of its own, on top of your other windows, without taking over the keyboard |
| Brings its own alarm sounds | Plays the alarm sounds of the sound scheme you chose in Windows |
| May keep running in the background | Stays only while something still has to ring, and otherwise closes completely |
| Wants times typed one particular way | Understands 7:30, 730, 7:30 pm, 90s or 1 h 20 min |

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>Moments, not countdowns</b><br><br>The app never stores "12 minutes left". It stores the exact moment when something is due. A timer therefore stays right after the PC has slept or restarted, and a change to summer time can't move it.</td>
    <td width="50%" valign="top"><b>Honest about being late</b><br><br>If an alarm was missed by more than ten minutes, because the PC was asleep for example, Clock tells you quietly instead of ringing at the wrong time.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Good manners</b><br><br>While a timer runs, the PC doesn't go to sleep by itself. When Windows shuts down, the app steps aside instead of blocking it.</td>
    <td width="50%" valign="top"><b>Tests that don't wait</b><br><br>Every part that deals with time is told what time it is. So the full test takes about 20 seconds instead of hours, and it runs without a sound.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

An alarm can't wake a PC that is asleep or switched off. After a restart, alarms ring only once Clock has been opened, unless you switch on "Start with Windows". The app says so on its Alarms page.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] Automatic checks of alarms, timers and time zones, and a test that operates the real window
- [x] A real alarm, heard by a real person

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] The alarm window on top of a full-screen game
- [ ] A PC that goes to sleep with an alarm set

    </td>
  </tr>
</table>

<br>

<p>
<a href="calculator.md"><img src="../assets/art/previous-calculator.svg" alt="Previous: Calculator" width="49%"></a>&nbsp;<a href="pdf-reader.md"><img src="../assets/art/next-pdf-reader.svg" alt="Next: PDF Reader" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
