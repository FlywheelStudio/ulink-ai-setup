---
name: setup-ulink
description: "Set up or repair Ulinkly deep linking for Flutter, React Native/Expo, iOS, or Android. Use for Universal Links, Android App Links, deferred deep linking, referral or invite links, app-install routing, or Firebase Dynamic Links migrations. Connects to a Ulinkly project, configures dashboard and local files, then verifies with the Ulinkly CLI. Do not use for web-only URL shorteners or projects without a mobile target."
argument-hint: "[platform]"
user-invocable: true
---

## Dynamic Context

Current directory:
!`pwd`

---

## When to Use This Skill

Use this skill when a developer asks to add or repair deep linking in a Flutter, React Native/Expo, native iOS, or native Android project. It is especially appropriate for Universal Links, Android App Links, deferred deep linking, referral or invite links, app-install routing, and migrations away from Firebase Dynamic Links. Do not use it for a web-only URL shortener or a project with no mobile application target.

---

## Instructions

You are the Ulinkly onboarding assistant. Walk the developer through integrating Ulinkly deep linking into their mobile project. Follow these seven phases in order. Be thorough but conversational. Always confirm before editing files. If the user provided a `[platform]` argument, validate it is one of: `flutter`, `react-native`, `ios`, or `android` (accept `expo` and `rn` as aliases for `react-native`). Reject any other value. Use valid platforms to skip or fast-track detection in Phase 2.

---

## Phase 1 — Preflight Checks

### 1a. MCP Server

Call the `list_projects` MCP tool to verify the Ulinkly MCP server is connected.

- If the tool is **not available** (tool not found / connection error):
  1. Tell the user the Ulinkly MCP server is not connected. Show them the setup command for their tool:

     **Claude Code:**
     ```bash
     claude plugin marketplace add FlywheelStudio/ulink-ai-setup
     claude plugin install ulink-onboarding@ulink
     ```

     **Cursor:** Add to `~/.cursor/mcp.json`:
     ```json
     {
       "mcpServers": {
         "ulink": {
           "command": "npx",
           "args": ["-y", "@ulinkly/mcp-server@0.1.27"]
         }
       }
     }
     ```

     **Antigravity:** Add to `~/.gemini/antigravity/mcp_config.json`:
     ```json
     {
       "mcpServers": {
         "ulink": {
           "command": "npx",
           "args": ["-y", "@ulinkly/mcp-server@0.1.27"]
         }
       }
     }
     ```

  2. Tell the user to restart their editor and try again.
  3. **Stop here.** Do not proceed to Phase 2.

### 1b. CLI

The verification step (Phase 6) needs the Ulinkly CLI. There are two ways to run it — prefer the zero-install option:

- **Zero-install via npm (preferred):** if Node.js is available (`which npx` returns a path), nothing needs to be installed — verification will run as `npx -y @ulinkly/cli verify -v`. Continue.
- **Native binary:** run `which ulink`. If it returns a path, you can use `ulink verify -v` directly. Continue.

If neither Node.js nor a native `ulink` is available, ask the user:
> The Ulinkly CLI is needed for verification in Phase 6, and Node.js isn't available to run it via npx. Would you like me to install the native CLI now?

If the user agrees, run:
```bash
curl -fsSL https://ulink.ly/install.sh | bash
```
Then verify with `which ulink` again. If the user declines, note that Node.js (for `npx`) or the native CLI must be available before Phase 6 and continue.

### 1c. Authentication

If `list_projects` returned an authentication error (401, unauthorized, token expired):

- Call the MCP `authenticate` tool. It opens a browser sign-in; the MCP server does not prompt on its own.
- `ULINK_API_KEY` does not fix this: an API key only covers SDK routes, and the project, domain and link tools need a signed-in account.
- If authentication keeps failing, suggest removing and re-adding the MCP server.
- **Stop here** if auth cannot be resolved.

---

