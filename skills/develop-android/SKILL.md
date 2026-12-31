---
name: develop-android
license: MIT
description: >-
  Use for Android app development, Android tool setup, emulator and device
  tests, and debugging WebXR in Chrome on Android XR. Skip desktop-only web
  work and Google Play planning or store copy.
---

# Develop Android

Follow the project's build, test and installation instructions. On a new machine or after a failure, verify the tools needed for the task from the agent's own session. For a readiness check, cover the project's everyday workflows.

Reuse working tools. Install or reconfigure only on request. Keep machine settings and credentials out of Git. If an optional tool or device is unavailable, run independent checks and say what remains unverified. Report simulation, emulator and physical results separately.

## Check the environment

- **Native builds.** Check `./gradlew --version` and run the project's wrapper tasks. On Windows use `gradlew.bat`. Local builds and unit tests can run without a device, Android CLI or MCP.
- **SDK and emulators.** Use Google's `android-cli` skill when available. Run [Android CLI](https://developer.android.com/tools/agents/android-cli/download) separately with `android info` (`android-cli.exe` on some Windows setups). If the SDK differs from Gradle's, compare `ANDROID_HOME`, `sdk.dir` in `local.properties` and the executables on `PATH` before adding packages in [SDK Manager](https://developer.android.com/studio/intro/update#sdk-manager). Use `android emulator list` to find a target. Verify it boots before reporting it works. For [XR](https://developer.android.com/develop/xr/jetpack-xr-sdk/run/create-avds/xr-headsets-glasses), choose an appropriate system image.
- **Devices.** Use `adb devices -l` from [Platform Tools](https://developer.android.com/tools/releases/platform-tools). Reuse a working Wi-Fi or USB connection. For a new connection, prefer [wireless debugging](https://developer.android.com/tools/adb#connect-to-a-device-over-wi-fi) on a trusted network when supported. For an unauthorized USB device, have the owner approve the debugging prompt. Once the intended target shows `device`, use its exact listed serial with `adb -s SERIAL` for every device command, including cleanup.
- **API questions.** Search [Google Developer Knowledge](https://developers.google.com/knowledge/mcp) anonymously with public terms via `search_documents`. For full pages pass the returned `parent` values in `names` to `get_documents`. Fall back to official documentation if unavailable.

## Codex setup

Check `codex plugin list` and whether this session can load `android-cli`. If [Android Skills](https://github.com/android/skills) is enabled but the skill is missing, check the active profile and installation. The plugin and CLI are separate installs.

When asked to install a missing plugin, skip the first command if `codex plugin marketplace list` already shows `android-skills`.

```sh
codex plugin marketplace add android/skills
codex plugin add android-skills@android-skills
```

Check `codex mcp list`. Add only missing entries needed in the [user configuration](https://developers.openai.com/codex/mcp/) at `~/.codex/config.toml`. [Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp) needs Chrome, Node.js and npm.

```toml
[mcp_servers.google-developer-knowledge]
url = "https://developerknowledge.googleapis.com/mcp"

[mcp_servers.chrome-devtools]
command = "npx"
args = ["-y", "chrome-devtools-mcp@1.17.0", "--isolated", "--no-usage-statistics", "--no-performance-crux"]
startup_timeout_sec = 30
```

After changes restart Codex and verify the affected capabilities. Load the skill, try a documentation query or open the project's preview in isolated desktop Chrome and check the console. A listing alone proves none of these.

## Chrome on Android

Serve the checkout on loopback. For a device preview, [reverse](https://android.googlesource.com/platform/packages/modules/adb/+/refs/heads/main/docs/user/adb.1.md) a device port to the host server port.

```sh
adb -s SERIAL reverse --no-rebind tcp:8000 tcp:8000
```

Open the project's path at `http://localhost:8000` on the device. If occupied, change the first port, device URL and cleanup together. Keep the server port unchanged.

[Remote inspection](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/debugging-android.md) is experimental and exposes browser data and controls. Use an authorized, dedicated test browser. Forward a free host port to its debugging socket.

```sh
adb -s SERIAL forward --no-rebind tcp:9222 localabstract:chrome_devtools_remote
```

Connect a temporary MCP instance using `--wsEndpoint=ws://127.0.0.1:9222/devtools/browser/` in place of `--isolated`. Preserve the desktop configuration.

Remove only mappings you created, e.g. `adb -s SERIAL reverse --remove tcp:8000` and `adb -s SERIAL forward --remove tcp:9222` for those ports.

For WebXR, check the features granted and input sources in the running session. Native support alone cannot establish browser access.
