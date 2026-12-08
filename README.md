# smarter-tv-tcl

Turning a **TCL 55" Q77L (Google TV)** into an ad-free, private, voice-driven home screen and alarm clock, with a Claude session at home as the brain.

> Status: **planning**. Nothing has been changed on the TV yet.

## Goals

1. **No ads or suggestions** on the home screen.
2. **Stop telemetry** to TCL, Samba TV and ad networks.
3. **Alarm clock**: screen off until the alarm fires, then show the time and today's schedule.
4. **Voice handoff**: press the remote's mic button and talk to Claude (grocery lists, tasks, etc.).
5. **Notion + calendar connected**: Claude reads and writes Notion (grocery list, tasks) and the calendar.
6. **Briefings**: tell me about upcoming meetings and new messages from my roommates.
7. **No second home device**: the TV is the only device at home. No always-on Mac, Pi or server.

All changes must be reversible: no root, no flashing, apps disabled per user, never deleted.

## Architecture

```
 ┌──────────────── TV (Google TV) ─────────────────┐            ┌──── Cloud APIs ─────┐
 │ Clean launcher (ad-free home)                   │   HTTPS    │ Claude API          │
 │ "Smarter TV" app:                               │───────────►│ Notion API          │
 │   • alarm (AlarmManager) + schedule screen      │            │ Google Calendar API │
 │   • voice: on-device speech-to-text → Claude    │            │ Roommate chat API   │
 │   • tool calls: Notion, Calendar, messages      │            └─────────────────────┘
 │   • briefings: meetings + roommate messages     │
 └─────────────────────────────────────────────────┘
                 DNS ─► NextDNS with smart-TV blocklist (allowlist the APIs above)
```

**The Claude session runs on the TV.** The app runs a foreground service that holds the session: conversation history, memory (a local notes file), the schedule, and the tool executors. It runs an agent loop against the Claude API: the model's thinking happens in Anthropic's cloud (no TV can run the model itself), but everything else, including every tool call to Notion, Calendar and messages, runs on the TV. No home server needed.

The TV is always plugged in, so the service stays alive 24/7 with a partial wake lock while the screen is off.

Option for later: Claude Code itself in Termux on the TV, as a second, more general session. Not the default, because 2–3 GB RAM is tight and the built-in session already covers the goals.

Speech-to-text uses Android's **on-device** recognizer (`SpeechRecognizer.createOnDeviceSpeechRecognizer`, Android 13+), so raw audio doesn't leave the TV; only the text goes to Claude.

Secrets (Claude API key, Notion integration token, Calendar OAuth token) are stored in the app's private storage (Android Keystore), never in this repo. Use a Claude API key with a monthly spend limit.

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

The TV is always plugged in, so the system stays running with only the picture off:

- **Plan A (default):** screen off, system on (TCL's screen-off mode / `KEYCODE_SLEEP` to picture-off where supported). The session service keeps running, so the alarm, briefings and message checks all work at night. The panel backlight is the main power draw, so this costs only a few watts.
- At alarm time `AlarmManager.setAlarmClock()` fires, the app turns the screen on and shows the alarm screen (clock, sound, today's schedule, briefing).
- **Plan B** (if this firmware kills background apps when the picture is off): fall back to full standby and test whether `setAlarmClock()` still wakes it.
- Alarm time: fixed, or relative to the first calendar event (TBD).
- Dismiss/snooze with the remote.

## Phase 5: Voice to Claude

- Remap the remote's Assistant/mic button to the app (Button Mapper or the app's own accessibility service).
- On-device speech-to-text → text to the Claude API with tools → reply shown on screen and spoken with Android text-to-speech.
- Example: "add eggs and oat milk to the grocery list" → Claude calls `notion_append_to_list`.

## Phase 6: Connections (tools Claude can call)

| Tool | Service | Access |
|---|---|---|
| `calendar_list_events`, `calendar_create_event` | Google Calendar API | OAuth (device-code flow, sign-in done once on the phone) |
| `notion_query`, `notion_append_to_list`, `notion_create_page` | Notion API | Internal integration token, shared only with the grocery/tasks pages |
| `roommate_messages_unread`, `roommate_send` | TBD: depends on the app the roommates use | see open questions |

Notes on roommate messages: WhatsApp and iMessage have no personal API, so they can't be read from the TV without a second device. Slack, Discord, Telegram (bot in a group chat) and Google Chat all work. A shared Notion page ("House board") also works with no extra app.

## Phase 7: Briefings

- **Morning** (on alarm): today's meetings, first meeting time and link, unread roommate messages, grocery list length.
- **Before meetings:** a screen banner 10 minutes before each meeting, shown even while something is playing (overlay permission).
- **New roommate message:** the app polls every few minutes while the TV is on and shows a banner; silent while the screen is off, summarized on the next wake.

## Open questions

- [ ] Confirm the TV says "Google TV" in Settings → System → About (assumed from the sibling 55Q77K).
- [ ] Which app do the roommates message on? (WhatsApp/iMessage can't be read without a second device)
- [ ] Google or iCloud calendar? (iCloud is read-only via a private feed link)
- [ ] Which Notion pages: grocery list, tasks, anything else?
- [ ] Alarm time: fixed or based on the calendar?
- [ ] Does the session service survive overnight with the picture off? (decides Phase 4 plan A vs B)

## Risks

- Disabling the wrong package can break input, remote or boot to a black screen. Always snapshot first and change one package at a time.
- Firmware updates may re-enable apps; re-run the debloat script after updates.
- A factory reset restores everything (and wipes the app's tokens).
- The TV holds the Claude key and Notion/Calendar tokens: scope them narrowly, set a spend limit, revoke if the TV is sold or reset.
- The Claude, Notion and Calendar domains must stay allowed in NextDNS.

## Prior art

- [iamshalabh/Android_TV_Debloater](https://github.com/iamshalabh/Android_TV_Debloater): TCL Google TV debloat + custom launcher
- [livvaa/TCL-Google-TV-Debloat-Optimizer](https://github.com/Livvaa/TCL-Google-TV-Debloat-Optimizer): TCL package list (use the list, not the remote one-liner)
- [lukasa1993/tcl-tv-toolkit](https://github.com/lukasa1993/tcl-tv-toolkit): TCL rooting + privacy (risky, not planned here)
- [prototux/TCL-TV-reverse-engineering](https://github.com/prototux/TCL-TV-reverse-engineering): TCL firmware reverse engineering
- [staasu/Smart-TV-Blocklist](https://github.com/staasu/Smart-TV-Blocklist): DNS blocklist
- [MajiaTools/clean-your-tv](https://github.com/MajiaTools/clean-your-tv): directory of TV debloat tools
- Coverage: [TweakTown](https://www.tweaktown.com/news/114177/tcl-google-tv-owner-hands-the-remote-to-claude-code-and-the-ads-dont-survive/index.html), [Android Authority](https://www.androidauthority.com/android-tv-vibe-hacking-remove-ads-bloatware-3725338/), [It's FOSS](https://itsfoss.com/news/debloat-smart-tv/)
