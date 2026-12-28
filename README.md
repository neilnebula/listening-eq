# Listening EQ

An equaliser, compressor and limiter for everything you hear on your PC or phone: Spotify, YouTube, games, all of it. Made for listening to music, not for producing it. Press **Analyze** while a song plays and it tunes itself to that song.

## Download

| | |
|---|---|
| **Windows** (64-bit) | [ListeningEQ-Windows.msi](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Windows.msi) |
| **Android** (9 or newer) | [ListeningEQ-Android.apk](https://github.com/neilnebula/listening-eq/releases/latest/download/ListeningEQ-Android.apk) |

These links always give you the [latest version](https://github.com/neilnebula/listening-eq/releases/latest). You don't need a GitHub account.

**This is an early test version.** It has been tried on very few devices, so expect rough edges. Turn the volume down before you first switch it on.

<img src="images/windows.png" alt="Listening EQ on Windows" width="620"> <img src="images/android.png" alt="Listening EQ on Android" width="190">

## Install on Windows

**Read this first.** To reach all the sound on your PC, Listening EQ adds an audio plug-in to Windows. The plug-in isn't signed by Microsoft, so setup **turns off Windows' signature check for audio plug-ins** (the `DisableProtectedAudioDG` setting). While it is off, Windows will also load other unsigned audio plug-ins if a program with administrator rights installs them. You can undo this at any time, see below. If this is a work or school PC, or you're not comfortable with that, please don't install it.

1. Download and open the `.msi` file.
2. Windows may say **Windows protected your PC**, because the app comes from a publisher it doesn't know. To continue, choose **More info**, then **Run anyway**.
3. Open Listening EQ and press **Set up**. Windows asks for administrator approval, and sound pauses for a moment.
4. If the app asks for a restart, restart the PC and open Listening EQ again.

**No effect in Spotify?** Turn off **Exclusive mode** in Spotify's playback settings. Apps that play in exclusive mode bypass the EQ.

### Remove it from Windows

1. In Listening EQ, open Settings (the gear) and press **Remove from Windows**. This removes the plug-in and puts the Windows settings back as they were, including the signature check.
2. Then uninstall Listening EQ under **Installed apps** in Windows.

Do the first step before the second. If you already uninstalled the app, remove the **Listening EQ audio plug-in** entry in Installed apps as well.

## Install on Android

1. Download the `.apk` file on your phone and open it.
2. Android warns about apps from an unknown source. To continue, allow your browser or file app to install it. Google Play Protect may show its own warning too.
3. Play some music, open Listening EQ, open Settings (the gear) and tap **Test: 10 seconds of phone-call sound**. If the music sounds like a phone call, it works on your phone.
4. If nothing changes, set **Phone sound** to **Per app** in Settings and restart playback in your music app. Close other EQ apps too, because only one can be in control.

The live display and Analyze ask for the **microphone permission**. Android only lets an app see the playing sound with that permission. Nothing is recorded or kept, and the EQ works without it.

To remove it, uninstall it like any other app.

## Updates

Download the new version and install it over the old one. Your presets stay. On Windows, press **Update** if the app then asks for it.

## Tell us what you hear

Tell the person who sent you this link, or [open an issue](https://github.com/neilnebula/listening-eq/issues) (this needs a GitHub account). Please mention your phone or Windows version and what you play sound through.
