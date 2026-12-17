# ChatGPT 消息统计

**作者 [TimTian](https://github.com/TimTian1)** · © 2026 TimTian · [源码](https://github.com/TimTian1/chatgpt-stats-macos) · [版权说明](COPYRIGHT.md)

按天统计你在 ChatGPT 发送的消息条数，查看趋势并导出数据。这是一款独立开发的工具，与 OpenAI 无隶属关系。

## 下载安装包

**两个版本选一个即可。** 两者均需桌面版 Chrome 120 或更高版本。

| 使用方式 | 直接下载 | 安装要求 |
| --- | --- | --- |
| 在浏览器里查看统计 | [Chrome 扩展 1.2.6（ZIP）](https://github.com/TimTian1/chatgpt-stats-downloads/releases/download/v1.0.8/ChatGPT-Message-Stats-Chrome-1.2.6.zip) | 无需安装 Mac 应用 |
| 在 Mac 菜单栏查看统计 | [Mac 应用 1.0.8（DMG）](https://github.com/TimTian1/chatgpt-stats-downloads/releases/download/v1.0.8/ChatGPT-Stats-macOS-1.0.8.dmg) | macOS 13 或更高版本，支持 Apple 芯片和 Intel。已内置配套扩展 |

[查看最新发布与更新说明](https://github.com/TimTian1/chatgpt-stats-downloads/releases/latest) · [下载这两个文件的 SHA-256 校验值](https://github.com/TimTian1/chatgpt-stats-downloads/releases/download/v1.0.8/SHA256SUMS.txt)

## 只用 Chrome

1. 将 ZIP 解压到准备长期保留的目录。
2. 在 Chrome 地址栏输入 `chrome://extensions/`，打开「开发者模式」，点击「加载已解压的扩展程序」。
3. 选择包含 `manifest.json` 的 **ChatGPT-Message-Stats** 文件夹。安装后请保留这个文件夹。
4. 在同一个 Chrome 个人资料中登录 [ChatGPT](https://chatgpt.com/)，保持网页打开。点击工具栏上的「ChatGPT 消息统计」，在统计页点击一次「立即同步」。

## 使用 Mac 菜单栏

1. 打开 DMG，将 **ChatGPT Stats** 拖到「应用程序」并从那里打开。应用使用本地签名，未经 Apple 公证，首次打开时 macOS 可能提示无法验证开发者。
2. 在菜单栏打开「连接浏览器」，点击「在 Finder 中显示」，找到 **Chrome Companion** 文件夹。
3. 在 Chrome 的 `chrome://extensions/` 打开「开发者模式」，点击「加载已解压的扩展程序」，选择 **Chrome Companion** 文件夹。无需另外下载 ZIP。
4. 在同一个 Chrome 个人资料中登录 [ChatGPT](https://chatgpt.com/)，保持网页打开，回到菜单栏点击一次「同步」。

## 统计范围与隐私

- 扩展通过已登录的 ChatGPT 网页读取当前账号、当前工作区可访问的历史。统计数据保存在本机。请只在信任的设备上安装。
- 每条可读取的用户消息按 ID 去重。重新生成回复不会增加条数。无法判断属于 Chat 还是 Work 的消息归入 Unknown。
- 首次同步可能分批进行。遇到限流会暂停，无需反复点击同步或刷新网页。临时聊天、已删除或网页不可读取的历史可能缺失，请留意同步状态。
