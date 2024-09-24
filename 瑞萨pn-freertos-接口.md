1.	目的
本文档主要说明竞品瑞萨rzt2 PN IRT协议栈与RTOS接口、BSP接口。
2.	软硬件环境
CPU：RZ/T2M 32-bit Arm Cortex-R52 
CPU clock frequency：200/400/800 MHz
RTOS: FreeRTOS V10.3.0
profinet_sdk:DKSW 4.7.0
3.	PN协议栈 
  
•	ACP (Acyclic Communication Protocol) 它 能 够 处 理 警 报 事 件 ，在 EDD 与 Context Manager 之 间 快 速 传 输 Buffer_Lock 和 Buffer_Unlock 服务，从而实现协议栈与应用程序之间的周期 IO数据交换。
•	CLRPC (Connectionless Remote Procedure Call) ，相关文件是无连接的远程调用（Connectionless Remote Procedure Call, CLPRC），它能够实现无连接的 PRC 协议传输，并提供与上层 CM 和下层 SOCK 的接口。
•	CM (Context Manager) ，上下文管理器（Context Manager, CM），具有以下的功能：
o	建立并且管理 IO 控制器与 IO 设备之间通信关系，IO 控制器将建立通信关系的请求通过 UDP 和 CLRPC 传输给 IO 设备，由 IO 设备建立通信关系。
o	对配置进行管理，比如模块和子模块的插入；提供与上层协议 IOD 控制程序和下层协议 ACP、 CLRPC 的接口。
③在 ACP 与 Context Manager 之间快速传输 Buffer_Lock 和Buffer_Unlock服务。
•	DCP (Dynamic Configuration Protocol)
•	GSY (Generic Sync Module)
•	IOM (IO buffer Manager)
•	LSAS,SYS(系统适配)
•	MRP (Media Redundancy Protocol)
•	NARE(Name Address Resolution)
•	OHA (Object Handler)
•	PNPB (PN 外围，给application 提供接口，操作PNDV)
•	PNDV(PN 驱动, 通过消息方式和PN 协议栈交换，实现PNPB 需要的功能)
•	POF (Polymeric optical fiber)
•	EDD模块分为以下几种类型：
•	EDDS (Ethernet Device Driver for Standard Ethernet Controller) (RT only, not IRT).
•	EDDP (Ethernet Device Driver for ERTEC 200P)
•	EDDI (Ethernet Device Driver for ERTEC 200/400)

主要分析工作集中在操作系统抽象层(OS Wrap)、板级支持包(BSP Wrap)、网卡驱动(ENIC)。
瑞萨实现的操作系统抽象层(OS Wrap)、板级支持包(BSP Wrap)接口实现主要集中在rzt2_pns_eddp_230113_SourceCode\profinet_sdk\src\pns\rtos目录下。
网卡驱动(ENIC) 集中在文件r_ether_access_rzt2.c、r_ether_switch_profinet_support.c、r_ether_switch_rzt2.c、r_ether_switch_rzt2_ext.c、r_ether_rzt2.c
4.	OS Wrap
PN协议栈对操作系统服务依赖情况如下。
操作系统服务	描述
任务（线程）创建	PN协议栈所有任务创建。
消息队列(阻塞、非阻塞)	PN协议栈中通过消息队列来通讯。
同步互斥	PN协议栈中任务间同步互斥，共享数据保护。
动态内存分配释放	PN协议栈运行过程中处理网络包等对内存分配需求。
定时器	PN协议栈由一个全局定时器驱动运行。
Log接口	调试、错误信息输出。
其他	字符串操作、内存拷贝等等
rzt2_pns_eddp_230113_SourceCode\profinet_sdk\src\pns\rtos\rtos_os.c
1.	  任务管理
静态分配TCB和任务栈，创建时分配TCB 并通过xTaskCreateStatic创建