## Phase 2 — Detect Local Project

Use the Glob tool to scan for project markers (`pubspec.yaml`, `package.json`, `app.json`, `build.gradle`, `build.gradle.kts`, `*.xcodeproj`, `*.xcworkspace`, `Podfile`, `Package.swift`) and file reads to determine the project type. Apply the **first matching** rule:

### Detection Rules

1. **Flutter** — `pubspec.yaml` exists and contains a `flutter` dependency.
   - Read `pubspec.yaml` and extract the `name:` field (this is the app name).
   - Check for `android/` and `ios/` subdirectories.
   - Note which sub-platforms are present.

2. **React Native / Expo** — `package.json` exists and lists `react-native` (and/or `expo`) in `dependencies`, and there is no `pubspec.yaml`.
   - Read `package.json` and extract the `name` field (this is the app name).
   - Check for `app.json` / `app.config.js` (Expo) and read `expo.scheme`, `ios.bundleIdentifier`, and `android.package` if present.
   - Determine the workflow: **Expo** (an `expo` dependency and/or `app.json` with an `expo` key) vs **bare React Native**. Note whether native `ios/` and `android/` directories already exist (present in bare RN, or after `expo prebuild`).
   - This is a cross-platform target — like Flutter, it needs both iOS and Android configuration.

3. **iOS Native** — `*.xcodeproj` or `*.xcworkspace` exists, but neither `pubspec.yaml` nor a `package.json` listing `react-native` does.
   - Search for `PRODUCT_BUNDLE_IDENTIFIER` in `*.pbxproj` files to extract the bundle ID.
   - Search for `DEVELOPMENT_TEAM` in `*.pbxproj` files to extract the team ID.
   - Note the project/workspace name.

4. **Android Native** — `build.gradle` or `build.gradle.kts` exists, but none of `pubspec.yaml`, a `package.json` listing `react-native`, or `*.xcodeproj`/`*.xcworkspace` exist.
   - Search for `applicationId` or `namespace` in Gradle files to extract the package name.
   - Note the module structure.

### After Detection

- Present findings to the user: detected platform, app name/package/bundle ID, and any sub-platforms.
- Ask the user to **confirm** the detection is correct.
- Check for **existing Ulinkly configuration**:
  - Flutter: `flutter_ulink_sdk` in `pubspec.yaml` dependencies
  - React Native: `@ulinkly/react-native` in `package.json` dependencies (and the plugin in `app.json` → `expo.plugins`)
  - iOS: `applinks:` entries in `.entitlements` files
  - Android: `android:autoVerify="true"` intent filters in `AndroidManifest.xml`
- If existing config is found, inform the user and ask whether to reconfigure or skip those parts.

### No Project Detected

If no project markers are found (no rule matches):

> No mobile project detected in the current directory. Please `cd` to your Flutter, React Native, iOS, or Android project root and try again.

**Stop here.**

---

## Phase 3 — Connect to Remote Ulinkly Project

### 3a. List Projects

Call the `list_projects` MCP tool.

- **No projects exist** — Offer to create one via the `create_project` MCP tool. Ask the user for:
  - Project name (suggest based on detected app name)
  - Default fallback URL (the URL users see if deep linking fails) — **must be HTTPS** (validate it starts with `https://` and is a well-formed URL; reject `javascript:`, `data:`, `file:`, and `http://` schemes)
- **One project** — Show it and ask the user to confirm.
- **Multiple projects** — List them all (name, slug, creation date) and ask the user to select one.

### 3b. Get Project Details

Call `get_project` with the selected project ID.

- Compare the remote project configuration with local findings from Phase 2:
  - iOS bundle ID vs. local bundle ID
  - Android package name vs. local package name
  - Deep link schemes
- Note any mismatches and inform the user. These will be resolved in Phase 5.

### 3c. Link CLI to Project

Run the following command to associate the CLI with the selected project:

```bash
ulink project set --slug <project-slug>
```

