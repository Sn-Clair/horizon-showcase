<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/app-calculator-dark.svg">
  <img src="../assets/art/app-calculator-light.svg" alt="Calculator: The answer, before you press equals" width="100%">
</picture>
</p>

[Horizon OS](../README.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; Version 1.0.3, December 2026

Type a calculation the way you would write it, and the answer appears as you go. Horizon leaves out Microsoft's Calculator, so this one had to earn its place.

<a href="../assets/screens/calculator.png"><img src="../assets/screens/calculator-panel.webp" alt="The Calculator window" width="100%"></a>

<br>

<h2 id="differs"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-differs-dark.svg"><img src="../assets/art/title-differs-light.svg" alt="How it differs"></picture></h2>

| A typical basic calculator | Horizon Calculator |
| --- | --- |
| Shows one number at a time | Shows the whole calculation, with the answer updating underneath |
| Works out each step at once, so 2+3×4 can come out as 20 | Follows the rules of mathematics, so 2+3×4 is 14 |
| May round as it goes, so tiny errors can creep in | Calculates with 50 digits and shows 16, so 0.1+0.2 is exactly 0.3 |
| Often just says "Error" | Explains in plain words what's wrong, and only once you ask for the result |

<br>

<h2 id="made"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-made-dark.svg"><img src="../assets/art/title-made-light.svg" alt="What went into it"></picture></h2>

**A number type of its own.** The number types built into .NET either stop at 28 digits or can't store 0.1 exactly. So the app has its own, with 50 digits. It also knows when a number has been rounded, which is why the square root of 2, squared, minus 2, gives a clean 0.

**Results with a memory.** 1÷3 shows as 0.3333333333333333, but the app remembers that it really means a third. Carry on calculating with it, and nothing is lost.

**Everyday percentages.** 200+10% is 220, as on a pocket calculator, while 200×10% is 20.

**A clean separation.** The mathematics, the reading of what you type and the memory all work without a window, so they can be tested on their own.

<br>

<h2 id="limits"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-limits-dark.svg"><img src="../assets/art/title-limits-light.svg" alt="What it doesn't do"></picture></h2>

It sticks to calculating: no graphs, and no unit or currency converter. The history and the memory are gone when you close it, because the app saves nothing. It doesn't use the internet either.

<br>

<h2 id="testing"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/art/title-testing-dark.svg"><img src="../assets/art/title-testing-light.svg" alt="Testing"></picture></h2>

- [x] 260 automatic checks of the mathematics, and a test that operates the real window
- [x] The layout checked in pictures from 400×620 up to 5120×1440
- [ ] A real screen reader

<br>

[Previous: Horizon Apps](horizon-apps.md) &nbsp;·&nbsp; [All apps](../README.md#apps) &nbsp;·&nbsp; [Next: Clock](clock.md)

Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/art/goodnight-dark.svg">
  <img src="../assets/art/goodnight-light.svg" alt="Sol asleep on the horizon as the sun goes down" width="100%">
</picture>
</p>
