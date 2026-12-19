# x86_64 System WebView build

This fork adds an x86_64 build of the System WebView, as a drop-in `com.android.webview`, on top of the arm64 port in this project. It targets x86_64 Android: Windows Subsystem for Android (WSA), the Android emulator, and other x86 Android images. Everything in the upstream README still applies; only the deltas are listed here.

Prebuilt APK: see this fork's [Releases](../../releases).

## What changed

1. Target CPU x86_64 instead of arm64.
2. Package name `com.android.webview` instead of `org.cromite.webview`, so it drops into the system WebView slot directly on ROMs that do not pin the WebView signature (WSA is one). No LSPosed or AnyWebView needed there. On a stock Android ROM the platform-signed WebView owns that name, so there you still want the upstream arm64 build with AnyWebView.

## Build

Follow the upstream README through step 3 (the Docker image chain). The pins are unchanged: Tenshi18/cromite branch `webview158`, build/RELEASE 158.0.8127.92. In step 4, generate for x64 and com.android.webview:

```sh
gn gen --fail-on-unused-args --args="target_os=\"android\" target_cpu=\"x64\" $(cat ~/cromite/build/cromite.gn_args) system_webview_package_name=\"com.android.webview\" chrome_pgo_phase=0 enable_trybot_verification=false" out/x64_webview
python3 $HOME/depot_tools/siso.py ninja -C out/x64_webview system_webview_apk --offline
```

`chrome_pgo_phase=0` avoids the x64 Android WebView PGO profile fetch, which is not published for this target. The APK comes out at `out/x64_webview/apks/SystemWebView.apk`.

## Toolchain note

The Chromium clang package installs the host runtime but skips the Android x86_64 compiler runtime (`libclang_rt.builtins-x86_64-android.a`), because the updater keys off the host OS. If ninja stops with that library missing, fetch it directly:

```sh
python3 -c "import sys; sys.path.insert(0,'tools/clang/scripts'); import update; update.DownloadAndUnpackClangAndroidRuntime('third_party/llvm-build/Release+Asserts')"
```

## Install on WSA

Overlay the APK onto `/product/app/webview/` with a Magisk module (recommended on WSA), or `pm install -r --user <id>` for each user and select it in Developer options. WSA accepts `com.android.webview` as a drop-in because its WebView allowlist has no signature entry.

## Credits

Built on this project by Tenshi18 and on [Cromite](https://github.com/uazo/cromite) by uazo and contributors.
