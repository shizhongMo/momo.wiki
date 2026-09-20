瑞萨 RZN2L 内存空间的划分
调整内存的原因：在开发 PN 阀岛的时候遇到 PN+LVGL 编译出现内存不足的问题：
 

从 ICF 连接文件可以知道 ROM 区域的范围为：
 
而第二个报错中我们的存储在 flash 的代码量最少 0x126a04 B，这里只有 0x11ff00；所以加大这里的大小，改为：
 

注意：我们使用的是 xspi0 启动才设置这个区域，当选择其他启动根据官方提供的内存区域去修改，并且这里的范围要根据自己使用的 flash 的大小去修改，我们使用的是 16MB 的 spi flash，完全可以随便改；下面是官方对 RZN2L 的内存区域的划分：
 


对于第二个报错，我们需要将一部分的代码和数据放到 ATCM 区域，这个区域大小为 128KB,并且从 map 文件看这个区域的本身的存放数据量并不多，经过查看 map 操作系统内存空间有101KB比较适合放到这个区域里面，加上 lvgl 的显存 10KB,加起来111KB;

修改的方法；
先确认原先操作系统存放在 SYSTEM RAM NOCACHE区域：NOCACHE 区域一共定义2个分别是：
 
这个两个区域 mem 定义如下：
 
我们可以根据 mem 定义的名字来找到在 map 的使用的名字，这个名字也是在 icf 文件定义好的：
 
在 map 中找到如下：
 
 
地址和存储大小以及.o文件这些信息；这个 nocache 区域只有操作系统，所以将这个nocache 的区域删除掉；划分给 system ram的 cache 区域；而另外一个 nocache 是放网络数据的，这个固定，这个数据大小也刚好满足，所以不需要动；将 icf改如下：
 
 
注释掉之前 nocache 的，将 task_stack 代码块放到 ATCM 中；
注意：当前 nocache 区域只有
 
而cache这个区域加上
 
这个区域刚好1.5M的内存

而显存可以在代码里面直接强制制定到 ATCM 中
 
这里的 .LVGL_buffer 要对上 icf 文件 ATCM 中的代码块的名字，这个名字也可以是 .sci_buffer,可以不写 .LVGL_buffer：
 

最终编译出来的各个空间的剩余的大小为：
 
内存的划分为：
 
 
注意：0x3017 0000 地址和 0x1017 0000 地址是同一个地址，只是一个是 nocache 一个是 cache；USER PRG 和 USER DATA 可以修改 icf 的相应位置去划分哪个占用多少。修改中间的位置就好：
 

将.o文件加入到某个空间，如将 lv_common.o 加入到 LDR 中，就写很多地方：
 
 

将1.5M内存的某些模块代码挪到外部 SDRAM 的方法，当前使用 LVGL 的代码为例去做记录(LVGL 的数据区域没有动还是在 SRAM 中)：
1.	先仿照 ICF 文件里面放.o代码文件方式，如下
 
定义两个类似 block出来，并且使用 lv_*.o 通配符来包整个 lvgl 的代码：
 
下面的 init 区域也要增加，因为我们移植的是代码，是只读数据并且这个位置：Initialize manually，表示放在这里的section，都是要手动初始化的。
 
而像下面的.bss段不需要初始化，全为0
 
2.	上面这个两个 block  APP_GRG_RBLOCK 用来将 LVGL代码写到rom 区域的，其实就是 flash，APP_GRG_WBLOCK 是将代码写读到 SDRAM 的，那么有：
 
3.	修改启动文件，主要目的是将上面定义的区域代码加载到 sdram 中：
 
图上的1是初始化 sdram 的，那么定义拷贝lvgl代码到sdram的函数bsp_copy_sdram要在初始化 sdram 之后；
4.	bsp_copy_sdram 的实现：
 
这些 block 要在下面包含
 
函数里面 dst 减去(0x20000000 >>2 )目的是将flash的代码直接拷贝放到sdram 中的nocache区域
 
将 lvgl 划分出来之后sram 的1.5M区域剩下的空间为：114.6KB
 
在 map 查找可以看到lv文件已经在 sdram 的cache区域，注意 0x70000000 和 0x50000000的地址一个是 cache 一个是nocache；
 
1.5 M区域不在区分代码区和数据，整个区域由编译器来进行分配：
 
定义的 SRAM_CACHE_region 包含上面的范围：
 
然后将之前空间的划分注释掉，SRAM_CACHE_region直接包含代码区和数据区：
 
这样就不需要像之前调了。
