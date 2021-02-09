# Bootloader

Bootloader是啥?
==============
简单来说，是Prizm开机(装上电池时)执行的代码，它将初始化各种硬件，然后启动操作系统.<br>
Bootloader位于闪存的开头(0XA0000000,这是PC寄存器的初始值)  

怎么写
=====
由于Prizm所采用的定制芯片资料甚少(在FXCG50上，该CPU型号是SH73050)，我们只能通过反汇编和拆卸来了解。  
已经有人做了这项工作，这是[Graph75 - 0S: 02.05.2201](https://bible.planet-casio.com/yatis/software/OS/OS75_02.05.2201_SH4.asm.txt)系统的反汇编，可以作为参考。  
[Casio编程圣经](https://bible.planet-casio.com/)会是有用的网站。  

