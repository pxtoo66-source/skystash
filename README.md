# SkyStash

A desktop cloud drive for Windows that keeps your files in your own Telegram account, in a private channel only you can see.

## Download

**[Download SkyStash for Windows](https://github.com/pxtoo66-source/skystash/releases/latest/download/SkyStash-Setup.exe)**

Run `SkyStash-Setup.exe` once it has downloaded. After that the app keeps itself up to date: when a new version is out it downloads it, shows a progress bar, and reopens on its own.

## "Windows protected your PC"

The first time you run the installer, Windows may show a blue box that says **Windows protected your PC** and **Unknown publisher**.

This appears because SkyStash is a small independent app and its installer is not signed with a paid code-signing certificate. It does not mean Windows found anything wrong with the file.

To continue:

- Click **More info**.
- Click **Run anyway**.

Your browser may also ask whether to keep the file. Choose **Keep**.

Only do this for an installer you downloaded from this page.

## What it does

- Stores files and folders in a private Telegram channel that belongs to you.
- Locks the app behind a password you choose.
- Handles big files by splitting them into pieces and joining them again on download.
- Continues an interrupted upload from where it stopped.
- Optional: encrypts files on your computer before they are uploaded, with a passphrase only you know. If you forget that passphrase, those files cannot be recovered.

## About this repository

This repository only hosts the installers and a small settings file the app reads at startup. SkyStash is an independent app and is not made or endorsed by Telegram.
