级联失败和 MAC 地址相关
1.	在使用两个阀岛进行级联的时候，发现博途上扫描出来的设备只有一个，那是因为两个阀岛的通信模块的 mac 地址是同一个；
2.	修改 mac 地址的方法：关注 nv_data.c 文件，因为这个文件是保存和读取 mac 地址都在这里，而 hal_data.c 文件的 mac 地址并不是实际使用的；
2.1	设置 mac 地址到协议栈的位置是：
 
2.2	关注获取的位置：
 
修改 mac 地址不能在这里，要进入下面层，因为这里只是表面而已，里面还有一个全局变量需要修改：
 
会从 Bsp_nv_data_restore 函数读取出 mac 地址，而 Bsp_nv_data_store 是保存；读到的mac 地址会保存到 MACaddTemp 变量，这个变量会同时改变形参 MacAddr 和PnpbNvdata.MacAddr；所以如果在上面说在外面改变的话只会修改 MACaddTemp 变量而已，PnpbNvdata.MacAddr 并没有改变；


