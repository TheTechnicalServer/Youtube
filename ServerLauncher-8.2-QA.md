# ServerLauncher 8.2 · Delivery and verification

## Install

Use **ServerLauncher-8.2-release.apk** for testing on Android 10 or later. The package remains `com.example.adblocklauncher`, version code 18, min SDK 29, target SDK 35. The optimized release uses the same test signer as the supplied 8.1 build. No production signing key was provided. Install over the matching build to keep local data. If Android reports a conflicting signer, retain the installed app and its data. The source archive excludes the signing key.

## History

Open **History** in the browser for visits, **History** in Video for watched videos, or **Search history** from either menu. Pick **Filter by date**. The count and list change before any deletion. Review them, then choose **Delete matching visits** or **Delete matches** and confirm. Cancel keeps the entries. The **All time** view has a separate clear-all action.

| Choice | Entries selected |
|---|---|
| Today or Yesterday | The selected local calendar day |
| Last 7 days | Today and the previous six calendar days |
| Choose a day | One calendar day |
| Before a date | Only days earlier than the selected date |
| Custom date range | Both selected dates and the days between them |
| All time | All retained entries in this list, including undated entries |

**FIXED** Deleting a visit by URL could remove other visits to the same site. The browser now deletes the visits shown for confirmation and keeps adjacent visits on different days separate. Search and watch deletion protect newer activity added after the list was displayed. Date selection does not schedule automatic deletion. Previous deletions cannot be recovered by this update.

**FIXED** Search history now includes Google and YouTube result pages in the integrated browser, including supported in-page navigation. Queries have a provider, date and time. A tap repeats a search on its original site. The list supports individual deletion, pause and clear. Incognito searches are excluded. A repeated query on the same provider and repeat views of a video use the latest timestamp. Older saved video searches retain their YouTube attribution. The existing browser visit limit remains in place.

**Storage and authentication** The upgrade reuses the existing encrypted local files and Android Keystore. It reads the previous search format without a database reset. There is no new account database, token service or backend. The WebView manages site sessions. This history is local to ServerLauncher. Neither search recording nor deletion synchronizes a Google account or other apps.

## Playback and offline availability

**FIXED** The Android [MediaSession](https://developer.android.com/reference/android/media/session/MediaSession) follows the active WebView across foreground, background and corner playback. Volume uses Android's media stream. Play, pause, headset toggle, seek and stop address the active player. Explicit pauses are respected by recovery scripts. Disconnecting the audio route pauses playback. Pausing releases the CPU wake lock. The session can remain available while paused for up to ten minutes if the process stays alive. Stop releases the service and session. No additional Bluetooth permissions were added.

Enable **Play in background** and start a video with audio. Android controls which actions appear on the device. Live site playback can be restricted by the provider, WebView or battery policy.

**Video tools → Offline download with YouTube → Use this page** activates a visible provider Download control when offered. **Open YouTube** hands the video to the official app or system chooser. **YouTube downloads** opens the provider library. The flow does not export an MP4, copy account credentials or grant an entitlement. Availability depends on the video, region, account and applicable membership rules. See [YouTube's Android offline viewing guide](https://support.google.com/youtube/answer/6141269?hl=en).

## Verification

Tests used a dedicated Android API 37 emulator, local test pages, a real WebM clip with audio and simulated Android input. The results cover the listed paths only.

| Status | Check | Observed result |
|---|---|---|
| PASS | Gradle debug, optimized release and lint | Build completed in 5 min 44 s. Lint reported 0 errors and 50 warnings, including localization warnings. |
| PASS | APK verification and packaging | Both APKs verified with apksigner and zipalign. The 124-entry source ZIP matched the packaged files. |
| PASS | JVM calendar tests | Local day boundaries, India time, daylight saving changes, before, inclusive custom range, reversed range and missing dates. |
| PASS | Android history tests | Today, Yesterday, All time, cancel, earlier-day deletion, repeated URL across days, unknown dates, selected search deletion, older search records and newer plays retained. |
| PASS | Integrated browser search on test pages | Google and YouTube result patterns, in-page navigation, provider labels, suggestions, encrypted reload, pause, private mode, lookalike domains, repeat, individual deletion and clear followed by reload. |
| PASS | Offline menu on test page | Invoked the visible Download button. This verifies the handoff only. |
| PASS | Android playback instrumentation | Audio and video advanced with the screen off. A headset event paused playback for 32 seconds. Toggle resumed it. Repeated Play and Pause worked. Seek, volume actions, corner playback, unlock, simulated route disconnect and Stop behaved as expected. |
| PASS | Background disabled | Moving the task to the background paused playback and released controls. |
| PASS | Signed release installation and execution | Android reported version 8.2. Playback, Pause, Play and Stop reached the WebView. Stop removed the session. |
| PASS | Signed release under screen lock | Android selected ServerLauncher for media keys. While asleep with keyguard showing, playback advanced. Headset hook paused at 13.076 s and Play/Pause resumed at the same position. After waking to the lock screen, injected volume keys changed the media index from 5 to 4 to 5. Stop left no active app session. |
| PASS | Filtering regression tests | Five JavaScript filter tests and JVM DNS alias and TLS parser checks. |

**Test environment and measurements** The release used a loopback test page over adb reverse. Two emulator launches reported Android TotalTime of 9,217 ms and 7,747 ms. These were separate runs of 8.2. There is no comparable pre-upgrade baseline or measured speedup. Earlier runs encountered a disabled keyguard, slow System UI and a process startup timeout during emulator boot. Tests were retried after restarting the test device and enabling the swipe lock. An injected Home event did not reliably minimize the task, so the background-off test used Android's moveTaskToBack and verified actual minimization.

**NOT TESTED** Physical Bluetooth pairing and headset firmware, audible output on a phone, live Google sign-in, live YouTube or YouTube Music playback, successful account-authorized offline download and offline viewing, every calendar picker gesture, clean and upgrade installations across all supported OS versions, and full VPN, battery, performance and third-party website regression coverage. The local tests cannot guarantee ad-free playback or provider availability. No new server is required for the local changes.

## Changes and artifacts

The existing browser, launcher, VPN, download manager and video hub remain in the same application. Main changes are in `MainActivity.java`, `BrowserHistory.java`, `HistoryDates.java`, `VideoHome.java`, `VideoLibrary.java`, `MediaControls.java`, `PlaybackService.java`, `IncognitoPlaybackService.java`, `bg.js`, `youtube-media.js`, volume icons, `app/build.gradle` and `README.md`. Test changes include `HistoryDatesTest.java`, `VideoProbe.java`, `MediaProbe.java`, the test manifest and `audio-video.webm`.

| File | SHA-256 |
|---|---|
| ServerLauncher-8.2-release.apk | `4D7F573A23F3215B4A248DD05788D2255B5F55E6A52EC6443AE9C9A359F7ABAF` |
| ServerLauncher-8.2-debug.apk | `AC900749D9B4B1C7FDC6AE49670AECCAB42A7ABADE7B1CE62999B99A9E78F686` |
| ServerLauncher-8.2-source.zip | `2A6684D4CC592685E5E60503883BB9AD7F249433E6C84A1229E0FCE6D1E6788E` |

Release test certificate SHA-256 is `9f8f53e25b57e04f29b35a242b1113d753425d3a6e22e8c631a023e9e8324a35`.
