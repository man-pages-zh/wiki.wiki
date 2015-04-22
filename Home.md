## 可能的翻译方案
`手册页`->`格式A手册页`->`po`->`格式A中文手册页`->`中文手册页`
![流程](http://home.ustc.edu.cn/~sadhen/man_flow.png)

### 手册页
以Debian为例，`manpages-zh`这个软件包包含了不同软件包相关的手册页。有：
1. `coreutils`
2. `procps`
3. ...

每个软件包产生手册页的方案可能都不一样。比如：`coreutils`的手册页是其代码仓库中`help2man`这个脚本从源代码中抽取生成的。使用`man ls`看到的内容和使用`ls --help`看到的内容实际上是一模一样的。我们翻译手册页时可以参考coreutils项目的翻译计划的po文件。完成翻译之后也应该向coreutils项目的翻译反馈。