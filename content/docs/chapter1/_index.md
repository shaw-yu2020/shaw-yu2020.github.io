---
title: 开发环境配置
weight: 1
---

## 开发环境配置

### 推荐编辑器

* Visual Studio Code

历史版本下载地址：

> <https://update.code.visualstudio.com/1.114.0/win32-x64/stable>
> <https://update.code.visualstudio.com/1.114.0/win32-arm64/stable>

推荐设置：

```json
{
    // 关闭自动更新
    "update.mode": "none",
    // 保存时自动格式化
    "editor.formatOnSave": true,
    "editor.formatOnType": true,
    // 辅助线
    "editor.rulers": [
        80,
        100,
        120,
    ],
    // 空格
    "editor.renderWhitespace": "all",
}
```

卸载配置：
* %APPDATA%\Code
* %USERPROFILE%\.vscode
* %USERPROFILE%.vscode-shared

### 推荐根目录 & 环境变量

1. D:\yxx\hugo
2. D:\yxx\uv