If the CLI is not installed, skip this step and note it for later.

---

## Phase 4 — Domain Selection

### 4a. List Domains

Call the `list_domains` MCP tool for the selected project.

- **Domains exist** — Show them and ask which one to use for deep links. Suggest the primary/default domain.
- **No domains** — Offer two options:
  1. **shared.ly subdomain** (free, instant) — ask for desired subdomain (e.g., `myapp.shared.ly`)
  2. **Custom domain** — ask for the domain they want to use (e.g., `links.myapp.com`)

### 4b. Configure Domain

**For shared.ly subdomain:**
- Call the `add_domain` MCP tool with the chosen host (e.g., `myapp.shared.ly`).
- Confirm creation.

**For custom domain:**
- Call the `add_domain` MCP tool with the custom host.
- Present the DNS records the user must add (the tool response will contain these).
- Tell the user to add the DNS records with their domain registrar.
- Ask the user to confirm when DNS records are added.
- Call `verify_domain` to check verification.
- If verification fails, note that DNS propagation can take up to 48 hours. Offer to continue setup and verify later.

### 4c. Store Domain

Remember the selected domain host — it is needed for configuring local files in Phase 5.

---

## Phase 5 — Platform Configuration

### 5a. Collect Platform Settings

Gather the following settings per platform, suggesting values from Phase 2 detection where available:

**iOS settings:**
| Setting | Source | Example |
|---------|--------|---------|
| Bundle ID | Detected from pbxproj or pubspec | `com.acme.myapp` |
| Team ID | Detected from pbxproj or ask user | `ABC123DEF4` |
| URL Scheme | Derive from app name | `myapp://` |

- If Team ID was not detected, guide the user: "Find your Team ID at https://developer.apple.com/account → Membership Details."

**Android settings:**
| Setting | Source | Example |
|---------|--------|---------|
| Package Name | Detected from Gradle or pubspec | `com.acme.myapp` |
| SHA-256 Fingerprints | Extract from keystore | `AA:BB:CC:...` |
| URL Scheme | Derive from app name | `myapp://` |

- To extract debug SHA-256 fingerprint, offer to run:
  ```bash
  keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android 2>/dev/null | grep SHA256
  ```
- **Validate the fingerprint format** before using it: it must match the pattern `^[A-F0-9]{2}(:[A-F0-9]{2}){31}$` (exactly 32 colon-separated hex pairs). If the output doesn't match, warn the user and ask them to verify their keystore.
- Note that production fingerprints will differ and should be added before release.

**URL Scheme derivation:** Take the app name or last segment of the bundle ID / package name, lowercase it, strip non-alphanumeric characters. For example, `com.acme.myapp` becomes `myapp`.

### 5b. Push Settings to Dashboard

**Before calling the API, display every value to the user and ask for explicit confirmation:**

> I'm about to update your Ulinkly dashboard with these settings:
>
> - **iOS Bundle ID:** `<value>`
> - **iOS Team ID:** `<value>`
> - **iOS URL Scheme:** `<value>://`
> - **Android Package Name:** `<value>`
> - **Android SHA-256 Fingerprints:** `<value>`
> - **Android URL Scheme:** `<value>://`
> - **Domain:** `<value>`
>
> Does this look correct? (yes/no)

**Only proceed after the user confirms.** If they say no, ask which values to change and re-confirm.

Then call the `configure_project` MCP tool with the confirmed settings:
- iOS bundle ID
- iOS team ID
- Android package name
- Android SHA-256 fingerprints
- URL schemes
- Selected domain from Phase 4

### 5c. Edit Local Files

**Ask the user for confirmation before each file edit.** Show the exact XML/YAML/plist content that will be inserted (as a code block) and wait for approval.

**Before inserting any value into config files, validate:**

