# Bootloader

Bootloader是啥?
==============
简单来说，是Prizm开机(装上电池时)执行的代码，它将初始化各种硬件，然后启动操作系统.<br>
Bootloader位于闪存的开头(0XA0000000,这也是PC寄存器的初始值)  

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
	    char buf[12];
	    while (1) {
		    __Itoa__(*(addr++), buf, 2);
		    locate_OS(1, 1);
		    Print_OS(buf, 0, 0);
		    GetKey(&key);
	    }
     }

下面是`STRING.H`的内容：  

     #ifndef STRING_H
     #define STRING_H

     char* __Itoa_16__(unsigned int num, char* str) {
        char ind[] = { '0','1','2','3','4','5','6','7','8','9','A','B','C','D','E','F' };
        unsigned n = num;
        while (n) {
            *(str++) = ind[(n & 0xF0000000) >> 28];
            n <<= 4;
        }
        *str = '\0';
        return str;
    }
    char* __Itoa_2__(unsigned int num, char* str) {
        unsigned n = num;
        while (n) {
            *(str++) = (((n & 0x80000000) >> 31) + '0');
            n <<= 1;
        }
        *str = '\0';
        return str;
    }
    char* __Itoa_10__(int num, char* str) {
        int n = num;
        int count = 0;
        int sign = 0;
        char buf[16];
        if (num < 0) {
            sign = 1;
            n = -num;
        }
        while (n) {
            buf[count++] = ((n % 10) + '0');
            n /= 10;
        }
        if (sign == 1) {
            buf[count++] = '-';
        }
        for (int i = (count - 1); i >= 0; --i) {
            *(str++) = buf[i];
        }
        *str = '\0';
        return str;
    }
    char* __Itoa__(int num, char* str, unsigned int radix) {
        char ind[] = "0123456789ABCDEF";
        int n = num;
        int count = 0;
        int sign = 0;
        char buf[36];
        if (num < 0) {
            sign = 1;
            n = -num;
        }
        while (n) {
            buf[count++] = ind[n % radix];
            n /= radix;
        }
        if (sign == 1) {
            buf[count++] = '-';
        }
        for (int i = (count - 1); i >= 0; --i) {
            *(str++) = buf[i];
        }
        *str = '\0';
        return str;
    }
    
    
    #endif
代码的简陋和冗余，请不要见怪。  

反汇编的结果
===========
