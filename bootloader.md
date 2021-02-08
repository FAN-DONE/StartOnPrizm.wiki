# Bootloader

Bootloader是啥?
==============
简单来说，是Prizm开机(装上电池时)执行的代码，它将初始化各种硬件，然后启动操作系统.<br>
Bootloader位于闪存的开头(0XA0000000)  

怎么写?
======
好吧，我们现在一无所知，但可以看看Prizm官方的bootloader是怎么样的。Prizm计算器给用户的权限很高，对于bootloader可以随意读取甚至擦除。<br>
这且不提，下面我们尝试反汇编bootloader。不过，这个工作是枯燥乏味的。因为我不打算使用任何工具，而是查手册人工翻译。  
下面是读取bootloader的代码，请将它编译为g3a安装到计算器上:  
  
    #include <fxcg/display.h>
    #include <fxcg/keyboard.h>
    #include <fxcg/misc.h>
    #include <fxcg/app.h>
    #include <fxcg/file.h>
    #include <fxcg/heap.h>
    #include <fxcg/rtc.h>
    #include <fxcg/serial.h>
    #include "STRING.h"
    int main() {
	unsigned short* addr = (unsigned short*)0xA0000000;
	int key;
	while (1) {
		locate_OS(1, 1);
		Print_OS(__Itoa__(*(addr++), 16), 0, 0);
		GetKey(&key);
	    }
    }

下面是`STRING.H`的内容：  

     #ifndef STRING_H
     #define STRING_H

     char* __Itoa__(int num, unsigned int radix) {
        int n = num;
        int sign = 0;
        static char buf[36];
        char ind[] = "0123456789ABCDEF";
        char* p = &buf[35];
        *p = '\0';
        if (num < 0) {
            sign = 1;
            n = -num;
        }
        if (n == 0)
            *--p = '0';
        else
            while (n) {
                *--p = ind[n % radix];
                n /= radix;
            }
        if (sign)
            *--p = '-';
        return p;
    }

    
    
    #endif
  

反汇编结果
===========
    0XA0000000  MOV.L @(30,PC),R15    ;0xfd804000->R15
    0XA0000002  MOV.L @(31.PC),R4     ;0x7000f000->R4
    0XA0000004  LDC R4,SR             ;R4->SR
    0XA0000006  MOV.L @(31,PC),R1     ;0xfec10ec1->R1
    0XA0000008  MOV #1,R5             
    0XA000000A  MOV.L @(31,PC),R4     ;0xa4152015->R4
    0XA000000C  MOV #16,R7            
    0XA000000E  MOV.L @(31,PC),R2     ;0x10151315->R2
    
    0XA0000010  SHLL8 R7              ;4096->R7
    0XA0000012  MOV.L @(31,PC),R14    ;0xff001000->R14
    0XA0000014  MOV #255,R6           
    0XA0000016  MOV.L R2,@R1          ;值0x10151315写入地址0xfec10ec1
    0XA0000018  MOV.L R5,@R4          ;值1写入地址0xa4152015
    0XA000001A  MOV 8,R5              
    0XA000001C  MOV.L R7,@(4,R4)      ;值4096写入地址0xA4152025
    0XA000001E  MOV #160,R7           

    0XA0000020  SHLL8 R7              ;40960->R7
    0XA0000022  MOV.L R6,@(6,R4)      ;值255写入地址0xa415202d
    0XA0000024  SHLL16 R7             ;171798691840->R7
    0XA0000026  SHLL8 R5              ;2048->R5
    0XA0000028  MOV.L R5,@(3,R14)     ;值2048写入地址0xFF00100C
    0XA000002A  ADD #51,R14           ;0xFF001033->R14
    0XA000002C  MOV #4,R1             
    0XA000002E  MOV.L @(25,PC),R3     ;0xa0006700->R3

    0XA0000030  JSR @R3               ;跳转到0xa0006700
    0XA0000032  MOV.L R1,@R14         ;值4写入地址0xFF001033
    0XA0000034  MOV.L @(24,PC),R3     ;0xa00069a0->R3
    0XA0000036  JSR @R3               ;跳转到0xa00069a0
    0XA0000038  MOV.W @(11,PC),R3     ;0xa00b->R3
    0XA000003A  MOV.L @(24,PC),R3     ;0xa0006700->R3
    0XA000003C  JSR @R3               ;跳转到0xa0006700
    0XA000003E  MOV.W @(11,PC),R3     ;0xd612->R3

    0XA0000040  MOV.L @(5,R14),R2     ;0xFF001047->R2
    0XA0000042  EXTU.W R2,R0          ;0xFF001047->零扩展->R0
    0XA0000044  TST R0,R0             ;if(R0==0)SR.T=1 else SR.T=0
    0XA0000046  BT 6                  ;if(SR.T==1)跳转到0xa0000056,执行MOV.L @(18,PC),R2 else NOP
    0XA0000048  CMP/EQ #32,R0         ;if(R0==32)SR.T=1 else SR.T=0
    0XA000004A  BT 8                  ;if(SR.T==1)跳转到0xa000005e,执行MOV.L @(16,PC),R2 else NOP
    0XA000004C  MOV.W @(21,PC),R6     ;0xa023->R6
    0XA000004E  CMP/EQ R6,R0          ;if(R0==R6)SR.T=1 else SR.T=0

    0XA0000050  BT 9                  ;if(SR.T==1)跳转到0xa0000066,执行MOV.L @(14,PC),R2 else NOP
    0xA0000052  BRA 11                ;跳转到0xa000006c，执行MOV.L @(16,PC),R3
    0xA0000054  MOV.W @(11,PC),R0     ;0x430b->R0
    0xA0000056  MOV.L @(18,PC),R2     ;(0xa00000a0)->R2
    0xA0000058  MOV.L @(18,PC),R6     ;(0xa00000a4)->R6
    0xA000005A  BRA 7                 ;跳转到0xa000006c,执行MOV.L @(16,PC),R3
    0xA000005C  MOV.L R6,@R2          ;(0xa00000a4)->((0xa00000a0))
    0xA000005E  MOV.L @(16,PC),R2     ;(0xa00000a0)->R2

    0xA0000060  MOV.L @(17,PC),R6     ;(0xa00000a8)->R6
    0xA0000062  BRA 3                 ;跳转到0xa000006c,执行MOV.L @(16,PC),R3
    0xA0000064  MOV.L R6,@R2          ;(0xa00000a8)->((0xa00000a0))
    0xA0000066  MOV.L @(14,PC),R2     ;(0xa00000a0)->R2
    0xA0000068  MOV.L @(16,PC),R6     ;(0xa00000ac)->R6
    0xA000006A  MOV.L R6,@R2          ;(0xa00000ac)->((0xa00000a0))
    0xA000006C  MOV.L @(16,PC),R3     ;(0xa00000b0)->R3
    0xA000006E  JSR @R3               ;跳转到((0xa00000b0))

    0xA0000070  MOV.W @(11,PC),R3     ;0x2015->R3
    0xA0000072  BRA 4091              ;跳转到0xa000206c
    0xA0000074  MOV.W @(251,PC),R15   ;(0xa000026e)->R15
    0XA0000076  BRA 4035              ;跳转到0xa0002000
    0XA0000078  MOV.W @(195,PC),R15   ;(0xa0000202)->R15
    0XA000007A  BRA 35                ;跳转到0xa00000c4
    ...