操作系统服务	LSAS/SYS	FreeRTOS
任务创建	OsCreateThreadExt 
OsCreateThread	xTaskCreateStatic
挂起任务	/	vTaskSuspend
唤醒任务	OsStartThread	vTaskResume
任务通知	OsTaskNotifyTake	xTaskNotifyWait/ulTaskNotifyTake/xTaskNotify
任务优先级		#define TASK_PRIO_ASYNC_TIMER 29
#define TASK_PRIO_OS_TIMER 29
#define TASK_PRIO_APPL_CYCLE_IO 27 
#define TASK_PRIO_EDD 26
#define TASK_PRIO_ORG 28 
#define TASK_PRIO_PNO 25
#define TASK_PRIO_IP_STACK 25
#define TASK_PRIO_POF 25
#define TASK_PRIO_REM 25
#define TASK_PRIO_STARTUP 25
#define TASK_PRIO_TSKMA 25
#define TASK_PRIO_PNPB_OWN_IND 25
#define TASK_PRIO_PNPB 25
#define TASK_PRIO_OS_UDP_SOCKET 25
#define TASK_PRIO_LOW 23
#define TASK_PRIO_PRINT_POST 24
#define TASK_PRIO_NV_DATA 24
#define TASK_PRIO_MAIN 24
#define TASK_PRIO_APPL_CYCLE_IO_LOW 23
#define TASK_PRIO_TRCMEMXT 22
#define TASK_PRIO_IDLE 26
#define TASK_PRIO_EDDP_LL_CTRL 26 
2.	  定时器
执行与posix接口由区别。对于OsAllocTimer创建的定时器，系统层面timeout_callback为OsTimerCallback2，OsTimerCallback2中直接执行OsAllocTimer指定的timeout_callback。
即用户timeout_callback直接执行，无单独任务来执行。
操作系统服务	LSAS/SYS	FreeRTOS
定时器	OsAllocTimer
OsStartTimer
OsStopTimer
OsResetTimer
OsFreeTimer	xTimerCreateStatic
xTimerChangePeriod
xTimerStart
xTimerStop
xTimerReset
获取时间	OsGetTime_us
OsGetTime_ms	xTaskGetTickCount
延时	OsWait_ms 
OsWait_us	vTaskDelay
3.	其他
操作系统服务	LSAS/SYS	FreeRTOS
消息队列(阻塞、非阻塞)	OsCreateMsgQueue	xQueueReceive/ xQueueSend/uxQueueSpacesAvailable
同步互斥	OsEnterX
OsExitX
OsTakeSemB
OsGiveSemB	xSemaphoreCreateRecursiveMutexStatic
临界区	OsEnterShort
OsExitShort	vPortEnterCritical/vPortExitCritical
vPortClearInterruptMask/ulPortSetInterruptMask
动态内存分配释放	OsAlloc
OsFree	pvPortMalloc/vPortFree
Log接口	PNIO_printf	Printf
4.	中断处理
中断向量表
中断优先级
5.	BSP Wrap
Bsp 交互接口:主要抽象出芯片硬件级别的操作接口，以便软栈调用
1.	flash 操作接口
主要用于对data、bakdata、MAC地址分区的数据进行读写擦等操作
1.	初始化接口：PN侧 对flash进行操作前的一些初始化
PNIO_UINT32 OsFlashInit(PNIO_UINT32 FlashAllocSize, PNIO_UINT32 ImageSize)
参数1(输入)：FlashAllocSize：需要使用的flash分区大小，不能超过整个flash的大小并且要大于2* ImageSize（考虑到数据备份分区）
参数2(输入)：ImageSize：实际数据分区大小(实际由NV_DATA_STRUCT结构体大小决定)，
返回值(输出)：初始化成功返回PNIO_OK，失败返回PNIO_NOT_OK
调用流程：唯一的调用点在Bsp_nv_data_init函数中调用一次进行PN软栈侧flash操作前的初始化
实现：
1.	创建flash信号量
2.	从内存池中分配ImageSize大小的内存
3.	指定flash类型：nor/nand
4.	创建Task_OsFlashPost线程
5.	读接口：从flash中 read 数据/备份分区
PNIO_UINT32 OsFlashRead (PNIO_UINT32 FlashPageNum,
PNIO_UINT8* pMemDst8,
PNIO_UINT32 DataSize,
PNIO_UINT32* pError)
参数1(输入)： FlashPageNum：分区索引，data分区是0，bakdata分区是1，不能大于2
参数2(输入)： pMemDst：需要读到哪个内存地址中
参数3(输入)： DataSize ：需要读的大小
参数4(输出)： pError： 出错码返回
返回值(输出)：返回读到的字节数
调用流程：调用点在Bsp_nv_data_init函数中进行两次调用，读取data分区进行校验，通过，用data分区的数据进行启动参数配置；如果不通过，读bakdata区，校验，如果还不通过，用默认参数启动；如果通过用读bakdata区的数据进行启动参数配置并且拷贝bakdata区的数据到data区
实现：根据不同类型的flash，调用芯片级的接口FLASH_READ对分区地址进行读取操作

