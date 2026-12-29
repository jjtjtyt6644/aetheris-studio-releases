<p align="center"><img src="logo.svg" width="96" alt=""></p>
<h1 align="center">Aetheris Studio</h1>
<p align="center">Make sourced, captioned Shorts and quizzes on your own Windows computer.</p>

![The Footage step of Aetheris Studio](screenshot.png)

## Download

1. Get **Aetheris-Studio-Setup** from the [latest release](../../releases/latest).
2. Open it, pick a folder and press **Install**. It needs no administrator rights.
3. Windows may show "Windows protected your PC", because the installer is not signed. Choose **More info**, then **Run anyway**. To check your download first, compare it with the `.sha256` file next to it.

You need 64-bit Windows 10 or 11 and about 1 GB of space, or 1.5 GB with Reels.

## What it does

- Finds real facts for an idea, each with its source, and writes the script.
- Matches clips to every line, or plays one looping world under the whole video.
- Writes and draws quizzes: 17 kinds, from flags, riddles and odd colour out to any topic you type.
- Explains a free GitHub tool or any topic in a 30 to 45 second Reel, with three thumbnails to choose from.
- Adds the voice, captions and music, then posts or schedules through your own Rizamo account.

Every quiz except the ones about your own topic works straight away. Facts, scripts, Reels and topic quizzes need a free Groq key, which you add in Settings.

Reels also need three free tools: Node.js, Remotion and Chrome Headless Shell. The Reels page shows the size and source of each, and downloads them when you press the button.

## Your files

Videos, drafts and keys stay on your computer, in `%LOCALAPPDATA%\Aetheris Studio\data`. Aetheris contacts only the services it needs for what you ask: the voice service, the ones you add keys for, the pages it reads facts from, the makers of the three Reels tools when you download them, and GitHub for updates and Reels.

## Updates

Aetheris looks for new versions here, downloads them in the background, and checks them before installing. You can turn that off in Settings.

To remove it, use Installed apps in Windows. Your videos and settings stay unless you tick the box to delete them.

This repo holds downloads only, no source code. Licences for everything included are in `THIRD-PARTY-NOTICES.txt` in the install folder.
