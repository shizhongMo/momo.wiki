瑞萨芯片不能使用 QSPI 加载程序
1.	在数据手册中，bootrom 里面加载spi flash程序只有一线和8线，没有四线，如图：
 
2.	瑞萨加载程序的方式是通过 bootrom 进行，而到app之后同样的方式，如图：
 
 
虽然使用的是 spi 但是它给用户看到只有拷贝数据，没有调用 spi read flash的操作，看到类似 nor flash的读取；
3.	还有就是想加入 Qspi 在读取代码的前面初始化 Qspi 先，然后再读取，发现初始化 io 引脚的在读取代码的后面
 
4.	要么就要改 boot，在 boot 里面初始化 Qspi 然后到 APP 的时候读取；
