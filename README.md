# Listening EQ

Put on a song you know well, press Analyze, and leave it playing for fifteen seconds. Listening EQ hears how much bass, voice and treble the recording has, compares that with how released music is usually balanced, and adjusts the sound to suit the song and the taste you described when you first opened the app. If you would sooner do it by hand, the whole equaliser is there to play with, along with a compressor that evens out loud and quiet passages and a limiter that catches the peaks. It works on the sound of the whole PC or phone, so Spotify, YouTube and a film all pass through it.

<img src="images/windows.png" alt="Listening EQ on Windows after tuning itself to a song" width="620"> <img src="images/android.png" alt="Listening EQ on Android while it listens to a song" width="190">

## Download the latest version for Windows or Android

| Your device | File |
|---|---|
| Windows, 64-bit | [ListeningEQ-Windows.msi](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Windows.msi) |
| Android 9 or newer | [ListeningEQ-Android.apk](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Android.apk) |

*Both files are free to download without a GitHub account.*

This is an early test version that has run on only a handful of devices, and yours may well be the first of its kind to try it. Turn the volume down before you switch the app on for the first time, then bring it back up once you can hear that everything is behaving.

## What the Windows setup changes on your PC

Windows is particular about what it lets near its sound system, and by default it only loads audio plug-ins that Microsoft has signed. Listening EQ needs a plug-in there to reach the sound of every app, and ours has no such signature, so the setup turns that check off (the setting is called `DisableProtectedAudioDG`). It works a little like leaving a door unlocked: while the check is off, other unsigned audio plug-ins can load as well, if a program with administrator rights installs them. Removing the app in the way described below turns the check back on. If the PC belongs to your work or school, please don't install Listening EQ on it.

> **Before you install:** the setup needs administrator approval and turns off Windows' signature check for audio plug-ins until you press Remove from Windows.

## How to install Listening EQ on Windows

1. Download the `.msi` file and open it.
2. Windows will probably say "Windows protected your PC", which it does when it doesn't recognise the publisher of an app. If you are happy to go on, click More info and then Run anyway.
3. Open Listening EQ, press Set up and approve the administrator prompt. The sound will drop out for a moment while Windows takes in the plug-in.
4. If the app asks for a restart, restart the PC and open Listening EQ again.

If Spotify sounds the same whether the EQ is on or off, look for Exclusive mode in its playback settings and turn it off, because an app playing in that mode sends its sound past the EQ.

## How to remove it and turn the Windows check back on

Open Settings in Listening EQ (the gear) and press Remove from Windows, which takes the plug-in out and puts the Windows settings back as they were, signature check included. After that you can uninstall the app like any other. The order matters, because uninstalling the app first can leave the plug-in behind; if that has already happened, find "Listening EQ audio plug-in" in Installed apps and remove it there.

## How to install Listening EQ on Android and test it

1. Download the `.apk` file on your phone and open it.
2. Android will warn you that the app comes from an unknown source, and Play Protect may add a warning of its own. To go on, allow installs from the browser or file app you are using.
3. Play some music, open Settings in Listening EQ (the gear) and tap "Test: 10 seconds of phone-call sound".

For those ten seconds your music should sound as if someone were playing it to you down a telephone, which is unpleasant but proves that the app can reach the sound on your phone. If nothing changes, close any other EQ app, since only one can be in control at a time, then set Phone sound to Per app in Settings and restart playback in your music app.

## Why the Android app asks for the microphone

Android files the sound your phone is playing under the same permission as the microphone, so an app that wants to see the music has to ask for both. Listening EQ uses it for Analyze and for the live display, and it doesn't record or keep anything. If you say no, the EQ itself still works.

## Updates keep your presets

Install a new version over the old one and your presets stay where they are. On Windows the app may then ask to update its plug-in as well, in which case press Update and expect the sound to pause briefly.

## Tell us how it sounds on your device

Send your impressions to whoever gave you this link, or [open an issue on GitHub](https://github.com/neilnebula/listening-eq/issues) if you have an account. It helps a great deal to know which phone or version of Windows you have, and what you were listening through.
