# man 手册页中文翻译计划

## 总述
<a name="synopsis" />
man 手册页作为类 UNIX 系统内置的信息参考手册，其重要性不容忽视。
现在大多数手册页均以英文写成，其中不乏晦涩难懂的专业词汇，不利于中文用户的查阅。

将 man 手册页中文化的努力早已有之，例如 [CMPP](https://github.com/lidaobing/manpages-zh) 和 [LCTT](https://github.com/LCTT/man-pages) 的项目。它们各有特点，但可惜的是两个项目均已无人维护，遗留了大量未完成的工作。
同时，`groff`排版引擎存在先天缺陷，导致中文 man 手册页排版效果一直不佳。
繁杂沉重的翻译工作与不如人意的工作成果可能是导致项目没有进行下去的原因。

本项目希望吸取前辈们的经验教训，比较彻底地解决历史遗留问题，实现低门槛、高效率、高质量、中文友好的手册页翻译与手册页撰写。

* * *

## 目录

 * [手册页的中文排版](手册页的中文排版)
 * [参与已有翻译项目](如何参与翻译)
   * [搭建本机翻译环境](搭建翻译环境)
   * [项目翻译规范](翻译规范)
 * [建立新的翻译项目](如何建立一个翻译项目)

## FAQ
1. 我们的翻译能进入上游，进入各大发行版吗?

* 进入发行版：是的。可以参考[Debian](https://tracker.debian.org/pkg/manpages-zh)、[Red Hat/Fedora](http://rpms.remirepo.net/rpmphp/zoom.php?rpm=man-pages-zh-CN)、[Arch Linux](https://www.archlinux.org/packages/community/any/man-pages-zh/)的软件包页面。
* 进入上游：暂时有困难。需要进行进一步工作。
2. 我更新好这个文档po，等以后英文版有更新，我是不是还得从头开始翻译 ？