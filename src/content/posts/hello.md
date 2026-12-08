---
title: 第一篇：从这里开始
published: 2026-12-08
description: 站点搭好了，先把地基记一下。
tags:
  - 随笔
  - [Pwn]
category: 记录
draft: false
pinned: true
---

站点是今天搭起来的。域名 `u1nk112.xyz` 注册于 2026 年 12 月 8 日，实名审核、NS 指向 Cloudflare、根区委派、HTTPS 证书，一路折腾到能打开为止。

## 这条路是怎么走的

- **框架**：Firefly（Astro 主题），Fork 官方仓库到自己的 GitHub
- **托管**：Cloudflare Workers，连 GitHub 仓库，push 即构建
- **域名**：阿里云注册，NS 改成 Cloudflare 的，等注册局发布委派
- **本地**：Node 22 + pnpm，`pnpm dev` 起在 4321 端口

## 以后写什么

主要是 pwn 和 C 语言的学习记录——踩过的坑、跑通的 exp、看明白的一段反汇编。写得慢一点没关系，能复现就行。

## 备忘

```bash
cd D:\blog
pnpm dev          # 本地预览
git add .
git commit -m "更新"
git push          # 推上去，Cloudflare 自动构建
```

> 这篇是占位用的。改成你自己的第一篇文章，或者直接删掉都行。
