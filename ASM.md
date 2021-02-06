# SH-4A ASM
我们将为Prizm制作一个操作系统，其中booloader部分必须用到汇编。即使是应用程序开发，内联汇编也会是优化的得力工具。<br>
因此，有必要学习汇编。

汇编指令与CPU密切相关。据PrizmWiki的介绍，Prizm使用的是SH4A架构的定制CPU，但CPU的大部分硬件与SH7724,SH7730等型号CPU相似，除了没有FPU之外。<br>
了解到这点后，就可以开始了。

需要什么？
========
指令手册会是我们的主要工具，这是下载链接:
* [SH-4A Software Manual](https://media.taricorp.net/prizm/SH4A%20Software%20Manual.pdf)
* [SH7724 User's Manual](https://media.taricorp.net/prizm/SH7724%20Hardware%20Manual.pdf)

Prizm基本情况
=======
SH7724是32位CPU，低功耗，精简指令集，适用于嵌入式设备。<br>
在我的FXCG50上，正常情况下CPU频率为116.15MHz，总线频率58.07MHz。自然，无法和现代PC的GHz级别相比。<br>
顺便介绍下内存情况。Prizm具有32MB的ROM(16MB给用户)和2MB的RAM(128KB的堆、512KB的static和堆栈、162KB的显存等)。<br>
这样"抠门"的配置似乎和昂贵的价格不相符，但它仍然可以做到很多事。

汇编
====
* 数据类型