它做了什么?
=========
通过反汇编可以看出这段代码写入了一些地址，像是初始化某些硬件，做了一些检查，并跳转到操作系统的某处。原谅我是汇编小白，我无法得到更多信息。并且，某些指令看起来很怪，我无法确定是否是反汇编的错误。  

CPU硬件
======
我们将对照着SH7724和SH7730手册，了解CPU的硬件。  
两种芯片均为SH4A架构，但具有的功能不同。  
|              | SH7724                | SH7730                   |  
|:------------:|:---------------------:|:------------------------:|  
|CPU           |Y                      |Y                         |  
|FPU           |Y                      |Y                         |  
|CacheMemory   |Y                      |Y                         |  
|MMU           |Y                      |Y                         |  
|SecondaryCache|Y                      |**N**                     |  
|IL memory     |Y                      |Y                         |  
|SuperHywayBus |Y(64位)                |**N**(32位)                |  
|RS memory     |Y(2KB)                 |**N**                      |  
|INTC          |Y                      |Y                          |  
|BSC           |Y                      |Y                          |  
|DBSC          |Y                      |**N**                      |  
|DMAC          |Y                      |Y                          |  
|CPG           |Y                      |Y                          |  
|RWDT          |Y                      |Y                          |  
|TMU           |Y                      |Y                          |  
|TPU           |Y                      |Y                          |  
|CMT           |Y                      |Y                          |  
|RTC           |Y                      |Y                          |  
|IIC           |Y                      |Y                          |  
|SIOF          |Y                      |Y                          |  
|SCIF          |Y                      |Y                          |  
|SCIFA         |Y                      |Y                          |  
|IrDA          |Y                      |Y                          |  
|KEYSC         |Y                      |**N**                      |  
|ATAPI         |Y                      |**N**                      |  
|USB2.0        |Y                      |**N**                      |  
|VPU           |Y                      |**N**                      |  
|VIO5          |Y                      |**N**                      |  
|2DG           |Y                      |**N**                      |  
|LCDC          |Y                      |**N**                      |  
|UBC           |Y                      |Y                          |  
|H-UDI         |Y                      |Y                          |  
|ADC           |**N**                  |Y                          |  
|DAC           |**N**                  |Y                          |  
|JPU           |Y                      |**N**                      |  
|MERAM         |Y                      |**N**                      |  
|2DDMAC        |Y                      |**N**                      |
|TSIF          |Y                      |**N**                      |
|FSI           |Y                      |**N**                      |
|SPU           |Y                      |**N**                      |
|ETHERMAC      |Y                      |**N**                      |
|MMCIF         |Y                      |**N**                      |
|SDHI          |Y                      |**N**                      |

可以看到，SH7724似乎是为MP3一类的产品设计的，它具有音频,USB,按键,JPG解码和2D图形加速等功能。SH7730几乎是其割阉版。Prizm所采用的定制芯片与SH7724更为相似。  
要启动bootloader，除了重新上电或是触发系统错误外，执行下面代码也能实现:

    __asm__("mov.l .addr,r4\n"
		"jmp @r4\n"
		".addr:\n"
		".long 0x80000000\n");