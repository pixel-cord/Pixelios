# Pixelios — Pixelcord for iOS

The iOS build of **Pixelcord** (the Discord mobile mod). It's a theos tweak (fork of
[BunnyTweak](https://github.com/bunny-mod/BunnyTweak) → VendettaTweak) that loads the **same
`pixelcord.min.js` bundle** the Android app ([Pixeldroid](https://github.com/pixel-cord/Pixeldroid)) uses,
into Discord's React Native runtime. The plugins/JS are shared cross-platform — only the injector is
iOS-specific.

## How it works
- On launch it fetches the bundle from
  `https://github.com/pixel-cord/Pixeldroid/releases/latest/download/pixelcord.min.js`
  (`Sources/Tweak.x`) and evaluates it in Discord's RN bridge.
- A **custom URL** can be set at runtime (recovery menu) to point at any bundle — e.g. a local
  `http://<ip>:4040/pixelcord.js` for development.

## Build (CI — no Mac needed on your side)
Runs on a GitHub Actions **macOS** runner via `.github/workflows/build.yml`:

1. Get a **decrypted Discord IPA** (a supported version — the Revenge-based bundle currently works
   around Discord **~328**; the very newest builds can break plugin finders).
2. Actions → **Build** → Run workflow, with either:
   - `ipa_url`: direct link to a decrypted Discord IPA, or
   - `ipa_release`: tag of a (pre)release in this repo holding the IPA asset.
3. Output: `Pixelcord.ipa` (sideload) + `.deb` (jailbreak), a GitHub release, and an updated
   `app-repo.json` (AltStore/SideStore source).

### Local build
Needs [theos](https://theos.dev) + `cyan`:
```sh
make package
cyan -duwsgq -n Pixelcord -k icon.png -i discord.ipa -o Pixelcord.ipa -f packages/*-arm64.deb
```

## Install
| method | permanence | supported iOS |
|--------|------------|---------------|
| **TrollStore** (install the `.ipa`) | permanent | 14.0–16.6.1 / 17.0 |
| **AltStore / SideStore** (add `app-repo.json` as a source) | re-signs every 7 days | any |
| **Jailbreak** (`.deb`, Orion runtime from Chariz) | permanent | jailbroken |

⚠️ Uses Discord's bundle id — remove the App Store Discord first to avoid a conflict.

## Maintenance
Discord ships new versions → re-run the workflow with a fresh decrypted IPA of a supported version.
The JS bundle is shared with Pixeldroid, so plugin work carries over automatically.

## Credits
Injector forked from BunnyTweak / VendettaTweak (see `LICENSE`). Internal symbols
(`__PYON_LOADER__`, `BunnyResources`, `pyoncord` dir) are kept for loader compatibility.