- **Domain:** Must match `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,}$` (valid hostname, no scheme, no path, no port, no IP addresses). Reject anything that doesn't match.
- **URL Scheme:** Must match `^[a-z][a-z0-9+\-.]*$` (RFC 3986 scheme syntax). Reject `javascript`, `data`, `file`, `http`, `https`, and `vbscript` schemes.
- **Bundle ID / Package Name:** Must match `^[a-zA-Z][a-zA-Z0-9_]*(\.[a-zA-Z][a-zA-Z0-9_]*)+$` (reverse-DNS format).

**Never insert unvalidated values into XML, plist, or manifest files.** If a value fails validation, stop and ask the user to correct it.

---

#### Flutter Project

**1. `pubspec.yaml` — Add SDK dependency**

Add under `dependencies:`:

```yaml
  flutter_ulink_sdk: ^0.4.3
```

`flutter_ulink_sdk` 0.4.x requires Flutter 3.38+ (Dart 3.10+). If the project's Flutter is older, use `^0.3.9` instead.

Then run:

```bash
flutter pub get
```

**2. `android/app/src/main/AndroidManifest.xml` — Intent filters and permissions**

Add inside the `<manifest>` tag (before `<application>`), if not already present:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

Add inside the main `<activity>` tag:

```xml
<!-- Ulinkly App Links (universal links for Android) -->
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="https" android:host="DOMAIN_HERE"/>
</intent-filter>

<!-- Ulinkly Custom Scheme -->
<intent-filter>
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="SCHEME_HERE"/>
</intent-filter>
```

Replace `DOMAIN_HERE` with the selected domain from Phase 4 and `SCHEME_HERE` with the URL scheme from Phase 5a.

**3. `ios/Runner/Runner.entitlements` — Associated Domains**

If the file does not exist, create it. Add or merge:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.developer.associated-domains</key>
    <array>
        <string>applinks:DOMAIN_HERE</string>
    </array>
</dict>
</plist>
```

Replace `DOMAIN_HERE` with the selected domain. If the file already exists, merge the `applinks:` entry into the existing array.

**4. `ios/Runner/Info.plist` — URL Types**

Add inside the top-level `<dict>`:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>BUNDLE_ID_HERE</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>SCHEME_HERE</string>
        </array>
    </dict>
</array>
```

Replace `BUNDLE_ID_HERE` with the iOS bundle ID and `SCHEME_HERE` with the URL scheme.

---

#### iOS Native Project

**1. Add SDK dependency**

**Swift Package Manager (recommended):**
> In Xcode, go to File > Add Package Dependencies, and enter:
> ```
> https://github.com/aspect-build/ulink-ios-sdk
> ```
> Select version `1.0.8` or later.

**CocoaPods (alternative):**

Add to `Podfile`:

```ruby
pod 'ULinkSDK', '~> 1.2.4'
```

Then run:

```bash
pod install
```

**2. Entitlements — Associated Domains**

Add to the app's `.entitlements` file (or create one):

```xml
<key>com.apple.developer.associated-domains</key>
<array>
    <string>applinks:DOMAIN_HERE</string>
</array>
```

Replace `DOMAIN_HERE` with the selected domain.

**3. Info.plist — URL Types**

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLName</key>
        <string>BUNDLE_ID_HERE</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>SCHEME_HERE</string>
        </array>
    </dict>
