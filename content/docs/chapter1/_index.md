---
title: 开发环境配置
weight: 1
---

## 推荐编辑器

* Visual Studio Code

历史版本下载：

> <https://update.code.visualstudio.com/1.114.0/win32-x64/stable>
> <https://update.code.visualstudio.com/1.150.0/win32-x64/stable>
> <https://update.code.visualstudio.com/1.114.0/win32-arm64/stable>

推荐设置：

```json
{
    // 禁止自动更新
    "update.mode": "none",
    // 禁止人工智能
    "chat.disableAIFeatures": true,
    // 设置：工作区
    "workbench.startupEditor": "none",
    "workbench.layoutControl.enabled": false,
    "workbench.browser.showInTitleBar": false,
    "workbench.browser.openLocalhostLinks": false,
    "workbench.colorTheme": "Visual Studio Dark",
    // 设置：编辑器
    "editor.fontSize": 18, // 字体尺寸
    "editor.wordWrap": "on", // 自动换行
    "editor.wordWrapColumn": 100,
    "editor.renderWhitespace": "all", // 空白字符
    "editor.stickyScroll.enabled": false,
    "editor.formatOnPaste": true,
    "editor.formatOnSave": true,
    "editor.formatOnType": true,
    "editor.rulers": [
        80,
        100,
        120,
    ], // 辅助线
    // 被动设置
    "window.commandCenter": false,
    "scm.repositories.selectionMode": "single",
}
```

卸载：

* %APPDATA%\Code
* %USERPROFILE%\.vscode
* %USERPROFILE%.vscode-shared

## 推荐根目录 & 环境变量

* D:\yxx\bin
