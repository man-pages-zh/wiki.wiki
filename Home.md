## 翻译流程
`groff格式的手册页`->`格式A的源文件`->`翻译好的格式A目标文件`->`翻译好的groff格式的手册页`

### groff格式的手册页
以Debian为例，`manpages-zh`这个软件包包含了不同软件包相关的手册页。有：
1. `coreutils`
2. `procps`
3. ...

每个软件包产生手册页的方案可能都不一样。比如：`coreutils`的手册页是其代码仓库中`help2man`这个脚本从源代码中抽取生成的。使用`man ls`看到的内容和使用`ls --help`看到的内容实际上是一模一样的。我们翻译手册页时可以参考coreutils项目的翻译计划的po文件。完成翻译之后也应该向coreutils项目的翻译反馈。

### groff->A 的自动转换
### 格式A的源文件
### 翻译
### 翻译好的格式A源文件
### A->groff的自动转换

## 翻译计划
`coreutils`, `procps`

## 翻译工具
+ OmegaT
+ ronn
+ man2ronn