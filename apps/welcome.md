<p>
<img src="../assets/art/app-welcome.svg" alt="Welcome: Setup, led by a cat" width="100%">
</p>

<p align="center">
<a href="../README.md">Horizon OS</a> &nbsp;·&nbsp; <a href="../README.md#apps">All apps</a> &nbsp;·&nbsp; Version 3.2.1 &nbsp;·&nbsp; December 2026 &nbsp;·&nbsp; One file, for Windows 11
</p>

The first thing you see in a new Horizon. Sol sleeps on his own little planet until you wake him up, or pull the sun up with the mouse. Then a UFO collects him, and he flies ahead from one question to the next. On a Windows 11 you already use, Welcome can also move Horizon in, and out again.

<img src="../assets/screens/welcome-ufo.gif" alt="Sol wakes up on his little planet, a UFO picks him up, and he flies to the first question" width="100%">


**Ten short steps.** Whatever you pick happens right away, so you see it before you go on.

<img src="../assets/screens/welcome-step-1.webp" alt="Hello" width="100%">

**1. Hello.** Sol is asleep. Somebody should do something

<img src="../assets/screens/welcome-step-2.webp" alt="PC or laptop" width="100%">

**2. PC or laptop.** It decides how Horizon uses power

<img src="../assets/screens/welcome-step-3.webp" alt="Language" width="100%">

**3. Language.** The greeting changes with it

<img src="../assets/screens/welcome-step-4.webp" alt="Keyboard" width="100%">

**4. Keyboard.** With a box to try it. Sol types along

<img src="../assets/screens/welcome-step-5.webp" alt="Background" width="100%">

**5. Background.** Five views, shown on the whole screen

<img src="../assets/screens/welcome-step-6.webp" alt="Light or dark" width="100%">

**6. Light or dark.** Pull the sun up for day, or down for night

<img src="../assets/screens/welcome-step-7.webp" alt="Pointer" width="100%">

**7. Pointer.** Move the mouse, and see

<img src="../assets/screens/welcome-step-8.webp" alt="Sounds" width="100%">

**8. Sounds.** Click one to hear it

<img src="../assets/screens/welcome-step-9.webp" alt="Protection" width="100%">

**9. Protection.** BitLocker, VeraCrypt, both or neither

<img src="../assets/screens/welcome-step-10.webp" alt="Good morning" width="100%">

**10. Good morning.** All your choices, and a way back to each


<h2 id="differs">How it differs</h2>

- **Asks one question at a time, and every choice can be changed later**
  Compared with: Shows a page of switches.

- **Checks its own work at the end, names what's missing and offers to fix it**
  Compared with: Runs, and hopes for the best.

- **Records earlier settings for supported removal operations; current-version removal is still an open test**
  Compared with: Often has no way back.

- **Ends when you have given Sol a snack**
  Compared with: Ends with "Done".


<h2 id="made">What went into it</h2>

**A show, not a form**

The first version looked like a settings window. The second was a night that becomes morning. The third gave Sol a planet and a UFO, and made the sun something you can grab. For a while Sol had a different face, too. We don't talk about the nose.

**Moving in without reinstalling**

You choose what gets unpacked: privacy, performance, fewer preinstalled apps, or the Horizon look. Your files and programs stay where they are.

**Serious where it matters**

Sol explains BitLocker and VeraCrypt with animations, but the warnings about lost keys and passwords are in plain words. Windows and VeraCrypt do the locking. Welcome never sees a key or a password.

**A button that was too poetic**

Removing Horizon was once called "Send the horizon home". It was mistaken for the way to bring Horizon in. Now it says "Remove Horizon from this PC".

**A background that came back wrong**

One laptop protects its screen by quietly replacing the wallpaper with shifted copies. Remembering where the picture was stored wasn't enough, so Welcome now keeps a copy of the picture itself.


<h2 id="limits">What it doesn't do</h2>

Removing Horizon restores the settings and the look, but apps that were removed don't come back by themselves. Most can be installed again from the Microsoft Store. A large Windows update can bring parts of the old look back, and Welcome can then put Horizon's in place again.


<h2 id="testing">Testing</h2>

**Done**

- [x] Moved in and out twice in a virtual machine. Of 1,908 things compared, only Horizon's own logs and the removed Edge were different afterwards
- [x] Moved into a real laptop, in about two minutes and without errors, using an earlier version
- [x] Every step of version 3 on Windows machines in the cloud, including 4K and very wide pictures

**Still to do**

- [ ] Version 3 on a real screen, and a real hand on the sun
- [ ] Removal from a real PC with the current version
- [ ] PCs with several users


<p>
<a href="iso-mount.md"><img src="../assets/art/previous-iso-mount.svg" alt="Previous: ISO Mount" width="49%"></a>&nbsp;<a href="horizon-apps.md"><img src="../assets/art/next-horizon-apps.svg" alt="Next: Horizon Apps" width="49%"></a>
</p>

<p align="center"><sub>Part of Horizon OS, a private, personal project. The app isn't offered for download and isn't digitally signed. Product names belong to their owners.</sub></p>
