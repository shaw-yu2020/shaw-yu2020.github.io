---
title: uv配置
weight: 2
---

## **uv**下载配置

> 官方仓库：<https://github.com/astral-sh/uv/releases>

## **uv**部分命令

* 设置默认**Python**版本：`uv python default 3.14`
* 设置项目**Python**版本：`uv python pin 3.14`
* 初始化：`uv init` & `uv init <project>`
* 添加依赖：`uv add <package>` & `uv add --dev ruff`
* 移除依赖：`uv remove <package>` & `uv remove --dev ruff`
* 清理缓存：`uv cache clean`
* 清理缓存：`rm -r "$(uv python dir)"`
* 清理缓存：`rm -r "$(uv tool dir)"`

## **uv tool**部分命令

* 打印包：`uv tool list`
* 运行包：`uv tool run maturin`
* 安装包：`uv tool install maturin`
* 卸载包：`uv tool uninstall maturin`

## **vsc**配置

安装插件：

* Python
* Pylance | ty
* Ruff

```json
{
    // 设置：python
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
