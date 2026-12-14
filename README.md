# 桥牌研究网站（Hugo + PaperMod 主题，日英中三语）

## 目录

```
hugo.toml                   网站设定（网站名、语言、菜单、公式）
content/ja|en|zh/           三种语言的内容，结构相同
  articles/<文章名>/index.md   每篇文章一个文件夹，图片放同一文件夹
  categories/<分类>/_index.md  分类的显示名称和说明
  about.md / search.md / archives.md
layouts/_shortcodes/        牌型图写法（hand、deal）
layouts/_markup/            公式（构建时用 KaTeX 转成 HTML）
assets/css/extended/        牌型图等追加样式
themes/PaperMod/            博客主题（MIT 许可，已复制进来，不需要另外下载）
.github/workflows/hugo.yml  发布到 GitHub Pages 的自动流程
.gitlab-ci.yml              发布到 GitLab Pages 的自动流程（二选一）
```

## 加一篇文章

在 `content/zh/articles/` 下新建文件夹，例如 `bidding-equilibrium/`，里面放 `index.md`：

```
---
title: "文章标题"
date: 2026-12-20
translationKey: "bidding-equilibrium"
description: "一两句话的摘要"
categories: ["bidding-games"]
tags: ["竞叫", "均衡"]
---
正文……
```

- 日文、英文版放在 `content/ja/...`、`content/en/...` 的同名文件夹，`translationKey` 写同一个值，就能互相切换。只有一种语言也可以。
- 草稿加 `draft: true`，不会发布。

### 分类

| 写在 categories 里 | 中文 | 日文 | 英文 |
|---|---|---|---|
| bidding-games | 叫牌中的博弈 | ビッドのゲーム理論 | Game theory in bidding |
| play-games | 打牌中的博弈 | プレイのゲーム理論 | Game theory in play |
| hand-evaluation | 牌力评估 | ハンド評価 | Hand evaluation |
| misc | 杂记 | 雑記 | Miscellany |

三种语言的文章都写同一个英文代号，显示名称在 `content/<语言>/categories/<代号>/_index.md` 里改。加新分类就多建一个这样的文件夹。标签（tags）直接用各语言的文字写。

### 牌型图

每手牌按 **黑桃.红心.方块.梅花** 写，`T` 表示 10，`x` 表示任意小牌（显示为小写 x，例如 `QTxx.KTx.Axx.xxx`），缺门写 `-`。

残局图（每家不到 13 张）：加 `partial="true"`，例如
`{{< deal n="AK.-.Q.-" e="QJ.-.-.K" s="-.A.-.AQ" w="-.KQ.J.-" partial="true" >}}`。
这时不检查 13 张，只检查给出的各家张数是否相同。

单手牌：

```
{{< hand cards="AK52.KJ3.Q84.A96" title="说明（可省略）" >}}
```

四家牌（可以只写其中几家，例如只写 n 和 s）：

```
{{< deal n="AK52.KJ3.Q84.A96" e="QJ9.QT87.K7.KJ83" s="T843.A9.AJ95.Q52" w="76.6542.T632.T74" dealer="N" vul="None" title="说明" >}}
```

♥♦ 显示为红色，方位名称跟着文章语言变（北东南西 / 北東南西 / N E S W）。一手牌不是 13 张时，构建会给出警告。

### 公式、表格、图

公式：行内 `$...$`，单独一行 `$$...$$`。表格用 Markdown 表格。图片放在文章文件夹里，写 `![说明](figure.png)`。

## 本地预览

```
hugo server
```

打开 http://localhost:1313/ 。

## 上线（还没做，要你确认）

GitHub：新建公开仓库 → 放入本文件夹内容 → Settings → Pages → Source 选 “GitHub Actions” → 推送到 main。

GitLab：新建项目（可以私有）→ Settings → General → Visibility 里打开 Pages，访问权限选 Everyone → 推送到默认分支。

Cloudflare Pages：连接上面的 GitHub 或 GitLab 仓库，构建命令 `hugo build --gc --minify`，输出目录 `public`，环境变量 `HUGO_VERSION=0.171.2`。

用自己的域名时，把 `hugo.toml` 的 `baseURL` 改成该域名。

## 上线前要改

- `hugo.toml`：`params.author`（公开显示的作者名）、三种语言的网站名和首页介绍。
- 三个 `about.md`。
- 删除样例文章 `content/*/articles/sample/`。
