SDRAM 和 HyperRAM
1.	HyperRAM 和DDR一样都是双边采样的,理论上速率可以达到sdram的2倍,例如对于工作在100Mhz的sdram,如果采用hyperram话可以达到200MB/s,但是瑞萨的SDRAM最高只能跑100M，如果走线不好，对走线比较苛刻，要配置为66.7M；
 
芯片用户手册寄存器是SYSC_NS = 0x8028_0000的16~18bit
 
这个寄存器设置完之后还要SCKCR2这个寄存器的DIVSELSUB = 1；一起配合
 
具体代码是：
 
 
2.	HyperRAM 在跑pn协议栈(1.8版本)的时候压测12天出现死机，和HyperRAM配置参数有关，而SDRAM没有关系；
3.	两个在代码的初始化在
 
4.	
