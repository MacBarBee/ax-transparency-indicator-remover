**English** | [简体中文](README.zh-CN.md)

# AX Transparency Indicator Remover

A collection of version-specific workarounds for hiding the macOS AX transparency indicator, labeled **System & App Protection Override**.[^reddit-beta3]

Follow the instructions yourself or ask your AI agent to apply the matching method. This repository currently documents commands rather than providing an installer. Additional methods can be documented as macOS changes.

## Apply with an AI agent

Give your agent this README and the following request:

> Apply the compatible workaround from this README to hide the AX transparency indicator on my Mac. Check my macOS version and build, save the original settings for rollback, apply the documented changes, and verify what you can. Tell me when a restart is needed.

### Instructions for the agent

These instructions are for an agent operating on the user's Mac. Reading or summarizing this file alone is not a request to change settings.

1. **Check compatibility.** Read the local macOS version and build with `sw_vers`. The only documented method currently targets macOS 27.3 Beta 3; the source reports build `26C5056a`. If the local version or build does not match, report that compatibility is unverified and do not automatically apply this method.
2. **Use the user's authorization.** When the user asks you to apply the workaround, carry out the compatible steps without requesting confirmation for each command. Run them as the affected logged-in user, without `sudo`.
3. **Save the original state.** Before writing, record whether each preference below exists and its original value. For `AppAuthorizationRecords`, preserve the `com.apple.accessibility.AXVisualSupportAgent` entry and leave other entries unchanged. Save the record to a local file and tell the user its path. Do not proceed with writes if the original state cannot be recorded reliably.
4. **Apply the documented method.** Follow the numbered steps below, including their restart boundaries. Do not disable SIP, change app permissions, or substitute an undocumented workaround. If a restart is required to continue, explain the next step and resume after the user restarts; do not restart the Mac or quit apps without the user's request.
5. **Verify and report accurately.** Read back the changed preferences. Distinguish saved settings from a visually verified result: successful commands alone do not prove the indicator has disappeared. Report any errors and remaining restart or visual checks; do not claim completion while a required step is pending.
6. **Support rollback.** When asked to undo your changes, restore the recorded values and remove only entries that were originally absent, preserving unrelated settings. The “Restore the indicator” commands below are a general visibility reset, not necessarily an exact restoration of the user's previous state.

## What the indicator looks like

The following screenshots show the indicator as a Live Activity, before applying a workaround.

**Mac without Dynamic Island**

![AX transparency indicator on a Mac without Dynamic Island](ax%20transparency%20indicator%20live%20activity1.png)

**Mac with Dynamic Island**

![AX transparency indicator on a Mac with Dynamic Island](ax%20transparency%20indicator%20live%20activity2.png)

## Available methods

| macOS version | Method | Verification |
| --- | --- | --- |
| 27.3 Beta 3 | [Per-user preferences](#macos-273-beta-3--per-user-preferences) | Reported by the original author; not independently tested here |

Each method applies only to its listed version. Compatibility with later releases is unverified.

## macOS 27.3 Beta 3 — Per-user preferences

Credit: [u/JBMLHHT][reddit-author], [original post in r/MacOSBeta][reddit-post].[^reddit-beta3]

The author reports testing macOS 27.3 (`26C5056a`) on a MacBook Pro with Dynamic Island, with SIP enabled and no `sudo`. The earlier `AX_TRANSPARENCY_INDICATOR` FeatureFlags override is reportedly ignored in Beta 3.[^reddit-beta3]

### 1. Disable the Live Activity

Run in Terminal as your normal user:

```sh
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 0
```

Restart your Mac. The indicator should move to the menu bar.[^reddit-beta3]

### 2. Hide the menu bar item

```sh
defaults write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem Visible Item-0" -bool false
defaults write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0" -bool false
```

Restart again, or quit and reopen the apps that trigger the indicator.[^reddit-beta3]

### Restore the indicator

```sh
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 1
defaults delete com.apple.accessibility.AXVisualSupportAgent "NSStatusItem Visible Item-0"
defaults delete com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0"
```

Restart your Mac to apply the restored settings.

> This hides the indicator; it does not revoke app permissions. Review access in **System Settings → Privacy & Security → System & App Protection Override**.[^reddit-beta3]

## Adding future methods

Keep each workaround in its own version-specific section and add it to the table above. Include:

- The macOS version and build, hardware, and testing status.
- Steps to apply and reverse the change.
- Known limitations and any required privileges.
- A link to the original source and credit to its author.

If a macOS update breaks a method, record that limitation alongside it so readers can distinguish historical instructions from verified options.

Keep the English and [Simplified Chinese](README.zh-CN.md) READMEs synchronized, including commands, compatibility information, agent instructions, and source attribution.

## Sources and credits

[^reddit-beta3]: [u/JBMLHHT][reddit-author], [“macOS 27.3 beta 3+: the AX_TRANSPARENCY_INDICATOR flag no longer works…”][reddit-post], r/MacOSBeta. Commands and reported behavior above are adapted from this post. This README limits the method to Beta 3 pending further verification.

[reddit-author]: https://www.reddit.com/user/JBMLHHT/
[reddit-post]: https://www.reddit.com/r/MacOSBeta/comments/1yalagn/macos_273_beta_3_the_ax_transparency_indicator/
