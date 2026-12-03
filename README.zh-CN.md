[English](README.md) | **简体中文**

# AX Transparency Indicator Remover

收集按 macOS 版本区分的 AX 透明度指示器隐藏方案。该指示器的名称为 **System & App Protection Override**。[^reddit-beta3]

你可以自行操作，也可以让 AI agent 应用匹配的方案。目前仓库提供操作命令，尚未提供安装程序。后续可随 macOS 的变化补充其他方案。

## 让 AI agent 帮你操作

把这份 README 交给你的 agent，并附上以下要求：

> 请根据这份 README，为我的 Mac 应用兼容的方案，隐藏 AX 透明度指示器。先检查 macOS 版本和构建号，保存原设置以便恢复，再执行文档中的修改并检查结果。需要重启时请告诉我。

### 给 agent 的执行说明

以下说明面向在用户 Mac 上操作的 agent。仅阅读或总结本文，不代表用户要求修改设置。

1. **检查兼容性。** 使用 `sw_vers` 读取本机 macOS 版本和构建号。目前唯一记录的方案适用于 macOS 27.3 Beta 3；原帖报告的构建号为 `26C5056a`。如果本机版本或构建号不匹配，应说明兼容性未经验证，不要自动应用此方案。
2. **根据用户授权执行。** 用户要求应用方案后，直接完成兼容的操作，无需逐条命令重复确认。以受影响的当前登录用户身份执行，不使用 `sudo`。
3. **保存原始状态。** 修改前，记录下文涉及的每项偏好设置是否存在及其原值。对于 `AppAuthorizationRecords`，保存其中的 `com.apple.accessibility.AXVisualSupportAgent` 条目，保持其他条目不变。将记录保存到本地文件，并告知用户路径。如果无法可靠记录原始状态，不要继续写入。
4. **按文档应用方案。** 按下方编号步骤操作，并遵循步骤之间的重启要求。不要关闭 SIP、修改应用权限或替换成未经记录的方案。如果必须重启才能继续，说明下一步，待用户重启后再恢复操作；未经用户要求，不要自行重启 Mac 或退出应用。
5. **检查并如实报告。** 回读修改后的偏好设置。区分“设置已保存”和“已确认指示器消失”：命令执行成功本身不能证明显示效果已经改变。报告错误以及尚需完成的重启或界面检查；仍有必要步骤未完成时，不要声称已全部完成。
6. **支持撤销。** 用户要求撤销时，恢复记录的原值，仅删除原先不存在的条目，并保留无关设置。下方“恢复指示器”的命令用于重置显示行为，不一定能精确恢复用户操作前的状态。

## 指示器的显示效果

以下截图展示应用隐藏方案之前，指示器作为 Live Activity 显示的效果。

**普通 Mac（不带 Dynamic Island）**

![普通 Mac 上的 AX 透明度指示器](ax%20transparency%20indicator%20live%20activity1.png)

**带 Dynamic Island 的 Mac**

![带 Dynamic Island 的 Mac 上的 AX 透明度指示器](ax%20transparency%20indicator%20live%20activity2.png)

## 可用方案

| macOS 版本 | 方案 | 验证情况 |
| --- | --- | --- |
| 27.3 Beta 3 | [用户级偏好设置](#macos-273-beta-3用户级偏好设置) | 原作者报告有效；本仓库尚未独立验证 |

每种方案仅适用于列出的版本。后续版本的兼容性尚未验证。

## macOS 27.3 Beta 3：用户级偏好设置

来源：[u/JBMLHHT][reddit-author] 发布于 [r/MacOSBeta 的原帖][reddit-post]。[^reddit-beta3]

原作者报告在带 Dynamic Island 的 MacBook Pro 上测试了 macOS 27.3（`26C5056a`），SIP 保持开启，未使用 `sudo`。据原帖描述，之前通过 FeatureFlags 覆盖 `AX_TRANSPARENCY_INDICATOR` 的方法在 Beta 3 中已被忽略。[^reddit-beta3]

### 1. 禁用 Live Activity

以普通用户身份在终端执行：

```sh
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 0
```

重启 Mac。指示器应转移到菜单栏。[^reddit-beta3]

### 2. 隐藏菜单栏图标

```sh
defaults write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem Visible Item-0" -bool false
defaults write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0" -bool false
```

再次重启，或退出并重新打开触发该指示器的应用。[^reddit-beta3]

### 恢复指示器

```sh
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 1
defaults delete com.apple.accessibility.AXVisualSupportAgent "NSStatusItem Visible Item-0"
defaults delete com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0"
```

重启 Mac，使恢复后的设置生效。

> 此方案只隐藏指示器，不会撤销应用权限。你可以在 **System Settings → Privacy & Security → System & App Protection Override** 中检查授权。[^reddit-beta3]

## 添加后续方案

每种方案应放在独立的版本章节中，并加入上方表格。请包含：

- macOS 版本与构建号、硬件和测试状态。
- 应用及撤销修改的步骤。
- 已知限制和所需权限。
- 原始来源链接及作者署名。

如果 macOS 更新导致某个方案失效，请在该方案旁记录限制，方便读者区分历史操作说明和已验证可用的方案。

请保持[英文](README.md)和简体中文 README 同步，包括命令、兼容性信息、agent 执行说明和来源署名。

## 来源与致谢

[^reddit-beta3]: [u/JBMLHHT][reddit-author]，[“macOS 27.3 beta 3+: the AX_TRANSPARENCY_INDICATOR flag no longer works…”][reddit-post]，r/MacOSBeta。上述命令与效果描述整理自该帖。在进一步验证之前，本 README 将此方案的适用范围限定为 Beta 3。

[reddit-author]: https://www.reddit.com/user/JBMLHHT/
[reddit-post]: https://www.reddit.com/r/MacOSBeta/comments/1yalagn/macos_273_beta_3_the_ax_transparency_indicator/
