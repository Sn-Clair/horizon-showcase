<p>
<img src="../assets/art/app-calculator.svg" alt="Calculator: The answer, before you press equals" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 1.4.0 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

Type a calculation the way you would write it, and the answer appears as you go. Horizon leaves out Microsoft's Calculator, so this one had to earn its place.

<a href="../assets/screens/calculator.png"><picture><source media="(prefers-color-scheme: light)" srcset="../assets/screens/calculator-light.webp"><img src="../assets/screens/calculator.webp" alt="The Calculator window" width="100%"></picture></a>

Behind the keys, a field of dots rises like a curve. Sol sits on the highest point, naturally.

<br>

<h3 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h3>

| A typical basic calculator | Horizon Calculator |
| --- | --- |
| Shows one number at a time | Shows the whole calculation, with the answer updating underneath |
| Works out each step at once, so 2+3×4 can come out as 20 | Follows the rules of mathematics, so 2+3×4 is 14 |
| May round as it goes, so tiny errors can creep in | Calculates with 50 digits and shows 16, so 0.1+0.2 is exactly 0.3 |
| Often just says "Error" | Explains in plain words what's wrong, and only once you ask for the result |

<br>

<h3 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top"><b>A number type of its own</b><br><br>The number types built into .NET either stop at 28 digits or can't store 0.1 exactly. So the app has its own, with 50 digits. It also knows when a number has been rounded, which is why the square root of 2, squared, minus 2, gives a clean 0.</td>
    <td width="50%" valign="top"><b>Results with a memory</b><br><br>1÷3 shows as 0.3333333333333333, but the app remembers that it really means a third. Carry on calculating with it, and nothing is lost.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>Everyday percentages</b><br><br>200+10% is 220, as on a pocket calculator, while 200×10% is 20.</td>
    <td width="50%" valign="top"><b>A clean separation</b><br><br>The mathematics, the reading of what you type and the memory all work without a window, so they can be tested on their own.</td>
  </tr>
</table>

<br>

<h3 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h3>

It sticks to calculating: no graphs, and no unit or currency converter. The history and the memory are gone when you close it, because the app saves nothing. It doesn't use the internet either.

<br>

<h3 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h3>

<table>
  <tr>
    <td width="50%" valign="top">

**Done**

- [x] 260 automatic checks of the mathematics, and a test that operates the real window
- [x] The layout checked in pictures from 400×620 up to 5120×1440

    </td>
    <td width="50%" valign="top">

**Still to do**

- [ ] A real screen reader

    </td>
  </tr>
</table>

<br>

<p>
<a href="horizon-apps.md"><img src="../assets/art/previous-horizon-apps.svg" alt="Previous: Horizon Apps" width="49%"></a>&nbsp;<a href="clock.md"><img src="../assets/art/next-clock.svg" alt="Next: Clock" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
