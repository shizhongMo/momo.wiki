调节 bootrom 的参数方式
1.	在每个上层都有个 board_cfg.h 文件，这个文件里面是专门调节 0 里面一些参数，如调节 spi 速度，如下：
 
2.	这些参数在瑞萨的数据手册里面有描述
 
3.	比如调节 bootrom 加载 spi flash 的速度快点，那么看 DUMMY10/ACCESS_SPEED 这个参数，这个参数的描述了调节 spi 的速度可以由两个参数决定
 
找 DIVSELXSPI0 的值(默认为0)，就对比下面的参数
 
将 DUMMY10/ACCESS_SPEED 的值写为 0x00000004 表是用 50M(默认是6，表是12.5M的速度)，当改写 board_cfg.h 的任意一个参数，那么代码 BSP_CFG_CHECK_SUM校验和都要重新算，算的方式是，每个参数分开高低4位，然后再相加；最高可以支持到133M；
4.	
