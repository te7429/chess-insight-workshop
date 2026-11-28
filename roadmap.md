# ChessPulse Native PC (.exe) & Android (.apk) Roadmap

- [x] Set up Android SDK (`android-34`, `build-tools;34.0.0`) in `/tmp/android-sdk` and verify `aapt2`, `d8`, `zipalign`, `apksigner`
- [x] Build & test core native C++17 chess engine, PGN/API parser, move classifier, tactical arrows, explanation & follow-up line generator, and puzzle bank (unit-tested on Linux)
- [x] Build native Windows PC app (`ChessPulse.exe`, C++17 + Win32 + GDI+ + DWM borderless custom chrome + WinHTTP + WinMM sounds) and cross-compile statically with `x86_64-w64-mingw32-g++`
- [ ] Build native Android app (`ChessPulse.apk`, pure Java + Android Canvas/Views + edge-to-edge notch handling + AudioTrack sounds + HttpURLConnection), compile & sign with `apksigner`
- [ ] Verify both builds (engine/parser tests, PE32+ static check, APK badging & signature verification, visual piece/board QA check)
- [ ] Package `ChessPulse-PC-and-Android.zip` cleanly in `/tmp`, inspect archive contents, copy to `/mnt/documents/`, and deliver