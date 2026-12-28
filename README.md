# Listening EQ

An equaliser with a compressor and limiter that works on all the sound from your PC or phone, whichever app is playing. It's for listening to music, not for mixing it. If you don't want to set it up by hand, play a song and press Analyze. The app listens for 15 seconds and tunes itself to that song.

<img src="images/windows.png" alt="Listening EQ on Windows" width="620"> <img src="images/android.png" alt="Listening EQ on Android" width="190">

## Download

- Windows, 64-bit: [ListeningEQ-Windows.msi](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Windows.msi)
- Android 9 or newer: [ListeningEQ-Android.apk](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Android.apk)

You don't need a GitHub account. This is an early test version that has only run on a few devices, so some things may not work on yours. Turn your volume down before you switch it on for the first time.

## Windows

Something to know before you install: the setup turns off a Windows security check. Windows normally only loads audio plug-ins signed by Microsoft, and the one in this app isn't. With the check off (the setting is called `DisableProtectedAudioDG`), other unsigned audio plug-ins can load too, if a program with administrator rights installs them. You can turn the check back on by removing the app as described below. Don't install this on a work or school PC.

1. Open the `.msi` file.
2. If you see "Windows protected your PC", that's because Windows doesn't know the publisher. Click More info, then Run anyway.
3. Open Listening EQ, press Set up and approve the administrator prompt. Your sound will cut out for a moment.
4. Restart the PC if the app asks you to.

If Spotify sounds the same with the EQ on, turn off Exclusive mode in Spotify's playback settings. Exclusive mode skips the EQ in any app that uses it.

To uninstall, first open Settings in Listening EQ (the gear) and press Remove from Windows. That takes the plug-in out and restores the Windows settings, security check included. Then uninstall the app as usual. If you've already uninstalled it, look for "Listening EQ audio plug-in" in Installed apps and remove that too.

## Android

1. Open the `.apk` file on your phone.
2. Android will warn you about installing from an unknown source. Allow it for the browser or file app you're using. Play Protect may warn you as well.
3. Put some music on, open Settings in Listening EQ (the gear) and tap "Test: 10 seconds of phone-call sound". The music should sound like a phone call for ten seconds.

If the test changes nothing, close any other EQ app, set Phone sound to Per app in Settings, and restart playback in your music app.

The app asks for microphone permission when you use Analyze or the live display, because Android doesn't let an app see the playing sound without it. It doesn't record or keep anything, and the EQ itself works if you say no.

## Updating

Install the new version over the old one and your presets stay. On Windows, press Update if the app asks.

## Feedback

Send it to whoever gave you this link, or [open an issue](https://github.com/neilnebula/listening-eq/issues) if you have a GitHub account. Say which phone or Windows version you have and what you listen on.
