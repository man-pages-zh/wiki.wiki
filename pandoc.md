## 从html到markdown
`pandoc -f html -t markdown source.html > target.html`
## 从markdown到groff
首先要写一个模板文件`template`：
```
$if(has-tables)$
.\"t
$endif$
.TH PANDOC 1
$body$
```
这里前三行做什么我(sadhen)不懂。`.TH PANDOC 1`这个是Title,每个文件的Title都是一样的。所以每个文件都要有一个对应的模板文件。这个问题需要解决一下。

`pandoc -f markdown -t man --template=templatefile source.md > manpage.x`