3.	写接口：写指定数据到对应flash分区地址
PNIO_UINT32 OsFlashProgram(PNIO_VOID(*callback)( PNIO_VOID*, PNIO_UINT32 ),
PNIO_VOID* arg,
PNIO_UINT8* pMemSrc8,
PNIO_UINT32 DataSize,
PNIO_UINT32* pError)
参数1(输入)： callback：写操作回调函数
参数2(输入)： arg：写操作回调函数的传参
参数3(输入)： pMemSrc8：从pMemSrc8获取数据写到flash
参数4(输入)： DataSize ：从pMemSrc8获取数据的大小
参数5(输出)： pError： 出错码返回
返回值(输出)：返回写的字节数
调用流程：调用点在SendToNvDataTask函数中进行调用
实现：对接口参数进行拷贝，通过消息队列发给Task_OsFlashPost处理

4.	擦除接口：对对应分区地址进行擦除
PNIO_UINT32 OsFlashErase(PNIO_UINT32 FlashPageNum,
PNIO_UINT32 DataSize,
PNIO_UINT32* pError)
参数1(输入)： FlashPageNum：分区索引，data分区是0，bakdata分区是1，不能大于2
参数2(输入)： DataSize ：需要读的大小
参数3(输出)： pError： 出错码返回
返回值(输出)：成功返回PNIO_OK，失败返回PNIO_NOT_OK
调用流程：
实现：根据不同类型的flash，调用芯片级的接口FLASH_ERASE对分区地址进行擦除操作

5.	Task_OsFlashPost
实现原理：
循环等待获取TaskID，当数据可达，获取消息队列中对应id的信息。根据传参的标记，来确认是否要更新bakdata区。根据flash类型，调用芯片级的FLASH_ERASE的接口擦除对应分区，在调用芯片级的FLASH_PROGRAM的接口进行数据写入，然后重新读出来对比有没有差异，如果没有差异，执行回调，回复完成写操作。

2.	LED 接口
用于IO数据交互状态的指示，error 发生的告警，启动标记
1.	LED状态获取接口：以led io的索引获取其当前电平
PNIO_UINT32 RZT2_PNS_GetLedStat (int Led) 
参数1(输入)： Led：LED IO索引
返回值(输出)：返回电平值

2.	LED状态设置接口：设置输入电平到对应的LED/IO
int RZT2_PNS_SetLed (int Led, int Val)
参数1(输入)： Led：LED IO索引
参数2(输入)： Val : 电平值 [0,1]
返回值(输出)：成功 PNIO_OK，失败PNIO_NOT_OK

3.	控制闪烁接口：
PNIO_VOID BspLed_StartLedBlink (PNIO_UINT32 frequency)
PNIO_UINT32 RZT2_PNS_GetLedStat (int Led) 
参数1(输入)： Led：LED IO索引
返回值(输出)：返回电平值

4.	LED 初始化：创建BspLed_CtrlTask(led 操控主)任务，分配100ms循环定时器
PNIO_VOID BspLed_InitLedBlink (PNIO_VOID)
参数1(输入)： 无
返回值(输出)：无

5.	开始闪烁接口：
PNIO_VOID BspLed_StartLedBlink (PNIO_UINT32 frequency)
参数1(输入)： frequency：闪烁频率
返回值(输出)：无
6.	停止闪烁接口：
PNIO_VOID BspLed_StopLedBlink (PNIO_VOID)
参数1(输入)： 无
返回值(输出)：无

3.	MAC地址操作
MAC地址的接口主要是获取、添加、删除网卡MAC地址的操作
1.	以端口获取网卡的实际使用的MAC地址:
PNIO_UINT32 Bsp_GetPortMacAddr (PNIO_UINT8* pPortMacAddr, PNIO_UINT32 PortNum)
参数1(输出)： 目的内存地址，用于存储获取到的MAC地址
参数2(输入)： 网口端口号
返回值(输出)：成功 PNIO_OK，失败PNIO_NOT_OK
2.	使能：用于添加一些组播地址 //// irt 还要确认是否有调用
LSA_UINT32 Bsp_MC_Enable (void* pMC_Addr) 
参数1(输入)： pMC_Addr ：MAC地址数组地址指针
返回值(输出)：成功 PNIO_OK，失败PNIO_NOT_OK

3.	禁止：用于删除一些组播地址 // irt 还要确认是否有调用
LSA_UINT32 Bsp_MC_Disable (void* pMC_Addr) 
参数1(输入)： pMC_Addr ：MAC地址数组地址指针
返回值(输出)：成功 PNIO_OK，失败PNIO_NOT_OK

6.	RT
使用EDDS，暂不分析
7.	IRT 交换机接口