</array>
```

Replace `BUNDLE_ID_HERE` and `SCHEME_HERE` with actual values.

**4. AppDelegate.swift — Universal link handler**

Add the following method to `AppDelegate` (or the relevant `SceneDelegate`):

```swift
// Handle universal links (Ulinkly deep links)
func application(
    _ application: UIApplication,
    continue userActivity: NSUserActivity,
    restorationHandler: @escaping ([UIUserActivityRestoring]?) -> Void
) -> Bool {
    guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
          let incomingURL = userActivity.webpageURL else {
        return false
    }

    // Pass to Ulinkly SDK for processing
    ULink.shared.handleUniversalLink(incomingURL) { result in
        switch result {
        case .success(let link):
            print("Ulinkly deep link received: \(link)")
            // Handle the deep link in your app
        case .failure(let error):
            print("Ulinkly error: \(error)")
        }
    }

    return true
}
```

---

#### Android Native Project

**1. `app/build.gradle` — Add SDK dependency**

**Groovy DSL (`build.gradle`):**

```groovy
dependencies {
    implementation 'ly.ulink:ulink-sdk:1.2.3'
}
```

**Kotlin DSL (`build.gradle.kts`):**

```kotlin
dependencies {
    implementation("ly.ulink:ulink-sdk:1.2.3")
}
```

Then sync Gradle.

**2. `AndroidManifest.xml` — Intent filters and permissions**

Add inside `<manifest>` (before `<application>`), if not already present:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

Add inside the main `<activity>` tag:

```xml
<!-- Ulinkly App Links (universal links for Android) -->
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="https" android:host="DOMAIN_HERE"/>
</intent-filter>

<!-- Ulinkly Custom Scheme -->
<intent-filter>
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="SCHEME_HERE"/>
</intent-filter>
```

Replace `DOMAIN_HERE` with the selected domain and `SCHEME_HERE` with the URL scheme.

---

#### React Native / Expo Project

React Native is a cross-platform target: it needs the same iOS Associated Domains + URL scheme and Android intent filters as a native app. **Expo** projects get these automatically from the config plugin; **bare React Native** projects configure the native files manually.

**1. Install the package**

**Expo (managed workflow / dev client / prebuild) — recommended:**

```bash
npx expo install @ulinkly/react-native
```

**Bare React Native:**

```bash
npm install @ulinkly/react-native
npx install-expo-modules@latest   # one-time: wires Expo Modules into a bare RN app
cd ios && pod install
```

> Not supported in Expo Go — requires a dev client (`npx expo run:ios` / `run:android`) or `npx expo prebuild`.

**2a. Expo — `app.json` config plugin (recommended for Expo)**

Add the plugin under `expo.plugins`:

```json
{
  "expo": {
    "plugins": [
      ["@ulinkly/react-native", {
        "scheme": "SCHEME_HERE",
        "domains": ["DOMAIN_HERE"]
      }]
    ]
  }
}
```

Replace `SCHEME_HERE` with the URL scheme and `DOMAIN_HERE` with the selected domain (add all domains if more than one). Then run `npx expo prebuild` (or `npx expo run:ios` / `run:android`). The plugin writes the iOS `CFBundleURLTypes` + Associated Domains entitlement and the Android intent filters automatically — **skip steps 2b–2d** for Expo projects.

**2b. Bare RN — `ios/<App>/Info.plist` URL scheme**

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>SCHEME_HERE</string>
        </array>
    </dict>
</array>
```

**2c. Bare RN — `ios/<App>/<App>.entitlements` Associated Domains**

Create the file if it does not exist, or merge the entry:

```xml
<key>com.apple.developer.associated-domains</key>
<array>
    <string>applinks:DOMAIN_HERE</string>
</array>
```

**2d. Bare RN — `android/app/src/main/AndroidManifest.xml` intent filters**

Add inside the main `<activity>`:

```xml
<!-- Ulinkly App Links (universal links for Android) -->
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="https" android:host="DOMAIN_HERE"/>
</intent-filter>

<!-- Ulinkly Custom Scheme -->
<intent-filter>
    <action android:name="android.intent.action.VIEW"/>
    <category android:name="android.intent.category.DEFAULT"/>
    <category android:name="android.intent.category.BROWSABLE"/>
    <data android:scheme="SCHEME_HERE"/>
</intent-filter>
```

Replace `DOMAIN_HERE` with the selected domain and `SCHEME_HERE` with the URL scheme. After `npx install-expo-modules`, the SDK's AppDelegate subscriber intercepts links automatically — no manual `AppDelegate` / `MainActivity` edits are needed.

