# Building and publishing MultiUse for Android

This is the operating procedure. Follow it top to bottom and you can produce a signed APK and publish
it without rediscovering anything. Nothing here needs a Mac, a Windows machine, a paid service or a
GitHub Actions runner (Actions is disabled on this account, see Traps).

## 0. Where everything lives

| Thing | Where |
|---|---|
| Source of truth | https://github.com/abdeiin98/MultiUse (public, GPL-3.0, default branch `main`) |
| Build machine | Kaggle notebook `ahmedabdein98/multiuse-android-build`, private, CPU, internet on |
| Notebook local copy | `/workspace/multiuse-build/notebook.ipynb` in the build sandbox |
| Signing key | Vault login `MultiUse Android signing key` |
| GitHub credential | Vault login `GitHub token (abdeiin98)` (classic token, scopes `repo`, `workflow`) |
| Kaggle credential | Vault login `Kaggle API token (kaggle.json)` (username + key; used as a Bearer token) |
| Download the public APK | https://github.com/abdeiin98/MultiUse/releases/latest |

Read a vault secret into a file with `tools vault write-file --key password --name "<entry>"
--return-channel app_chat`, which prints the path and never the value. The user must have allowed
sandbox use for that entry once.

## 1. The app

- Phone app: `android/`, package `com.multiuse.android`, Kotlin + Jetpack Compose, AGP 9.4.1,
  Gradle 9.8.1, compileSdk 37, minSdk 29, targetSdk 36, JDK 17.
