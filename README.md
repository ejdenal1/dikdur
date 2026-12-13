# Dik Dur

[Türkçe](README.tr.md) · [Project page](https://ejdenal1.github.io/dikdur/) · [Download for Windows](https://github.com/ejdenal1/dikdur/releases/download/v1.0.0/DikDur-1.0.0-Setup.exe)

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-2C3A48)
![Latest release](https://img.shields.io/github/v/release/ejdenal1/dikdur?label=release&color=2C3A48)
![License: all rights reserved](https://img.shields.io/badge/license-all%20rights%20reserved-2C3A48)

Dik Dur is a posture coach for Windows 10/11. It watches how you sit through
your webcam and shows a short alert in the corner of your screen when you
slouch; while you sit tall, it shows nothing. It also reminds you to take a
break after long stretches of sitting.

![Dik Dur dashboard](docs/img/pano-en.png)

## Why it is different

Most posture apps nag. Dik Dur is built around one rule: **it must not break
your focus.**

- An alert appears only after 30 seconds of slouching, at most 4 times an
  hour, and never while you are away from the desk.
- Alerts never take the keyboard from the app you are typing in.
- Looking down at your desk or phone does not trigger neck alerts.
- Video never leaves your computer; it is not even saved on it.

## Download

**[Download for Windows](https://github.com/ejdenal1/dikdur/releases/download/v1.0.0/DikDur-1.0.0-Setup.exe)**
(Dik Dur 1.0.0, `DikDur-1.0.0-Setup.exe`, 86 MB). You need Windows 10 or 11
(64-bit) and a webcam.

1. Open the link on your Windows computer; the download starts at once.
2. If your browser holds the file because it isn't commonly downloaded, open
   the downloads list and choose to keep it.
3. Run the file. The installer is not code-signed yet, so Windows SmartScreen
   may say "Windows protected your PC". Choose **More info → Run anyway**. No
   admin rights are needed.

On Windows 11 with **Smart App Control** turned on, setup stops with "Error
4551: An Application Control policy has blocked this file." Smart App Control
does not allow unsigned apps, and the installer is not signed yet, so Dik Dur
can't be installed on those computers for now. Turning the setting off lowers
protection for the whole computer.

Every release, with its installer's SHA-256 checksum, is on the
[releases page](https://github.com/ejdenal1/dikdur/releases).

The first run asks for a calibration of about a minute and a half: half a
minute sitting tall while you work as usual, then three short steps (head
forward, leaning in, leaning sideways) that show your usual slouch. You can
skip the step of a movement you never make; that channel keeps a safe
default limit.

## What you see

- **Dashboard:** the window opens on today. It shows how much of your time
  you sat tall, a short coach line, the last seven days, how you compare with
  last week, your streak and the last eight weeks. It reads only the
  numbers in your local `logs/` files.
- **Corner alert:** a short message in a corner of the screen that fades by
  itself. Posture and break alerts have no buttons to answer.
- **Corner indicator (optional):** a small posture symbol at a corner of the
  screen, off by default. Turn it on in Settings and pick a corner. It hides
  while an app runs full screen or a presentation is on, and it never takes
  focus or catches clicks.

![The alert and the corner indicator on a desktop](docs/img/ekran-en.png)

![Corner indicator states](docs/img/gosterge-en.png)

![Calibration](docs/img/kalibrasyon-en.png)

## How it works

1. **Pose:** Google's MediaPipe Pose Landmarker finds face and shoulder points
   in each camera frame, on your computer. The frame is dropped right after.
2. **Five channels:** the points become five scale-free measures: neck
   shortening, head dropping forward, leaning toward the screen, shoulders
   rolling forward and leaning sideways.
3. **Score:** each channel is compared with its threshold; the largest ratio
   is the posture score. A channel measured in calibration gets its threshold
   from its own step (head dropping is measured in the head-forward step; the
   shoulder channel keeps a fixed threshold), and it can only be tighter than
   the default: an exaggerated movement does not loosen it. The one exception
   is your natural sway in the upright step; if it exceeds a channel's
   default, that channel's threshold follows the sway.
4. **Timing:** a short warm-up, a settling time when you come back to the
   desk, the 30-second rule and an hourly alert budget decide whether an
   alert is shown.

The rules were tuned by replaying recorded sessions against the code, so a
change can be compared before it reaches anyone's screen.

**Built with:** Python 3.13, MediaPipe, OpenCV, Tkinter with Pillow-drawn
interface, PyInstaller and Inno Setup. GitHub Actions runs the test suite and
builds, installs, self-tests and uninstalls the package on a clean Windows
machine for every release.

## Privacy

- **Video is never recorded or sent.** Frames are processed and dropped at once.
  The live camera preview is shown only in the calibration window; no frame
  is saved or sent.
- Your data stays on your computer (`%LOCALAPPDATA%\DikDur`): only numbers
  such as posture scores, durations and alerts.
- Dik Dur makes only two kinds of network request:
  1. **Update check:** once a day it asks GitHub whether a new version is out.
     GitHub sees your computer's IP address. You can turn this off in Settings
     ("Check for updates").
  2. **Optional calibration sharing:** it goes to a Google Form, and Google
     sees your computer's IP address. The switch in the calibration window
     starts off every time, and you don't have to turn it on: calibration works
     either way. While it is off, nothing is sent. You can also ask for
     your shared data to be deleted from the window.
- **What is sent when you turn the switch on:** the format version, the app version,
  the interface language, the calibration date (no time), a random install ID,
  your good-posture reference values and their variation, the deviations
  measured on the five channels in each guided step (head forward, leaning in,
  leaning sideways) and which steps you skipped (numbers only), reading counts,
  where each channel's limit comes from, and the camera frame size. No name,
  email, image, measurement log, file path or computer details.

## Not a medical device

Dik Dur is a habit tool. It does not diagnose, treat or prevent any condition.
If you have pain, talk to a health professional.

## Feedback

https://forms.gle/Zj39qvtafPZauZE57 (also the "Feedback" link at the bottom
of the window).

## License

Copyright (C) 2026 Deniz Yurd ([@ejdenal1](https://github.com/ejdenal1)).
All rights reserved.

Dik Dur is free to download and use, but it is not open source. This
repository is the app's showcase: documentation, screenshots and the
installers live here; the source code is private. Copying, modifying,
redistributing or selling the program needs written permission; see
[LICENSE](LICENSE) for the full terms. The pose model inside the app is
Google's MediaPipe Pose Landmarker, under the Apache License 2.0. The
third-party components and their licenses are listed in
`THIRD-PARTY-NOTICES.txt` next to the installed program.
