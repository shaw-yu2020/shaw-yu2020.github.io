---
title: 多参数状态方程开发方案
date: 2026-12-09
tags: [blog, post]
bookPostThumbnail: "cover.*"
---

## 1. 计算偏导数

完成偏导数的计算代码，

`t0d0` `t0d1` `t0d2` `t0d3` `t0d4`

`t1d0` `t1d1` `t1d2` `t1d3` `t1d4`

`t2d0` `t2d1` `t2d2` `t2d3` `t2d4`

## 2. 计算热物性

基于偏导数的计算代码，
完成热物性的计算代码。

`p` `cv` `cp` `w`

`s` `u` `h` `g`

## 3. 单相区计算

`TPflash`

## 4. 相平衡计算

1. 一元相平衡：`Tflash` `Pflash`
2. 二元相平衡：`bubble_point` `dew_point` `TPflash`
3. 三元相平衡：`bubble_point` `dew_point`
4. 多元相平衡：`bubble_point` `dew_point`
