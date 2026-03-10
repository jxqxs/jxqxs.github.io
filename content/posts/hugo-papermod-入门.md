---
title: "Hugo + PaperMod 搭建个人博客教程"
date: 2026-03-10T10:00:00+08:00
draft: false  # false 表示发布，true 表示草稿
tags: ["Hugo", "PaperMod", "博客搭建"]
categories: ["技术教程"]
summary: "手把手教你用 Hugo 和 PaperMod 主题搭建简约美观的个人博客"
---

## 为什么选择 Hugo + PaperMod？
- Hugo 是静态站点生成器，速度快、易部署；
- PaperMod 主题简约、响应式，适配移动端，无需复杂定制。

## 核心步骤回顾
1. 安装 Hugo Extended 版本；
2. 初始化 Hugo 项目，安装 PaperMod 主题；
3. 配置 config.toml；
4. 创建文章，本地预览，部署上线。

## 本地预览
执行以下命令启动 Hugo 本地服务器：
```bash
hugo server -D