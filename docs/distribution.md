# Distribution

Where PerritoDeck ships, what each channel needs, and what's ready. Store text and images live in [`fastlane/metadata/android/`](../fastlane/metadata/android/) — F-Droid reads that layout, and so would Google Play (via `fastlane supply`), which isn't used for now (D8).

## Identifiers (never change after first release)

| | |
|---|---|
| Android package | `dev.perritodeck.client` (debug: `dev.perritodeck.client.debug`) |
| Desktop bundle id | `dev.perritodeck.PerritoDeck` (`tauri.conf.json`, Flatpak app-id); never change it after the first release |
| Store title | Perrito: tablet control deck |
| Contact | dev@perritodeck.dev |
| Privacy policy | https://perritodeck.dev/privacy (the address the sitemap and canonical link use; the site serves `privacy.html` there, and `/privacy.html` redirects to it) |

**Trademarks:** store listings must not use "Stream Deck" or "Elgato" as keywords or comparisons; Google Play rejects listings that lean on other brands. The website may say "Stream Deck–style" descriptively. Every listing ends with the not-affiliated line.

## Android channels

**Android users get the APK from GitHub Releases and the download page, and Obtainium can keep it updated.** F-Droid comes later, with a v0.1.1 whose builds are reproducible, so F-Droid ships our signed APK. Perrito isn't going to IzzyOnDroid ([below](#izzyondroid-not-sending), 2026-10-25), and there's no Google Play for now (decision D8 in [`plan/phase-8.md`](plan/phase-8.md), 2026-10-17); its notes are kept [below](#google-play) for later.

### F-Droid (main repo)
- Needs: FOSS license ✔, no proprietary dependencies ✔, no Google Play Services ✔, `dependenciesInfo` block disabled ✔, fastlane metadata ✔, a tagged release (`v0.1.0`, decision D5 in [`plan/phase-8.md`](plan/phase-8.md); see [`next-steps.md`](next-steps.md) item 13), reproducible build (optional but planned).
- Submit a merge request to `gitlab.com/fdroid/fdroiddata` adding `metadata/dev.perritodeck.client.yml`. The draft, the lint/build steps and the reproducible-build plan are in [`fdroid/`](fdroid/README.md).
- **Blocker:** the repository must be public before submission.
- Expect no anti-features: no trackers, no proprietary libraries, and the tablet talks to the computer over TLS.

### IzzyOnDroid: not sending
- Decided 2026-10-25 ([`DECISIONS.md`](DECISIONS.md)). IzzyOnDroid's inclusion policy says apps made fully or partly with generative AI will most likely be rejected, and it rejects apps that integrate with LLM services. PerritoDeck is built with heavy Claude assistance.
- The request that was prepared is kept in [`fdroid/IZZY-REQUEST.md`](fdroid/IZZY-REQUEST.md). It wasn't sent.

### GitHub Releases + Obtainium
- The Release workflow attaches `perrito-<version>.apk`, signed with the release key, to each tagged release, and the notes give the certificate's fingerprint. Obtainium users can then track it directly. This is the Android channel until F-Droid; the download page links the APK and Obtainium.

### Google Play
- **Not for now** (D8 in [`plan/phase-8.md`](plan/phase-8.md), decided 2026-10-17). Nothing in this section is on the launch path: not the Play account, the closed test, the listing or the data safety form. Revisit if people ask for it. The notes below are kept for then.
- **Developer account:** personal accounts created after Nov 2023 must run a **closed test with at least 12 testers for 14 continuous days** before production access.
- **Identity verification** for the developer account takes a few days. The developer name can be "PerritoDeck", but a personal account would also publicly show the legal name, country and developer email, and an organization account needs a registered company. That's why D8 says not for now.
- **Target API:** new apps must target the latest required level (currently API 36) ✔.
- **App signing (D7, decided 2026-10-17):** Play App Signing with the app-signing key Google generates, and our release key as the upload key. The Release workflow already signs the `play-bundle` AAB with the release key, so nothing in it changes. v3 key rotation stays off. Google's key signs what Play installs, so Play installs and GitHub or F-Droid installs can't update each other: switching means uninstalling first.
- **Data safety form** — answers:
  - Does the app collect or share user data? **No.**
  - Is data encrypted in transit? **Yes**: the tablet and the computer talk over TLS with a pinned certificate, on the local network only.
  - Account deletion: not applicable (no accounts).
- **Content rating (IARC):** utility app, no user-generated content, no ads → expected "Everyone".
- **Ads:** no. **In-app purchases:** none.
- **Permissions declaration:** none needed. The app asks for `INTERNET`, `CAMERA`, `ACCESS_NETWORK_STATE` and `CHANGE_WIFI_MULTICAST_STATE`; the camera only scans the pairing QR code while the scanner is open, and nothing it sees is stored or sent. The other two notice Wi-Fi going and coming back and let the computers' mDNS announcements through while Home looks for them. None of them needs a special declaration.

### Amazon Appstore, Samsung Galaxy Store, Huawei AppGallery
- Optional. Amazon's store is the only way most Fire tablet owners install apps without sideloading, so it's worth doing after F-Droid.

### Android developer verification (from 2027): to watch
- Google's Android developer verification goes global in 2027. Apps installed on Google-certified Android devices, sideloaded ones included, will have to come from a verified developer.
- That affects the GitHub and F-Droid builds, but not Fire tablets, which aren't Google-certified.
- It's an open item for after the release (M4 in [`plan/phase-8.md`](plan/phase-8.md)), not a decision.

## Desktop channels (Phase 6)

**The first release (v0.1.0) is Windows and Android only** (decision D5 in
[`plan/phase-8.md`](plan/phase-8.md)): it publishes the Windows NSIS installer and the
Android APK. The MSI, macOS, the Linux packages and the command-line archives are not in
it. Linux and macOS still build and test in CI, Linux keeps building from source, and they
join a later release once tested on real hardware.

| Channel | Status |
|---|---|
| GitHub Releases | Ready: a tag makes a **draft** release with what `release.yml`'s `SHIP` list names, plus the APK, the plugin catalogue, `third-party-licenses.txt` (also inside the installers and archives) and `SHA256SUMS` ([releasing, What ships](releasing.md#what-ships)). For v0.1.0 `SHIP` is the NSIS `.exe` (per user) alone. The workflow can also build the `.msi` (per machine), a universal `.dmg`, AppImage/`.deb`/`.rpm` and the CLI host for three OSes, but only in a manual run with **untested** ticked, as workflow artifacts. The desktop apps are unsigned until their secrets exist ([releasing](releasing.md)). The workflow hasn't run yet |
| Website downloads | Ready: [`website/download.html`](../website/download.html) links the release assets. The links work once the repository is public and a release is published |
| winget | **Published:** `PerritoDeck.PerritoDeck` (the NSIS installer): 0.1.0 in microsoft/winget-pkgs#461850 and 0.1.1 in #506559, both merged 2026-12-14. Each release needs its own pull request: `wingetcreate update` ([packaging/winget/SUBMIT.md](../packaging/winget/SUBMIT.md)) |
| Flathub | Waits for the release that adds Linux. Draft manifest in [`packaging/flatpak/`](../packaging/flatpak/) with open questions (resource path, sandboxing of "Run command", start at login); it bundles 13 of the 24 plugins and no `perritodeck-mcp` |
| AUR | Waits for the release that adds Linux. Draft `PKGBUILD` in [`packaging/aur/`](../packaging/aur/); the same plugin list and bridge gaps |
| Homebrew cask | Waits for the release that adds macOS, best once the app is notarised |
| macOS signing + notarisation | Wired up behind secrets; needs an Apple Developer account. Not needed for v0.1.0 |
| Windows signing | Not wired up. Decision D1: the Azure Artifact Signing account stays, and its identity validation and certificate are pending. v0.1.0 ships unsigned unless the certificate arrives first; check which name the certificate shows as publisher before wiring it in. SignPath Foundation (free for OSS) is the alternative |

## Still needed
- [x] Phone and 10" tablet screenshots: `images/phoneScreenshots/` has two at 1080×1920 and `images/tenInchScreenshots/` three at 1920×1200.
- [x] Feature graphic 1024×500 (`images/featureGraphic.png`) for Play (not used for now, D8).
- [x] Store icon: `images/icon.png` is the final paw-of-keys artwork.
- [x] The same icon in the apps themselves (2026-10-15): Perrito's adaptive and monochrome launcher icons from `docs/assets/android/`, with a PNG per density for API 22–25 (a vector until 2026-10-24, which Android 5 tablets drew too small); the desktop icons, made with `npx tauri icon` from `docs/assets/icon-master-rounded.svg`, which the Flatpak and AUR drafts also use; and the iOS app icon. Not yet seen on a device ([`next-steps.md`](next-steps.md) item 15).
- [x] Release signing config and a `release.yml` workflow that builds, signs, checks (`apksigner`, and the `PERRITO_CERT_SHA256` pin when it's set) and attaches the APK on tags, with the certificate's fingerprint in the release notes. A tag build fails without the key.
- [ ] Android signing: the maintainer generates the new release key and sets three secrets and two variables (`PERRITO_KEY_ALIAS`, and `PERRITO_CERT_SHA256`, recommended), then puts the fingerprint on `website/download.html`. The pipeline is in place, and until then the Release workflow can't publish (Android CI builds the release APK unsigned either way). The steps are in [`next-steps.md`](next-steps.md) item 11. Windows signing follows D1 (above); Apple signing waits for a release with macOS.
- [x] Third-party licence texts in the APK and a licences screen in Perrito (2026-10-15): generated at build time, F-Droid friendly. The desktop installers and the command-line archives carry `third-party-licenses.txt`, and the desktop app's Settings links to it ([`launch-checklist.md`](launch-checklist.md) §3).
- [x] Desktop bundle identifier decided: `dev.perritodeck.PerritoDeck` (see the table above and `DECISIONS.md`).
- [ ] Make the repository public before F-Droid/Flathub submission and before the download page goes live.
- [x] The privacy policy covers the camera: it's used only to scan pairing QR codes, and nothing it sees is stored or sent (`website/privacy.html`).
- [x] Store text up to date (2026-10-13, corrected after review on 2026-10-15): `full_description.txt` lists sliders, QR pairing, USB (with what it needs: USB debugging and adb), pages, profiles, live values, plugins (those that aren't experimental first) and AI assistants, and names other brands only where needed: OBS Studio and Home Assistant, which are built in, Amazon Fire tablets, and the not-affiliated line. It calls the built-in Home Assistant experimental, as it has only met a stand-in so far ([`next-steps.md`](next-steps.md) item 17), and its slider and live-value examples come from parts tested for real (OBS, the computer, what's playing); drop "(still experimental)" once Home Assistant passes against a real instance. Plain text with `<b>` headings, within Play's limits (title 30 characters, short description 80, full description 4,000). It calls the desktop app "PerritoDeck" (D10 in [`plan/phase-8.md`](plan/phase-8.md)), and says it has an installer for Windows and runs on Linux from source (D5). Update it when Linux packages, macOS or iOS ship.
