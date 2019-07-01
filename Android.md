# Android builds

As of https://github.com/OpenRCT2/OpenRCT2/pull/5611, OpenRCT2 has Android builds.

It should be noted that it has happened in the past that Android Builds broke for an extended period. If you want to keep them working, test new builds often, so breaking changes can be tracked down faster!

Android builds use exactly the same code as our regular, "desktop" builds, only with different platform layer on top of that. It is likely at some point in time, Android support will become better (UI that you can tap with fingers, proper file picker, network-enabled builds, etc.), but it is low priority for the team. PRs are welcome.

As OpenRCT2 is just the engine, you need to manually place the data in expected places. See discussion here: https://www.reddit.com/r/rct/comments/6i595z/openrct2_now_has_android_support/dj3o6qi/ for details.

Roughly, the RCT2 assets go into `/storage/emulated/0/rct2` (that's where OpenRCT2 looks for it by default, you can change the path in `config.ini`), OpenRCT2's user data path (with `config.ini`) is `/storage/emulated/0/openrct2-user` and OpenRCT2's data path is `/storage/emulated/0/openrct2` (with `g2.dat`, `languages/`…)

You can launch it via your device's launcher, or with `am`, to pass in additional arguments, like `--verbose`:
```
> adb shell am start \
    -a android.intent.action.MAIN \
    -n website.openrct2.debug/website.openrct2.MainActivity \
    --esa commandLineArgs --verbose,--rct2-data-path="/sdcard/rct2"
```

Following `commandLineArgs`, is the comma-seperated list of arguments