- TV app: `android-tv/`, package `com.multiuse.tv`, built from copies of the phone app's protocol files.
- Flavors: `standard` (what a website visitor downloads; no notification access, SMS or Accessibility
  because Play Protect blocks sideloaded apps that ask), `full` (those, installed by a computer over
  wireless debugging), `fdroid` (full without the updater or Google's scanner).
- Release builds are signed with the project key restored to `~/.android/debug.keystore`, which is the
  file Gradle's default debug signing config points at. That is why no build-file signing config is
  needed and why every build shares one identity.

## 2. The keystore

- Vault entry `MultiUse Android signing key`: username `androiddebugkey`, password is the base64 of a
  2,698-byte JKS. Alias `androiddebugkey`, store and key password `android`, RSA 2048, valid to 2059.
- Expected signer certificate SHA-256:
  `9C:96:BB:B2:5E:2F:AC:7A:12:C5:47:75:88:47:06:7B:03:B3:72:E7:70:21:5E:1E:D7:A4:70:C2:B7:46:11:65`
- It must be restored before every build. Kaggle machines are fresh each run, so `~/.android` starts
  empty and the build would otherwise be signed with a new random key.
- **The rule:** the same key must sign every build, or Android refuses to install a new APK over an
  installed one (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). Never regenerate the keystore while installs
  exist. If it is ever lost, the app can only be distributed as a fresh install.
- The vault stores it in a login's password field. The vault's `--password-path` input caps at 512
  bytes, so pass the base64 through `--fields-file` instead, which takes it.

Restore it in the sandbox:

```
tools vault write-file --key password --name "MultiUse Android signing key" --return-channel app_chat
# -> prints a path; base64 -d that file into /workspace/muwork/multiuse.keystore
```

## 3. The build

The notebook is one `%%bash` cell that fails loudly. Full source, with the keystore replaced by a
placeholder (the real base64 is injected from the vault each time the notebook is pushed):

```bash
%%bash
set -eo pipefail

echo "=== network check (fails in seconds if internet is off) ==="
code=$(curl -sS -m 10 -o /dev/null -w '%{http_code}' https://www.google.com || true)
echo "google.com -> http=$code"
if [ "$code" != "200" ]; then
  echo "NO INTERNET: this notebook cannot reach the network, so the JDK and the Android SDK cannot be downloaded."
  echo "Kaggle only allows internet in a notebook when the account is phone verified."
  exit 1
fi

echo "=== machine ==="
nproc
free -h
df -h /kaggle/working | tail -1

echo "=== base tools ==="
(apt-get -qq update && apt-get -qq install -y unzip curl git) >/dev/null 2>&1 || echo "apt skipped (already present)"

echo "=== jdk 17 ==="
cd /tmp
curl -sSL -o jdk17.tar.gz "https://api.adoptium.net/v3/binary/latest/17/ga/linux/x64/jdk/hotspot/normal/eclipse"
mkdir -p /opt/jdk17
tar xzf jdk17.tar.gz -C /opt/jdk17 --strip-components=1
export JAVA_HOME=/opt/jdk17
export PATH="$JAVA_HOME/bin:$PATH"
java -version

echo "=== android sdk ==="
curl -sSL -o cmdtools.zip "https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip"
mkdir -p /opt/android-sdk/cmdline-tools
unzip -q -o cmdtools.zip -d /opt/android-sdk/cmdline-tools
rm -rf /opt/android-sdk/cmdline-tools/latest
mv /opt/android-sdk/cmdline-tools/cmdline-tools /opt/android-sdk/cmdline-tools/latest
export ANDROID_SDK_ROOT=/opt/android-sdk
export ANDROID_HOME=/opt/android-sdk
( yes || true ) | /opt/android-sdk/cmdline-tools/latest/bin/sdkmanager --licenses >/dev/null || true
echo "licences accepted"
/opt/android-sdk/cmdline-tools/latest/bin/sdkmanager "platform-tools" "platforms;android-37.0" "build-tools;37.0.0"
echo "sdk packages installed:"
ls /opt/android-sdk/platforms /opt/android-sdk/build-tools

echo "=== signing key (restored before the build) ==="
mkdir -p ~/.android
printf '%s' '<KEYSTORE_BASE64>' | base64 -d > ~/.android/debug.keystore
chmod 600 ~/.android/debug.keystore
ls -l ~/.android/debug.keystore
keytool -list -v -keystore ~/.android/debug.keystore -storepass android 2>/dev/null | grep -E "Alias name|SHA256:" | head -2

echo "=== clone the fork ==="
rm -rf /tmp/TwinDesk
git clone --depth 1 https://github.com/abdeiin98/MultiUse.git /tmp/TwinDesk
cd /tmp/TwinDesk
echo "head: $(git rev-parse HEAD)"

echo "=== build ==="
cd /tmp/TwinDesk/android
echo "sdk.dir=$ANDROID_SDK_ROOT" > local.properties
echo "--- memory right before the kotlin step ---"
free -h
date
./gradlew --no-daemon --console=plain assembleStandardRelease
date

echo "=== collect ==="
APK=$(find /tmp/TwinDesk/android/app/build/outputs/apk/standard/release -name '*.apk' | head -1)
if [ -z "$APK" ]; then echo "NO APK PRODUCED"; exit 1; fi
echo "=== badging (package, versions, permissions, label, icon) ==="
(/opt/android-sdk/build-tools/37.0.0/aapt2 dump badging "$APK" 2>&1 | grep -E "^package:|^sdkVersion|^targetSdkVersion|^uses-permission|^application-label|^application-icon|^launchable-activity" || true)
echo "=== signature on the built APK ==="
(/opt/android-sdk/build-tools/37.0.0/apksigner verify --print-certs "$APK" 2>&1 || true)
cp "$APK" "/kaggle/working/$(basename "$APK")"
cd /kaggle/working
ls -l
sha256sum *.apk | tee SHA256SUMS.txt
echo "=== done ==="
```

What it does, in order: network check (fails in ten seconds if the notebook has no internet, which on
Kaggle means the account is not phone-verified), machine report, base tools, Temurin JDK 17, Android
cmdline-tools plus platform 37.0 and build-tools 37.0.0, keystore restore, clone of `main`, build,
`aapt2 dump badging`, `apksigner verify --print-certs`, then the APK and `SHA256SUMS.txt` into
`/kaggle/working`.

The build command itself is:

```
./gradlew --no-daemon --console=plain assembleStandardRelease
```

Roughly six to nine minutes on a free Kaggle CPU session (4 cores, 31 GB). It cannot be built on the
agent sandbox: 1 core and 1.9 GB RAM get the Gradle daemon OOM-killed during Kotlin compilation.

## 4. Triggering it, without the CLI

The `kaggle` CLI's basic auth fails with the modern `KGAT_` token (`401 Unauthenticated`). Use the REST
API with the token as a Bearer credential.

Push (replace the slug's owner if the account changes, and paste the notebook JSON as `text`):

```
curl -s -X POST -H "Authorization: Bearer $KAGGLE_KEY" -H "Content-Type: application/json" \
  --data @push.json https://www.kaggle.com/api/v1/kernels/push
```

with a body of:

```json
{"slug":"ahmedabdein98/multiuse-android-build","newTitle":"MultiUse Android build",
 "text":"<notebook JSON as a string>","language":"python","kernelType":"notebook",
 "isPrivate":true,"enableGpu":false,"enableTpu":false,"enableInternet":true,
 "datasetDataSources":[],"competitionDataSources":[],"kernelDataSources":[],
 "modelDataSources":[],"categoryIds":[],"sessionTimeoutSeconds":5400}
```

Poll and collect:

```
GET https://www.kaggle.com/api/v1/kernels/status?userName=ahmedabdein98&kernelSlug=multiuse-android-build
GET https://www.kaggle.com/api/v1/kernels/output?userName=ahmedabdein98&kernelSlug=multiuse-android-build
```

Status goes `queued` -> `running` -> `complete` or `error`. The output call returns `files[]` with
signed URLs for the APK and the checksum file, and `logNullable`, which is the run log as JSON lines.
When a run errors, read the log: the failing command is always in it.

## 5. Bumping the version

Two files, and they must stay in step:

- `android/app/build.gradle.kts` -> `versionCode` and `versionName` in `defaultConfig`
- `android-tv/app/build.gradle.kts` -> the same two

Current: `versionCode = 30606`, `versionName = "3.6.6"`. Raise the code by one for every published
build (`30607`, `30608`, ...) and move the name to match the tag. **The in-app updater compares the
release tag with `versionName` and installs only when the release is newer**, so a new asset under an
unchanged version will not be offered to anyone who already installed the app.

## 6. Icons and assets

Source art: the "02 Cut M" pack. The master SVGs are in `brand/` in this repo; the full pack
(`android/res`, `play`, `svg`, `web`, `preview`) is produced by the site project and arrives as
`multiuse-icon-pack.zip`. Do not redraw or rescale the PNGs; render from the SVG if a size is missing.

Where each piece goes, in the phone app (`android/app/src/main/res/`):

| Asset | Path | Sizes |
|---|---|---|
| Adaptive background | `drawable-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/ic_launcher_background.png` | 108, 162, 216, 324, 432 |
| Adaptive foreground | `drawable-{...}/ic_launcher_foreground.png` | 108, 162, 216, 324, 432 |
| Adaptive definitions | `mipmap-anydpi-v26/ic_launcher.xml`, `ic_launcher_round.xml` | - |
| Legacy square | `mipmap-{...}/ic_launcher.png` | 48, 72, 96, 144, 192 |
| Legacy round | `mipmap-{...}/ic_launcher_round.png` | 48, 72, 96, 144, 192 |
| In-app logo | `drawable-nodpi/multiuse_logo.png` | 512 |

The TV app (`android-tv/app/src/main/res/`) uses `mipmap-xhdpi/ic_launcher.png` (96),
`drawable-nodpi/ic_launcher_fg.png` (432), `drawable/ic_launcher_bg.xml` (mint gradient vector) and
`drawable-nodpi/multiuse_logo.png` (512).

The five alternate launcher icons (`ic_launcher_classic`, `_classic_light`, `_first`, `_flat`,
`_glass`) share the same foreground and the same background vector, so no earlier mark can be picked
in Appearance. Their XMLs must not reference a drawable that does not exist.

Confirming the result from inside the built APK (do not trust the source):

```
aapt2 dump badging app.apk | grep -E "^application-icon|^application-label"
aapt2 dump xmltree --file <the icon xml from badging> app.apk     # background + foreground layers
unzip -o app.apk 'res/*' -d /tmp/apkx && python3 -c "from PIL import Image; print(Image.open('/tmp/apkx/res/<file>').size)"
```

AGP renames resources inside the APK, so the icon ships as something like `res/BW.xml` and the bitmaps
as short names. Verify by extracting and viewing the bitmaps, not by grepping for `ic_launcher`.

## 7. Publishing

Tag convention: plain `vX.Y.Z`, matching `versionName`. Release title `MultiUse X.Y.Z for Android`.

**Asset filename must match `^MultiUse-\d.*\.apk$`.** The in-app updater ignores any asset that does
not, so `MultiUse-3.6.6.apk` is right and `app-release.apk` is invisible to it. Upload with the media
type `application/vnd.android.package-archive`.

Publishing or replacing:

1. `GET /repos/abdeiin98/MultiUse/releases/tags/vX.Y.Z` to find the release id.
2. Delete any existing asset: `DELETE /repos/abdeiin98/MultiUse/releases/assets/<asset_id>`.
3. Upload: `POST https://uploads.github.com/repos/abdeiin98/MultiUse/releases/<id>/assets?name=MultiUse-X.Y.Z.apk`
   with the APK as the raw body.
4. Update the release notes with the new checksum and byte count.
5. Post-upload checks, all four:
   - download the file back from `browser_download_url`
   - byte count matches the build
   - `sha256sum` matches `SHA256SUMS.txt` from the notebook output
   - `apksigner verify --print-certs` shows the expected signer digest from section 2

The site (https://multiuse.pages.dev) links to
`https://github.com/abdeiin98/MultiUse/releases/download/vX.Y.Z/MultiUse-X.Y.Z.apk`. Replacing an asset
keeps that URL valid; a new tag means updating the site.

## 8. Traps that cost a run, and the fix

1. **`yes | sdkmanager --licenses` under `set -o pipefail`** exits 141 when `yes` gets SIGPIPE, which
   kills the whole cell. Use `( yes || true ) | sdkmanager --licenses >/dev/null || true`.
2. **`grep ... | head` under `set -o pipefail`** does the same thing. Wrap reporting pipelines in
   `( ... || true )` or drop `head`.
3. **Deleting a drawable that other resources still reference.** Removing `ic_launcher_mono.xml` broke
   the five alternate icon XMLs that pointed at it. Change the references in the same commit.
4. **A fresh fork registers no workflows**, and GitHub Actions is disabled at the user level on this
   account anyway ("Actions has been disabled for this user", proven on two workflows). Do not plan
   around Actions.
5. **`git clone` of this repo times out in the sandbox** (97 MB, slow volume). Use the codeload tarball
   for reading, and the Git Data API for writing: `POST /git/blobs` per file, `POST /git/trees` with
   `base_tree`, `POST /git/commits`, `PATCH /git/refs/heads/main`. Deletions are tree entries with
   `"sha": null`. Slow to about one blob every 0.25 s to avoid GitHub's secondary rate limit (403).
6. **The Kaggle notebook needs a phone-verified account** to have internet. Without it the run passes
   the push, starts, and fails the network check with `google.com -> http=000`.
7. **`kaggle` CLI basic auth returns 401** with this token format. Use the REST API with Bearer.
8. **The APK is 32.5 MB, over Cloudflare Pages' 25 MiB per-file limit.** Binaries live on the GitHub
   release; the site only links to them.
9. **The vault's `--password-path` caps at 512 bytes.** The keystore does not fit; use `--fields-file`.
10. **Version bumps are not automatic.** Publishing a new asset under the same `versionCode` is
    invisible to the updater.

## 9. What is proven and what is not

Proven from the artefact: it builds from `main`, it is signed with the project key, the package is
`com.multiuse.android`, the label is MultiUse in every locale, the launcher icon is the current art, the
update check reads `abdeiin98/MultiUse` and accepts only `MultiUse-*.apk` assets, and the published
file downloads and hashes as recorded.

Not proven, because no phone has been used: that it installs, launches, pairs with another device, or
that an update installs over an existing install. The signature is the mechanism Android checks for the
last one, and it is correct, but that is not the same as having watched it happen.
