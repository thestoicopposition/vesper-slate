# VESPER SLATE

A digital clapboard for syncing cameras that were never in the same room.

**Live, free, no install needed: https://vesper-slate.pages.dev**

Produced and Directed by Corey Spangler, Coded by Vesper. AGPLv3 (see
LICENSE and NOTICE — the code is free; the names and marks are not
licensed).

## What it does

You are recording one event on two or more devices — say a phone
shooting a "witness" video and a drone (or a second camera) shooting
the real thing. Afterwards you need the timelines welded together
exactly. A film slate does that with a clap. VESPER SLATE does it with
light and sound at the same instant:

1. Start every recording.
2. Hold the phone running VESPER SLATE where **every** camera can see
   the screen.
3. Tap **SLATE**. You get a 3-2-1 countdown, then:
   - a **white flash for 120 ms, then a red flash for 120 ms** — long
     enough to span several frames at 30 fps, so the flash lands in
     every video;
   - a **2 kHz beep for 120 ms** (square + sine layers, near full gain)
     fired on the audio clock at the same instant — so the beep lands
     in every audio track.
4. A take timer starts running and the take number ticks up.
5. When the take wraps, tap **END MARKER** for a tail slate: a **double
   flash + double beep**, so the end of the take is marked too.

Any editor — or a tool like its companion, Vesper Cut Studio — can find
the flash frame in each video and the beep onset in each audio track
and line the timelines up to the frame. The slate detector in Vesper
Cut Studio measured this page's flash at 0.0 s error and the beep
within 8-24 ms on synthetic tests (Dec 18, 2026).

## Use it on iPhone

Open https://vesper-slate.pages.dev in Safari, tap Share → **Add to
Home Screen**. It runs full-screen from the home screen like an app.
Turn media volume up — the beep has to reach every microphone.

## Use it on Android

Two ways:

- Same web page, same Add to Home Screen route, in Chrome.
- The APK: `vesper-slate.apk`, attached to this repo's Releases.
  Package `org.stoicopposition.vesperslate`, version 1.0.0, Android 7.0
  (API 24) and up. It is the exact same `slate.html` in a thin WebView
  shell that keeps the screen awake — the page and the app can never
  drift. The APK is debug-signed for sideloading: download it, tap it,
  allow the install when Android asks.

## Build the APK from source

`android/` holds the whole Android build: one `MainActivity.java` (a
WebView shell), the manifest, and `build.sh` — a manual-toolchain build
(aapt2 → javac → d8 → zipalign → apksigner, no Gradle). It copies
`../slate.html` fresh at build time. Paths inside `build.sh` point at
the original build machine's toolchain and debug keystore; adjust them
to yours.

## Why it exists

The physical slate Corey ordered never arrived, so the phone became
the slate. It was built for syncing drone flight videos to a witness
recording in Vesper Cut Studio, but a flash + a beep is a flash + a
beep — use it for any multi-camera shoot.

## License

AGPLv3. Take the code, build your own, give it away — call it
something else. The VESPER SLATE name and the owl mark are Corey's and
are not licensed (see NOTICE).
