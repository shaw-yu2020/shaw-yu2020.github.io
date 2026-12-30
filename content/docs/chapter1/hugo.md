---
title: hugo配置
weight: 10
---

## **Hugo**下载配置

> 官方仓库：<https://github.com/gohugoio/hugo/releases>

> 推荐版本：`hugo_0.173.2_windows-amd64.zip`

## **Hugo**部分命令

+ `hugo server -D`

## **Book**主题配置

> 官方仓库：<https://github.com/alex-shpak/hugo-book>

配置子模块

```bash
git submodule add https://github.com/alex-shpak/hugo-book themes/hugo-book
```

指定子模块

```bash
cd <submodule>
git checkout v0.15.0
```

更新子模块

```bash
git submodule init --recursive
git submodule update --recursive
git submodule status --recursive
```
