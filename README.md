# Develop Android

Find out which Android tools your agent can use and what it actually verified on a device. Use it for native Android projects and WebXR in Chrome on Android XR.

> Check whether my Codex setup is ready to build this app, run it in an emulator and test on my phone. Leave my settings alone.

Expect a build result and separate checks for the SDK, agent tools and targets. An enabled plugin can still leave a skill unavailable.

> My WebXR app works on desktop but the headset shows no hands. Check it in Chrome over Wi-Fi.

Expect the agent to check what the browser granted and distinguish the desktop simulation from headset observations.

> Draft the Google Play listing for my Android XR app.

Leave store work to [Launch Android XR](https://github.com/zenflow/launch-android-xr).

## Require it in a project

Add one line to the [required skills](https://github.com/zenflow/manage-skills#require-skills-in-a-project) in `AGENTS.md`. Keep the project's SDK versions, commands and acceptance checks there.

```markdown
- `zenflow/develop-android` for Android development, Android setup and device testing.
```

One personal installation per host can serve all your projects. The requirement checks availability without installing anything.

## Install

> Use [Manage Skills](https://github.com/zenflow/manage-skills#install) to install `zenflow/develop-android`.

This is a standard [Agent Skills](https://agentskills.io/specification) package. You can also use the [Skills CLI](https://github.com/vercel-labs/skills) directly or upload the [skill ZIP](https://github.com/zenflow/develop-android/releases/latest) to [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

### Optional Android tools

For Codex, start with Google's [Android Skills plugin](https://github.com/android/skills).

> Use Develop Android to check my Codex setup. Install Google's Android Skills plugin if missing. Report any other gaps without changing my setup further.

After restarting Codex, verify it can load the `android-cli` skill. The [Codex setup guide](skills/develop-android/SKILL.md#codex-setup) includes the plugin commands and optional MCP settings for Google Developer Knowledge and Chrome DevTools.

Install [Android CLI](https://developer.android.com/tools/agents/android-cli/download) separately for SDK and emulator management. For device testing over Wi-Fi or USB, get `adb` from [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools).
