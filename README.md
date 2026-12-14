# Pip Desktop releases

Downloads of **Pip Desktop for Mac**, the desktop app of Pip, the 3D AI companion.
This repository holds release files only; Pip's source code is not here.

The usual place to download Pip is the download page on Pip's website.

## Current status: testing builds

- Apple Silicon Macs (M1 and newer), macOS 11 or later.
- **Not notarized by Apple yet.** The app is ad-hoc signed, not signed with an Apple Developer ID.
  The first time you open it, macOS says it can't check the app and won't open it.
- Pip runs once you sign in with a Pip account that owns Pip.
- No Windows build yet.

## Opening a testing build

1. Open the `.dmg` and drag Pip into Applications.
2. Open Pip from Applications once, then close the message macOS shows.
3. Go to System Settings → Privacy & Security (on macOS 12 and earlier, System Preferences → Security & Privacy),
   choose **Open Anyway** next to Pip, then confirm.

Only do this for a file downloaded from this page or Pip's website. Check it first:

```
shasum -a 256 ~/Downloads/Pip_0.4.6_aarch64.dmg
```

and compare the result with `SHA256SUMS.txt` attached to the release.
