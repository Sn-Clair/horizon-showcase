<p>
<img src="../assets/art/app-clock.svg" alt="Clock: Alarms that make themselves heard" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.4.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

A clock, alarms, timers and a stopwatch in one window. Each timer is a small planet on its way around the sun.

<a href="../assets/screens/clock.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/clock-light.webp"><img src="../assets/screens/clock.webp" alt="The Clock window" width="100%"></picture></a>

The light on a planet's path is the time that is left. On the clock page, the planets are the hands.


<h2 id="differs">How it differs</h2>

- **Rings in a small window of its own, on top of your other windows, without taking over the keyboard**
  Compared with: Rings through a Windows notification, which can be switched off or hidden.

- **Plays the alarm sounds of the sound scheme you chose in Windows**
  Compared with: Brings its own alarm sounds.

- **Stays only while something still has to ring, and otherwise closes completely**
  Compared with: May keep running in the background.

- **Understands 7:30, 730, 7:30 pm, 90s or 1 h 20 min**
  Compared with: Wants times typed one particular way.


<h2 id="made">What went into it</h2>

**Moments, not countdowns**

The app never stores "12 minutes left". It stores the exact moment when something is due. A timer therefore stays right after the PC has slept or restarted, and a change to summer time can't move it.

**Honest about being late**

If an alarm was missed by more than ten minutes, because the PC was asleep for example, Clock tells you quietly instead of ringing at the wrong time.

**Good manners**

While a timer runs, the PC doesn't go to sleep by itself. When Windows shuts down, the app steps aside instead of blocking it.

**Tests that don't wait**

Every part that deals with time is told what time it is. So the full test takes about 20 seconds instead of hours, and it runs without a sound.


<h2 id="limits">What it doesn't do</h2>

An alarm can't wake a PC that is asleep or switched off. After a restart, alarms ring only once Clock has been opened, unless you switch on "Start with Windows". The app says so on its Alarms page.


<h2 id="testing">Testing</h2>

**Done**

- [x] Automatic checks of alarms, timers and time zones, and a test that operates the real window
- [x] A real alarm, heard by a real person

**Still to do**

- [ ] The alarm window on top of a full-screen game
- [ ] A PC that goes to sleep with an alarm set


<p>
<a href="calculator.md"><img src="../assets/art/previous-calculator.svg" alt="Previous: Calculator" width="49%"></a>&nbsp;<a href="pdf-reader.md"><img src="../assets/art/next-pdf-reader.svg" alt="Next: PDF Reader" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
