## manpages翻译计划
### 翻译
参与的人越多越好。细则可以了解一下开源社区i18n团队的方案。

请直接翻译：
[coreutils-po](https://github.com/man-pages-zh/coreutils-po)

### 排版算法
如果你的发行版的groff的版本低于`1.22.4`，请先添加`zh.tmac`（见下面）。

然后只须在一个翻译好的手册页的第一行写上`. mso zh.tmac`。当然，不需要你手动去写，这些活交给脚本批量搞定就可以了。请尽量专注于翻译的质量。

这句话的意思就是将`zh.tmac`这个文件的所有内容包含到现在的文档中，相当于C语言的include。

#### 添加文件`zh.tmac`
文件的内容如下，文件的路径为`/usr/share/groff/1.22.3/tmac`。其中`1.22.3`是你系统中groff的版本号。
```
.\" -*- mode: nroff; coding: utf-8; -*-
.\"
.\" Chinese localization for groff
.\"
.\" Copyright (C) 2015  Free Software Foundation, Inc.
.\"   Written by Darcy SHEN <sadhen1992@gmail.com>
.\"   using `ja.tmac' as a template
.\"
.\" This file is part of groff.
.\"
.\" groff is free software; you can redistribute it and/or modify it under
.\" the terms of the GNU General Public License as published by the Free
.\" Software Foundation, either version 3 of the License, or
.\" (at your option) any later version.
.\"
.\" groff is distributed in the hope that it will be useful, but WITHOUT ANY
.\" WARRANTY; without even the implied warranty of MERCHANTABILITY or
.\" FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License
.\" for more details.
.\"
.\" You should have received a copy of the GNU General Public License
.\" along with this program. If not, see <http://www.gnu.org/licenses/>.
.\"
.\" Please send comments to groff@gnu.org.
.
.
.\" The following rules work for both zh_CN and zh_TW.
.
.\" Locale string
.
.ds locale chinese\"
.
.
.class [CJKprepunct] \
  , : ; > } \
  \[u2026] \[u201D] \
  \[u3001] \[u3002] \[u3009] \[u300B] \[u300D] \[u300F] \[u3011] \
  \[uFF01] \[uFF09] \[uFF0C] \[uFF1A] \[uFF1B] \[uFF1F]
.class [CJKpostpunct] \
  \[u201C] \[u3008] \[u300A] \[u300C] \[u300E] \[u3010] \[uFF08]
.
.\" Chinese glyphs.
.class [CJKnormal] \
  \[u4E00]-\[u9FFF]
.
.cflags 128 \C'[CJKprepunct]'
.cflags 266 \C'[CJKpostpunct]'
.cflags 512 \C'[CJKnormal]'
```