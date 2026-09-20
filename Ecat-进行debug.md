Ecat 进行debug
1.	在 ecat 没有进入到 op 的时候，我们可以通过转在线之后在 plc 的常规下勾选使能专家设置会出现 ESC 寄存器，然后去读取应用层状态寄存器(AL status)0x134 的值，如图：
 
 
AL status 寄存器读取上来的值是 0X001D 那么这个值可以在 ecat 代码里面定义一个宏，在 ecatslv.h 文件下定义AL status 寄存器出现错误全部值的宏如图：
 
知道这个宏之后就全局搜索哪里写入的；
2.	也可以通过 plc 的  InoProShop(V1.7.3) 软件的界面错误来看：
 
3.	
