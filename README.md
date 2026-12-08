# smarter-tv-tcl

Turning a **TCL 55" Q77L (Google TV)** into an ad-free, private, voice-driven home screen and alarm clock, with a Claude session at home as the brain.

> Status: **planning**. Nothing has been changed on the TV yet.

## Goals

1. **No ads or suggestions** on the home screen.
2. **Stop telemetry** to TCL, Samba TV and ad networks.
3. **Alarm clock**: screen off until the alarm fires, then show the time and today's schedule.
4. **Voice handoff**: press the remote's mic button and talk to the home Claude session (grocery lists, tasks, etc.).

All changes must be reversible: no root, no flashing, apps disabled per user, never deleted.

## Architecture

```
 ┌──────────── TV (Google TV) ─────────────┐        ┌──── Home machine (always on) ────┐
 │ Clean launcher (ad-free home)           │        │ Claude session (Agent SDK / CC)  │
 │ Alarm + schedule screen                 │◄──────►│ Whisper (local speech-to-text)   │
 │ Voice client (mic button remapped)      │  LAN   │ Scheduler: wakes TV at alarm time│
 └─────────────────────────────────────────┘        │ ADB over Wi-Fi to the TV         │
                                                    └──────────────────────────────────┘
                 DNS ─► NextDNS with smart-TV blocklist
```

Claude does **not** run on the TV. The TV has ~2–3 GB RAM, sleeps, and is the device we are trying to keep quiet. It is a thin client; the home machine does the thinking.

## Phase 1: Debloat (ADB over Wi-Fi, no root)

Setup on the TV:
1. Settings → System → About → press **Build** 7 times.
2. Settings → System → Developer options → **USB debugging** on.
3. Same Wi-Fi as the computer; accept "Allow debugging?" with "Always allow".

On the computer:
```sh
brew install android-platform-tools
adb connect <tv-ip>:5555
adb shell pm list packages > baseline-packages.txt   # snapshot before any change
adb shell pm disable-user --user 0 <package>         # undo: pm enable <package>
```

Candidate packages (verify each exists on this firmware first):

| Category | Packages |
|---|---|
| TCL ads / promos | `com.tcl.ttvs`, `com.tcl.interactive`, `com.tcl.waterfall.overseas`, `com.tcl.partnercustomizer`, `com.tcl.messagebox`, `com.tcl.exhibit`, `com.tcl.tv.tclhome_passive` |
| Telemetry / ACR | `tv.samba.ssm.ui` (Samba TV), `com.tcl.logkit`, `com.tcl.usercenter`, `com.tcl.guard`, `com.google.android.feedback` |
| Unused | `com.tcl.channelplus`, `com.tcl.esticker`, `com.google.android.videos`, `com.google.android.play.games`, preinstalled streaming apps not used |

**Never disable:** remote pairing / Bluetooth, HDMI / input services, Play Store, Chromecast, system update, and the stock launcher (`com.google.android.apps.tv.launcherx`) **until** a replacement launcher is installed and set as Home. Disabling it first gives a black screen.

Also in Settings → Privacy: turn off Viewing Information Services / Samba TV, delete the advertising ID, turn off usage & diagnostics.

## Phase 2: Block telemetry at DNS

The home router can't block domains, so:
- Create a free **NextDNS** profile, add [staasu/Smart-TV-Blocklist](https://github.com/staasu/Smart-TV-Blocklist) plus an ads/trackers list.
- Set it as Private DNS on the TV (Settings → Network) or on the router.
- Watch NextDNS logs for a week and block remaining TCL/Samba domains that show up.

## Phase 3: Clean launcher

Install an ad-free launcher (FLauncher or Projectivy to start; later a custom one with the alarm and voice built in, like [tv-vibehack](https://github.com/Gathin23/tv-vibehack)), set it as Home, *then* disable the stock launcher.

## Phase 4: Alarm clock

- **Primary:** TV in standby with **Network standby** on. At alarm time, the home machine runs `adb shell input keyevent KEYCODE_WAKEUP` and launches the alarm activity (clock, sound, today's schedule). Dismiss/snooze with the remote.
- **Fallback** (if the TV drops off Wi-Fi in deep standby): keep the TV on with TCL's screen-off mode; the alarm turns the screen back on. Uses a bit more power.
- **Schedule:** the alarm screen reads the calendar through a private calendar feed link (Google or iCloud).
- Alarm time: fixed, or relative to the first calendar event (TBD).

## Phase 5: Voice to Claude

- Remap the remote's Assistant/mic button to the voice client app (Button Mapper or our own accessibility service).
- The app records audio and sends it to the home machine over the LAN.
- The home machine transcribes it **locally with Whisper** (Android's built-in speech-to-text would send audio to Google), passes the text to the Claude session, and returns the reply to show and speak on the TV.
- The Claude session owns the tools: grocery list, tasks, calendar, etc.

## Open questions

- [ ] Confirm the TV says "Google TV" in Settings → System → About (assumed from the sibling 55Q77K).
- [ ] Where does the home Claude session run, and how is it reached today?
- [ ] Google or iCloud calendar?
- [ ] Alarm time: fixed or based on the calendar?
- [ ] Does the TV stay reachable over Wi-Fi in standby? (decides Phase 4 primary vs fallback)

## Risks

- Disabling the wrong package can break input, remote or boot to a black screen. Always snapshot first and change one package at a time.
- Firmware updates may re-enable apps; re-run the debloat script after updates.
- A factory reset restores everything.

## Prior art

- [iamshalabh/Android_TV_Debloater](https://github.com/iamshalabh/Android_TV_Debloater): TCL Google TV debloat + custom launcher
- [livvaa/TCL-Google-TV-Debloat-Optimizer](https://github.com/Livvaa/TCL-Google-TV-Debloat-Optimizer): TCL package list (use the list, not the remote one-liner)
- [lukasa1993/tcl-tv-toolkit](https://github.com/lukasa1993/tcl-tv-toolkit): TCL rooting + privacy (risky, not planned here)
- [prototux/TCL-TV-reverse-engineering](https://github.com/prototux/TCL-TV-reverse-engineering): TCL firmware reverse engineering
- [staasu/Smart-TV-Blocklist](https://github.com/staasu/Smart-TV-Blocklist): DNS blocklist
- [MajiaTools/clean-your-tv](https://github.com/MajiaTools/clean-your-tv): directory of TV debloat tools
- Coverage: [TweakTown](https://www.tweaktown.com/news/114177/tcl-google-tv-owner-hands-the-remote-to-claude-code-and-the-ads-dont-survive/index.html), [Android Authority](https://www.androidauthority.com/android-tv-vibe-hacking-remove-ads-bloatware-3725338/), [It's FOSS](https://itsfoss.com/news/debloat-smart-tv/)
