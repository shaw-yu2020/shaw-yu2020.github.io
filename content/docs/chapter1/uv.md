---
title: uv配置
weight: 2
---

## **UV**下载配置

> 官方仓库：<https://github.com/astral-sh/uv/releases>

> 推荐版本：`uv-x86_64-pc-windows-msvc.zip`

**优先**添加**系统**环境变量：

* 缓存目录：`UV_CACHE_DIR` = `"D:\yxx\uv\cache"`
* 工具目录：`UV_TOOL_DIR` = `"D:\yxx\uv\tool"`
* **Python**目录：`UV_PYTHON_INSTALL_DIR` = `"D:\yxx\uv\python"`

## **uv**部分命令

* 初始化：`uv init` & `uv init <project>`
* 添加依赖：`uv add <package>` & `uv add --dev <package>`
* 移除依赖：`uv remove <package>` & `uv remove --dev <package>`
* 清理缓存：`uv cache clean`
* 清理缓存：`rm -r "$(uv tool dir)"`
* 清理缓存：`rm -r "$(uv python dir)"`

## **uv tool**部分命令

* 工具目录：`uv tool dir`
* 工具列表：`uv tool list`
* 运行工具：`uv tool run <package>`
* 安装工具：`uv tool install <package>`
* 卸载工具：`uv tool uninstall <package>`

## **uv python**部分命令

* **Python**目录：`uv python dir`
* **Python**列表：`uv python list`
* 设置项目**Python**版本：`uv python pin 3.14`
* 设置默认**Python**版本：`uv python pin 3.14 --global`

## **VSC**配置

安装插件：

* Python
* Pylance
* Ruff

```json
{
    // 设置：python
    "python.terminal.activateEnvironment": true,
    "python.terminal.activateEnvInCurrentTerminal": true,
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/Scripts/python.exe",
    "[python]": {
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": {
            "source.fixAll": "explicit",
            "source.organizeImports": "explicit"
        },
        "editor.defaultFormatter": "charliermarsh.ruff"
    },
    "[markdown]": {
        "editor.formatOnSave": true,
        "editor.defaultFormatter": "charliermarsh.ruff"
    },
}
```