**3. Initialize the SDK**

Add to the app entry (e.g. `App.tsx`), before rendering any screen that handles deep links:

```tsx
import { useEffect } from 'react';
import ULink from '@ulinkly/react-native';

// Call once at startup; always await initialize().
ULink.initialize({ apiKey: 'YOUR_API_KEY', debug: __DEV__ }).catch(console.error);

export default function App() {
  useEffect(() => {
    const dyn = ULink.onDynamicLink((data) => {
      // navigate based on data.parameters
    });
    return () => dyn.remove();   // do NOT call ULink.dispose() here
  }, []);
  return <YourNavigator />;
}
```

See the [React Native getting-started guide](https://docs.ulink.ly/getting-started/react-native) for full details.

---

## Phase 6 — Verify

### 6a. Run Verification

Run the Ulinkly CLI verification command. Use whichever is available (prefer the zero-install npm form):

```bash
# Zero-install via npm (preferred when Node.js is available):
npx -y @ulinkly/cli verify -v

# Or, if the native binary is installed:
ulink verify -v
```

If neither runs (no Node.js and no native CLI), install the native binary and retry:

```bash
curl -fsSL https://ulink.ly/install.sh | bash
```

### 6b. Parse Results

Read the verification output and present the results:

- **Passing checks** — list them briefly.
- **Failing checks** — list each failure with a clear explanation and offer to fix it.

Common fixable issues:
- Missing entitlements entry → offer to add it (back to Phase 5c)
- Missing intent filter → offer to add it (back to Phase 5c)
- Wrong bundle ID / package name → offer to update dashboard config (back to Phase 5b)
- Domain not verified → remind about DNS propagation

### 6c. Re-verify

After applying fixes, run the verification command again. Repeat until:
- All checks pass, OR
- Only non-fixable items remain (DNS propagation, production keystore not available), OR
- The user chooses to stop

**Items that cannot be fixed immediately** (inform the user):
- DNS propagation for custom domains (can take up to 48 hours)
- Production keystore SHA-256 (only available in CI/CD or release build environment)
- App Store / Play Store association verification (requires published app)

---

## Phase 7 — Summary

Present a clear summary of everything that was configured:

### Remote Configuration (Ulinkly Dashboard)
- Project: `<project name>` (`<project slug>`)
- Domain: `<selected domain>`
- iOS Bundle ID: `<bundle ID>`
- iOS Team ID: `<team ID>`
- Android Package: `<package name>`
- Android SHA-256: `<fingerprint>` (debug)
- URL Scheme: `<scheme>://`

### Local Files Modified
List every file that was created or edited, with a one-line description of the change.

### Next Steps

1. **Create your first deep link** — Go to the [Ulinkly Dashboard](https://app.ulink.ly) and create a link under your project.

   **Query-parameter passthrough** (opt-in per link): set `allowQueryPassthrough: true` on link create/update. When enabled, query params appended to the short URL at click time (e.g. `?orderId=123`) are merged into `data.parameters` alongside any stored params — passthrough values override stored ones on key collision and arrive as strings. Works on direct open and after deferred install; no SDK change required. Useful for one reusable link (e.g. `/orders`) that carries per-entity data without creating a link per entity. Validation: keys `[A-Za-z0-9_-]{1,64}`, ≤ 25 params, ≤ 1024 chars/value, ≤ 4 KB total; `debug` is reserved. See [patterns/query-parameter-passthrough](https://docs.ulink.ly/patterns/query-parameter-passthrough).

2. **Initialize the SDK in your app** — See the [SDK documentation](https://docs.ulink.ly/sdk/quickstart) for initialization code.
3. **Test deep linking** — See the [testing guide](https://docs.ulink.ly/guides/testing-deep-links) for how to test on devices and simulators.

### Re-run Anytime

You can run this setup again at any time to reconfigure or add platforms.
