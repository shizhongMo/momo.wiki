Pn培训总结
主要的内容
 
协议模型
 
分三个通道：
标准通道（标准以太网通道）：
	IEEE 802和IT通信服务:
- LLDP 拓扑发现、ARP、DHCP、ICMP ping
-Web 网页访问设备内置网页、SNMP 网管、TFTP 固件升级、OPC UA、HMI 画面、PLC 和上位机 Socket 通信
	系统上电启动阶段：
-建立 AR/CA(IO 通信关系)、Connect 帧，（AR 和CR和Connect 帧属于PNIO-CM，是把它封装在UDP/IP 中类型是0x0800标准以太网帧 ，创建 InputCR、OutputCR、Record CR、Alarm CR，配套还有 Write、DControl、CControl 这些非周期管理报文，走 IP/UDP 标准通道）；读取 I&M 设备标识信息（UDP/IP）、下载 GSDML 对应的组态参数；协商报警、记录数据通道。（像上电 DCP 分配设备名称、IP；使用DCP 帧类型是0x8892pn帧，它不走标准帧，没有UDP/IP，也就是在mac层之后就交给RT通道了），AR就是相当于建设一条高速公路，里面CR就是高速公路上有多少个通道，每个通道可以跑什么车，这个车就是过程数据还是诊断数据还是非周期数据等；
-还没进入稳定周期 RT 过程数据交换，这一段握手、注册都走标准通道；
	非周期性的服务(读/写:像读写功能码)
- RDREC / WRREC：读写伺服参数、仪表标定、读取详细诊断记录
- 读设备版本、模块信息、故障日志；修改设备参数、触发校准、保存配置；不是每个周期都刷新，按需调用。
	RT通信中的跨子网服务
- 这里指标准通道上基于 IP 封装的跨网段服务：比如跨网段诊断、远程 Web、SNMP、UDP/TCP 封装的非周期服务；部分规范里 RT over UDP 属于可以跨子网的扩展方式，不是常规周期 IO。
	比如像我们的调测和EIP 相关功能也是做这个通道；
实时通道（RT）
原理：二层帧（0x8892 PN帧类型）+ VLAN 优先级插队，绕开 TCP/IP 协议栈，也就是当检测到这个类型pn帧就不走标准通道，而VLAN只是在二层(mac层)给交换机来识别是否优先转发；普通 PHY/交换机大多就能跑，不需要专用 IRT 硬件；有实时性，但网络拥塞时抖动会变大 。所以这个通道走的是0x8892数据帧，不单单是走实时数据，像DCP 非周期也是走这个通道、常规 PN Alarm（报警 CR、报警优先级靠Frame ID 区分： 0xFC01  高优先级报警、 0xFE01  低优先级报警）但报警的建立 AR/Alarm CR 协商阶段：是 UDP/IP（0x0800）标准通道；
那么实时帧和非实时帧都可以走这个通道，那么怎么区分优先级呢？
不是靠 VLAN 标志区分报警帧和周期实时帧；区分靠 PROFINET 帧内部的 Frame ID。VLAN是给交换机做转发插队用的。
-  0x0000~0x00FF ：时间同步 PTCP
-  0x0100~0x7FFF ：IRT（RT Class3）
-  0x8000~0xBBFF ：RT Class2 单播周期 IO，旧表，新表是 class1
-  0xC000~0xFBFF ：RT Class1 单播周期 IO
-  0xFCxx / 0xFExx ：非周期，报警等
-  0xFEFD～0xFEFF ：DCP（Identify、Get、Set）
-  0xFF00~ 0xFFFF ：是保留：
RT_CLASS_1、2、3、RT_CLASS_UDP 是实时通信等级（Real-Time Class）；CC-A/B/C 是一致性类别，二者不要混。
	分配设备地址(使用DCP协议)：
	子网内过程数据交换：
	报警传输：
	时钟同步：
	实时帧的冗余操作：
等实时通过（IRT）

一致性：CC-A/CC-B/CC-C
 
一致性类A（最低标准）可选择支持以下服务:
(1)	RT Class UDP的跨网络RT通信
(2)	快速启动(FSU)
(3)	媒体冗余(MRP)
(4)	共享设备和共享输入
(5)	多播通信(MCR,直接数据通信)
(6)	支持iPar
(7)	PROFINET行规和应用行规
(8)	通过铜缆、光纤电缆或者无线的数据传输
(9)	依据IEEE 802.1AB正确处理邻居探测帧,但不保存

CC-B包含CC-A的功能,增加:
(1)	支持LLDP-MIB(在LLDP-MIB中保存邻居探测帧)
(2)	支持MIBII(标准数据库,管理信息库,引用LLDP-M
(3)	支持SNMP(简单网络管理协议)
注意：支持拓扑识别那么就可以进行设备替换功能；

CC-C
(1)	就是在 CC-C 基础上实现等实时同步功能(RT_Class_3),此时 RT帧是有同步的；

设备模型
 
各个槽
(1)	槽0固定为DAP:设备通信与管理接口(相当于一个协议栈描述支持有多少个网口，支持哪些功能，一个总线接口)
(2)	槽1...n内,可插入I/O模块列表由

GSD文件定义
(1)	每个槽内可定义子槽,子槽内可插入可插入;

I/O子模块,子模块列表由GSD文件定义
(1)	寻址:API+Slot+Subslot三级地址;

应用关系（AR）和 通信关系（CR）
 
(1)	AR (Application Relation):控制器与设备间的通信"容器",由Connect 帧建立,携带发送时钟、看门狗、减载比等通信参数
(2)	CR (Communication Relation):AR内的具体数据通道,一个AR可同时承载多条CR
(3)	IOCR:循环过程数据通道(RT/IRT帧),提供者/消费者模型,输入、输出各一条(就是过程数据的CR);
(4)	记录CR:非周期参数读写通道(Read/Write),用于组态与诊断数据(UDP帧传输)
(5)	报警CR:报警上报与确认通道,分高、低优先级两个队列（Alarm帧传输）
(6)	生命周期:Connect建立→Write参数化→控制器ParEnd→设备Appl Ready→数据交换→Release释放

启动过程：
 
(1)	初始化MAC接口
(2)	启动LLDP：交换邻居信息
(3)	启动Pdev: 分配设备名和IP地址
(4)	系统启动：建立一个AR一级已组态的CR、参数化所有已组态的子模块、控制器参数化结束检查、设备参数化结束检查

系统启动：
 
总结对照表
阶段        	帧名          			方向   				类型
连接建立   Connect.req   				主→从   			Connect
连接建立   Connect.rsp   				从→主   			Connect
参数下发   Write.req / Write.rsp   			主→从 / 从→主   	RPC
参数结束   End_of_Par.req (DControl)   	主→从   			Control
参数结束   End_of_Par.rsp (DControl)   		从→主   			Control
应用就绪   Appl. Ready (CControl.req)   	从→主   			Control
应用就绪   Appl. Ready.rsp (CControl.rsp)   主→从   			Control
周期通信   Input/Output Data   			从→主 / 主→从   	PNIO-PS
(1)	Connect帧:建立一个AR以及组态的CR(IOCR、记录CR、诊断CR…)
(2)	Write帧:参数化所有已组态的子模块：同步参数、环网参数、端口参数、模块参数、功能码写参数；
(3)	Par End帧（参数化结束准备控制过程数据主站给从站control帧）:控制器参数化结束检查
(4)	Appl Ready帧（从站给主站的control帧）:设备参数化结束检查
注意：抓帧的时候其实还没有到周期通信的时候主站和从站也会发过程数据帧，只是这个时候的帧是状态IOPS和IOCS 是bad的不是good的；
实时通信（RT）
 
特点:
(1)	通过缩减通信栈所占用的运行时间,提高过程数据刷新速率。
(2)	通过交换机识别报文优先级并按优先级转发的方式优化数据传输。
(3)	RT实时是软实时(改进协议栈),非实时大数量的数据传输时,会导致实时数据传输出现抖动,影响实时性。

为什么能优先转发是因为帧里面有个 VLAN_ID:
 
看表格里面的帧id会在实时帧直接体现出来，如为0x8000；

可选功能(不影响认证和使用)
第一个可选功能设备替换:基于cc-B做的
 
图中的拓扑（cont1 → switch1 → alpha / delta）和 Alias-Names 表(设备别名表不是设备名表，端口1连接是plc，存有四个设备的别名，其他端口各自存有自己的别名);
注意：新设备带旧名字，主站不会认它，必须先恢复出厂设置（没有设备名和ip，出厂值为空）；
(1)	若现场设备delta发生故障并被替换,替换设备为新机,未分配设备名称，并且不进行PLC程序再次下载和手动分配设备名；
(2)	整个机制的技术核心:交换机每个端口周期性发出 LLDP（链路层发现协议） 帧,帧里带两个关键字段：
- Port id：我是谁的哪个口 → 图中是 port003.switch1
- System Name / 邻居信息：我连的是谁
新 delta 上电后，switch1 的 port003 立刻感知到"有新设备接入了"
设备接入网络后,交换机switch1向新设备发送LLDP帧,LLDP帧中Port id字段为port003.switch1
(3)	新设备接收LLDP帧后,将port003.switch1设置为别名（Alias-Name）
(4)	控制器(contl)循环尝试用之前"delta"的设备名进行通信，但肯定是通信不上的，因为新设备还没有设备名，控制器再按别名点名：DCP Identify 广播"谁是 port003.switch1？" → 新设备发现自己存的别名正是这个，举手应答；之后主站知道这个设备是新的没有设备名那么就通过 DCP Set 写入设备名 "delta"；

第二个可选功能共享设备：基于AR建立多个应用去开发的
 
共享设备下,一个设备可分配给多个控制器，本质是：一台物理 IO 设备，同时被多个控制器（PLC）当作自己的从站使用，各自只访问分配给自己的那部分槽/子槽。不能多个PLC同时访问同个子槽，也就是当这个槽只有一个子槽并且被另外一个PLC控制了，那么就不能被其他PLC控制；
(1)	仅允许一个控制器写访问同一子槽
(2)	多个控制器对不同的槽/子槽进行写访问

通信流程如下:
阶段 1：DCP 阶段（两个 PLC 都要先找到设备）
- 设备只有一个设备名、一个 IP（所有项目里必须完全一致）
- PLC1 和 PLC2 都通过 DCP Identify 找到它，各自建立自己的会话
(1)	控制器1发送Connect、Write、IOC Control、IOD Control帧与设备建立通信,建立的ARNum=1,Connect帧中IOCR中IO数据块有1个,位于槽2子槽1；
Controller 1 建立 AR（ARNum = 1）
PLC1 → Connect Request
  ├─ ARUUID: UUID_A
  ├─ IOCR[0] (Input)  : 1 个 IO 数据块 → Slot 2 / Subslot 1
  ├─ IOCR[1] (Output) : 对应输出
  └─ Alarm CR
← Connect Response (ARNum = 1)
(2)	控制器1发送Connect、Write、IOC Control、IOD Control帧与设备建立通信,建立的ARNum=2,Connect帧中IOCR中IO数据块有2个,分别位于槽2子槽2和槽3子槽2。
Controller 2 建立 AR（ARNum = 2）
PLC2 → Connect Request
  ├─ ARUUID: UUID_B
  ├─ IOCR[0] (Input)  : 2 个 IO 数据块
  │                       ├─ Slot 2 / Subslot 2  ← MSI 副本
  │                       └─ Slot 3 / Subslot 2
  └─ Alarm CR
← Connect Response (ARNum = 2)

第三个可选功能共享输入（被多个控制器读取）
 
原则:多个控制器可以读取在一个槽内的输入模块控制器1可读写槽2子槽1和子槽2的IO数据控制2仅可读访问槽2子槽1和子槽2的IO数据.只有输入是共享的。不能多个控制器去发数据控制IO设备；也就是当使用这个功能就只有 INPUT CR，没有output CR；

通信流程如下:
(1)	控制器1发送Connect、Write、IOC Control、IOD Control帧与设备建立通信,建立的ARNum=1,Connect帧中IOCR中IO数据块有2个,位于槽2子槽1和子槽2
(2)	控制器1发送Connect、Write、IOC Control、IOD Control帧与设备建立通信,建立的ARNum=2,Connect帧中IOCR中IO数据块有2个,分别位于槽2子槽1和子槽2。

第四个可选功能快速启动FSU
 
原理:
(1)	PHY初始化：禁止自动协商和自动交叉工程,链路检查时间约为1ms
(2)	控制器标识周期:默认情况,设备在启动时是被动的,等待时间较长。第一次上电会告诉设备控制器配置了快速启动，设备要准备我第一次上电发给设备的设备名和ip等信息；如果设备支持快速启动,设备第二次一上电才会发DCP.Hello通知控制器(这个hello帧主动告诉PLC我们的设备名和ip，不需要plc去问)
(3)	地址解析：设备中存储地址参数,第二次到第n次启动不在需要地址解析,启动时间可达到500ms

第五个可选功能是 MRP
 
如图：上面环网没有断的时候数据只有一个方向发，另外一个口是堵住的，不会有数据发出来只能接收数据；正常的时候正常输入数据端口会一直发测试帧，堵住的端口会接收这个帧来识别这个帧是不是通的，那么堵住的端口什么时候发数据呢？就是当中间那个设备断开的时候发现网口linkdown了就会告诉PLC，这个时候PLC堵住的端口才正常发送数据，并且收不到测试帧，这个时候主站会告诉所有设备组态发送变化了需要重新学习，所以这个过程是需要时间的，这个就是为什么看门狗要设置200ms的原因；
主站有冗余管理器(RM)
(1)	循环发送测试帧,若RM能收到所有发出的测试帧,环网通道完整,RM的两个端口一个设为"转发模式",一个设备"阻塞模式"。
(2)	在特定的时间没有收到自己发出的测试帧,两个端口切换为"转发模式",并向环中所有的客户机发送"拓扑改变帧",重新学习通信路径
从站冗余客户机
(1)	检测到环路断开,向RM发送"Link Change"帧
(2)	接收到"拓扑改变帧",删除其"过滤表",并将该帧转发到相邻节点。
切换时间200ms,50个设备

第六个可选功能是 MRPD（IRT的环网）
 
有计划重复的媒体冗余MRPD,出现错误事件情况下平稳切
换通信路径,实现过程:
(1)	控制器通过两条通信路径将输出数据发送给设备,因此设备会接收到两个相同的数据帧;
(2)	设备侧通过相同的"周期计数器"和"FramelD"检测出相同的帧;

第七个可选功能是系统冗余
 
两个PLC(主和备份PLC)，为了解决PLC故障和坏了以及瘫痪了等场景；其实也是应用了多个AR，正常只有主PLC 的 AR 进行通信，备份的 PLC 是不用的，当主PLC 坏了，那么备份PLC就切换为主的；这个切换过程也是有时间的，大概是300ms，看门狗也要设置一下为300ms以上；这种冗余将环网冗余和控制器冗余一起实现了；
特性:
(1)	可扩展性:控制器冗余和通信路径冗余
(2)	在错误发生时平稳切换通信路径(300ms)
主(Primary):激活的通信路径
备用(Backup):热备通信路径,在必要时切换为主AR

行规
PROFlenergy(节能行规)
(1)	2009年,Pl研制成PROFlenergy一基于PROFINET的产品能效管理。创新技术PROFlenergy基于PROFINET,无需改变PROFINET标准,利用PROFINET的记录数据服务(非周期通信)进行数据传输。
(2)	PROFlenergy研究目标:能耗设备不仅在空闲(比如,周末、假期)关闭,在短时暂停或非计划暂停时,也能够关闭单个设备部件或整个系统。
这个行规其实是在记录CR里面的(我还没有用过)，传输方式是UDP；

PROFIdrive
(1)	PROFIdrive是基于PROFINET和PROFIBUS的伺服驱动的标准接口,目前伺服IS620FSV660FSV680F已实现AC1、AC3、AC4等应用类。我们阀岛使用非周期其实就是使用这个行规；这个其实也规定了周期数据的行规标准就类似canopen的CIA402的行规一样什么对象字典干什么，当使用这个行规，不管是过程数据还是非周期数据的行规，我们就可以使用博途里面非周期的块和周期的运动控制的块，客户就不需要编程，每家是一样的，换了其他厂家设备直接替换程序不需要改；

PROFIsafe(功能安全行规)
(1)	PROFIsafe重点在于保证安全相关报文的正确传输,国际标准IEC61784-3-3,国家标准GB/T20830。目前伺服SV680F已实现SIL3等级。

认证
 

Pn阀岛案例分享
连接请求帧(Connect request)、写请求帧(Write request)、控制帧(Control request)
(1)	作用：主站发起，建立 Application Relation（AR，应用关系）
(2)	协商：AR UUID、通信参数、报警、周期参数、预期子模块列表、控制器/设备信息。
(3)	流程：控制器发  Connect request ；从站校验通过返回  Connect response 。
(4)	结果：AR 会话正式创建，后续的写参数、控制帧都绑定在这个 AR 上；AR 是整条 PN IO 会话的基础。
(5)	阶段：会话最开始。

Connect Request（连接帧，PNIO‑CM）里的通信参数按 Block 划分：
ARBlockReq（AR 应用关系块）下面是具体参数：
(1)	AR UUID: Application Relation UUID，是 16 字节全局唯一 ID，用来唯一标识一条 AR（应用关系），用于建链、释放、错误关联，不是 FSU 参数 UUID；
 
(2)	AR (相当于网线，不同网线可以传输不同的数据)类型常见有4钟：
IOCARSingle：普通 IO‑Controller 主 AR（常规周期 IO），在帧里面值为1；如图：
 
IOSAR:监控AR，值为6
IOCARSingleUsingRT_CLASS_3：IRT 同步，值为16；
IOCARSR：S2系统冗余 / 动态重组 CiR 用 AR，值为32；
(3)	控制器 MAC
 
(4)	AR 监视参数（AR 看门狗 / 监控超时）: CMI 因子
 
这个时间单位是100ms，所以监控的时长是200*100ms=20s；（协议文档有说）
监控对象：IO Controller（主控/发起方）在 CM 非周期通道上的活动（Write、Read、Control 这类 CM 服务）,不是过程数据交互阶段，过程数据交互阶段有专门的看门狗。
阶段：从站发出 Connect Response 之后、进入周期 IO 数据交换（DATA 状态）之前（参数化、PrmEnd、ApplicationReady 这一段启动流程），
CMDEV 状态： IDLE → STARTUP → DATA → ABORT
如过程是： 
Connect Req → Connect Resp OK（进入 STARTUP）CMI开始监控；
多条 Write Req → Write Resp OK；
Control Req（ParameterEnd）→ 从站校验全部组态、子模块、参数合法，回复 Control Resp OK；
之后：从站应用就绪，发  Control Req ApplicationReady  给控制器；
控制器回复  Control Resp OK ；并且双方成功完成有效周期 IO 帧交换（带合法数据状态），CMDEV 才切到 DATA。接收监控；如图
 
规则：从站 CMSM 状态机在 RUN 状态下，需要持续收到来自控制器有效的 CM 活动报文来刷新定时器；长时间没有收到，就判定 CMI 超时，终止这条 AR。
(5)	一致性类别、可选能力标识（FSU 等）

IOCRBlockReq（周期 IO 通信关系，IOCR(过程数据输入/输出 CR)）
常规：一个 Input IOCRBlockReq + 一个 Output IOCRBlockReq；
 
(1)	CR ID、CR 方向（Provider 生产者/ Consumer消费者）
IOCRReference就是 CR ID
 
IOCRReference根据一个AR里面有多少条CR来排序不同的值，如: Input CR为：1
 
Output CR 为:2
 
但对于Alarm CR、Record CR，是另外独立块（ AlarmCRBlockReq 、PrmServerBlockReq），不和 IOCR 排序一起。
CR 方向（Provider 生产者/ Consumer消费者）：要看 IOCRType是多少；一般就主站为参考点，如
 
 Input CR（0x0001） ：IO 设备是 Provider（生产者）；主站是 Consumer（消费者）
 
Output CR（0x0002）方向 ：IO 主站是 Provider（生产者）；IO 设备是 Consumer（消费者）
(2)	实时类别：RT / IRT / RT-Class-UDP
 
可以从 IOCRProperties: 0x000000002 这个来看是什么实时类型；
(3)	SendClock、Reduction Ratio → 决定周期，CR看门狗和数据保持时间
 
主站发送时钟为：基准时钟是31.23，那么 SendClock = 31.23*32=1ms，这个是RT的最小发送时钟，说明主站可以支持1ms，那么不是说主站按照这个1ms的时钟发送，然后从站按照2ms发送，主站和从站的 input CR 和 output CR 过程数据交互要相互协商的，按照上面协商的结果是2ms进行交互（也就是谁的时间最长就按照谁的为准），也可以改为1ms由从站的手动设置更新时间为1ms
 
从站更新时钟：SendClock × ReductionRatio=32*31.23*2=2ms；
 
从站看门狗时间：3*2=6ms
 
 
看么狗的时间在3个更新时间之后从站还没有接收到主站的 output的数据就报通信故障，保持时间也是一样出现3个更新时间超时之后数据保持；
(4)	Phase 相位
 
 Phase=1 ：相位分配（IRT 才会精细调度相位，但有 Phase 不等于一定是 IRT）
(5)	DataLength 、Sequence 、Frame ID、VLAN PCP 优先级
 
DataLength:为40表示C_SDU数据大小不是指连接帧后面大小只是一个约定值，是后面RT过程数据帧的C_SDU大小，正常的RT帧结构是：
以太网头 → [可选 VLAN] → EtherType(0x8892) → FrameID → RT 头部 → C_SDU（这里就是 DataLength 40 字节） → FCS
如下一个过程数据帧：
 
Frame ID: 值为0x8000，对应实时通信等级，连接帧的时候优先看IOCRProperties是什么等级(上面是RT class2, 过程数据又变为class1了,是因为按照Frame ID为0x8000，按照新表，而上面class2是按照IOCRProperties来的确实的，过程数据没有这个字段只能用Frame ID)，这个Frame ID只是辅助看；我们主站在IOCRBlockReq 中Frame ID使用是保留0xffff，这是保留区域，所以应该是有点小问题的；
Sequence：同IOCR 有多条帧分片时区分顺序；单帧一般为 0; (过程数据小就不需要分片)，同时用于请求响应匹配、乱序和重复检测；如下图 write 帧总共是2450，内容数据是2534字节，那么需要分帧Sequence num:1，抓帧出来会告诉这帧数据和哪一帧的数据是同一帧，并且每帧数据大小会列出来；
 
FrameSendOffset：相位内部再偏移发送时间，全 0xFF 代表没有指定偏移，由主站调度决定，IRT 严格相位场景才会给具体值；
IOCRTagHeader: IOCR 标记头，携带传输模式、VLAN、优先级等属性位，用来判断是 RT1 / IRT / RT-UDP，值为0xc000 表示bit 15–13：User Priority（802.1p 优先级）， 0xC000  最高两位是  11 对应等级是priority = 6，PN RT 常规默认优先级；bit 12：VLAN 标记使能为0不带 VLAN 标签；bit 11–0：VLAN-ID；
IOCRMulticastMACAdd: 00:00:00:00:00:00： MAC 为全 0，表示这条 CR 使用单播，不是组播，组播 MAC 第一个字节最低位 = 1，如01-0E-CF-...开头。
NumberOfAPIs: 1：这条 IOCR 里承载几个 API 组；这里是 1，即只包含 API 0 。
(6)	过程数据长度、数据偏移
组态为：
 
 
 
API: 0x00000000：Application Process Identifier，应用过程标识，是设备里一组子模块/过程数据的顶层编号；绝大多数设备只用 API 0 。
NumberOfIODataObjects: 5：这个 API 下有 5 个 IO 数据对象（真正的过程数据 item），我们槽只有DI 是input CR 的DataObjects(过程数据)，具体如下：
- Slot、Subslot：定位模块和子模块，即 API → Slot → Subslot 模型。
- FrameOffset：该 IO 数据在周期 C_SDU 数据区里的字节偏移，Wireshark 也按周期帧内字节偏移来解析 。
Slot 0的子槽关系: Subslot 0x1 / 0x8000 / 0x8001 / 0x8002  和  Slot 2的子槽： Subslot 0x1 。其中  0x8000～0x8002  这类通常是接口或管理类子模块，不一定是阀岛物理 IO，要对照 GSDML 和 ExpectedSubmodule 确认，Slot 0是给 DAP 用的(Device Access Point，设备访问点)。
NumberOfIOCS: 2：这个 API 下有 2 个 IOCS（Consumer Status，消费者状态项） 。
- Slot、Subslot：对应哪个子模块的消费状态。
- FrameOffset：IOCS 状态字节在 C_SDU 里的位置，不是 IO 数据本身的位置。
整个关系是：
组态是：
 

API 0 = 整台 IPT230（只是 input CR，下面还有 output CR）
├─ Slot 0 = PN 通信口本体（DAP）
│  ├─ 0x0001 = DAP 基础
│  ├─ 0x8000 = 设备/PDEV
│  ├─ 0x8001 = 端口 1
│  └─ 0x8002 = 端口 2
└─ Slot 2 = 插在 2 号位置的阀/IO 模块(这个模块就是 DI 模块)
   └─ 0x0001 = 这个模块的过程数据子模块

Output CR 解释
 
DATAOBJECTS只有两个：就是我们的阀片和DO 模块（OUTPUT）
API 0 = 整台 IPT230（这里只看 Output CR，前面还有 Input CR）
│
├─ Slot 0 = PN 通信口本体（DAP）
│  ├─ 0x0001 = DAP 基础
│  ├─ 0x8000 = 设备/PDEV
│  ├─ 0x8001 = 端口 1
│  └─ 0x8002 = 端口 2
│
└─ Slot 1 = 插在 1 号位置的阀片模块
│  └─ 0x0001 = 这个模块的过程数据子模块
│
└─ Slot 3 = 插在 3 号位置的DO模块
   └─ 0x0001 = 这个模块的过程数据子模块

结合input CR 和 output CR 一起就是我们的组态
整台设备的模型
API 0 = 整台 IPT230
│
├─ Slot 0 = PN 通信口本体（DAP）
│  ├─ 0x0001 = DAP 基础
│  ├─ 0x8000 = 设备 / PDEV
│  ├─ 0x8001 = 端口 1
│  └─ 0x8002 = 端口 2
│
├─ Slot 1 = 1 号阀片模块
│  └─ 0x0001 = 输出过程数据子槽
│
├─ Slot 2 = 2 号 DI 模块
│  └─ 0x0001 = 输入过程数据子槽
│
└─ Slot 3 = 3 号DO模块
   └─ 0x0001 = 输出过程数据子槽

总结：IOCRBlockReq input CR 和 IOCRBlockReq output CR 这两个BlockReq 就是告诉从站组态了什么，组态模块在哪些槽；

PROFINET 模块化模型：API → Slot → Subslot
层级从上到下：
API（应用过程标识） → Slot（槽 / 模块位） → Subslot（子槽，最小数据单元）
API（Application Process Identifier）
- 用来隔离多组独立的应用过程。绝大多数普通设备只用 API = 0。
- 复杂设备可以有多个 API，不同 API 的过程数据、状态项互相独立，各自有自己的 IODataObject、IOPS/IOCS。
- 一条 IOCR 可以包含一个或多个 API（NumberOfAPIs）

Slot（槽）
Slot 对应模块
- 例如：槽 1 放数字量模块、槽 2 放模拟量模块；
- 每个 Slot 可以插入一个模块；模块由 GSD/GSDML 定义；
- 空槽、未插入模块会被主站校验，组态不匹配会报故障。
Subslot（子槽）

Slot 里面再拆成多个 Subslot，是过程数据和状态的最小载体
- 一个模块（Slot）可以有一个或者多个子模块（Subslot）；
- 过程输入 / 输出数据、IOPS、IOCS 都是绑定在 `(Slot, Subslot)` 这个二元组上；
- 常见特殊子槽：`0x8000`、`0x8001`、`0x8002` 一般是设备标识、诊断、接口状态这类标准子模块，不一定是物理 IO。

API = 0
├─ Slot 0（基础模块）
│  ├─ Subslot 0x0001   ：IO 数据对象
│  ├─ Subslot 0x8000   ：标准子模块
│  ├─ Subslot 0x8001   ：标准子模块
│  └─ Subslot 0x8002   ：标准子模块
└─ Slot 2（另一个模块）
   └─ Subslot 0x0001   ：IO 数据对象

配套状态：
API = 0
├─ IOCS：Slot 1, Subslot 0x0001
└─ IOCS：Slot 3, Subslot 0x0001

报文里怎么串联起来
ExpectedSubmoduleBlock：主站告诉从站，我预期哪些 Slot + Subslot要被启用；
IODataObject：把 (Slot,Subslot)绑定到 C_SDU 的 FrameOffset（这条子模块的数据放在周期载荷哪个位置）；
IOPS / IOCS：同样绑定 (Slot,Subslot)，作为该子模块的状态；
IOCR 的 DataLength就是把这个 API 下所有这些数据 + 状态 + 填充加起来的总 C_SDU 长度。
FrameOffset 是 C_SDU 内偏移；

ExpectedSubmoduleBlock
(1)	连接帧告诉从站有多少个槽，像我们有4个（slot0~slot3），slot0 有4个子槽，其他三个就是我们应用添加的，每个只有一个子槽
 
(2)	Slot0 的信息
 
上面的 id 和 numble 数据可以在 GSM 文件里面展现出来；
(3)	Slot1 槽1 就是阀片信息：
 
(4)	Slot2 槽2 就是16BITDI信息
 
(5)	Slot3 槽3 就是16BITDO信
 
总结：将每个槽的信息等进行传输到从站，那么从站到到时候接收和发送过程数据的时候可以按照 C_SDU 的情况进行取数据；


AlarmCRBlockReq（报警 CR）
 
(1)	报警 CR ID 
LocalAlarmReference:就是报警在AR中的CR通道 ID,为0，注意和上面讲 input CR id=1、output CR id=2 是独立的，没有关系，也不存在排序问题；进行CR通信的时候就是用这个标识是什么CR；
什么时候用到报警：这个是一个非周期，如我们过压，组态不一样等就要用到；
(2)	报警传输方式、报警监视参数
报警传输方式：非周期
监控参数：RTATimeoutFactor=1，标识发送出去之后等对方回复 ACK,大约100ms，然后RTARetries = 3：超时后重传次数。超过后仍无 ACK，判 RTA 传输失败，严重时上报 RTA 错误甚至中止 AR；

Record / PrmServerBlockReq（非周期记录通道记录CR）
(1)	非周期读写（Write/Read Record）通道的通信参数

ARFSUBlock（快启动）：告诉从站“本 AR 协商快速启动”，里面嵌套真正的 FSU 参数块
 
BlockType = 0x010B：AR FSU Block，承载这条 AR 的快速启动能力参数。
BlockLength = 32（0x0020）：块体 32 字节，不含 4 字节标准块头；Wireshark 写  Length=32(+4) 。
VersionHigh/Low = 1.0：块版本 1.0。
Padding: 2 byte：2 字节对齐填充，保证后续字段按对齐边界放，无业务含义，解析时跳过。
BlockType = 0x0601：Fast Startup Parameter Block（FSU 参数块）。
BlockLength = 24（0x0018）：内层块体 24 字节，另加 4 字节块头。
Version = 1.0：该参数块版本。
Padding: 2 byte：内层对齐填充。
FSParameterMode: ON（0x00000001）：快速启动模式开启；协议栈/厂商 SDK 里就是  FSParamMode  。
- 0 / 其他值：关闭或普通启动，按标准流程走。
- 1 = ON：启用 FSU，设备复用已保存的链路/IP/组态上下文，缩短上电或重新插入到首帧周期数据的时间（目标 < 500 ms） 。
- FSParameterUUID： e1be7a8d-69c0-1e06-b1be-47e993f62bac 。这是本次 FSU 参数集的 UUID（参数版本/实例标识），不是 AR UUID，也不是 MAC。控制器和设备用它判断：本地保存的 FSU 参数是否还匹配。
- 一致：可复用快速启动缓存。
- 不一致（换 PLC、换组态、改端口/拓扑）：不能直接走快速启动，回退完整标准启动，重新 DCP/ARP/参数化/建链 。

连接帧应答(PNIO-CM 走 UDP 的无连接 DCE/RPC Connect Response)
外层 UDP / RPC
 
Src Port 49155 → Dst Port 56140：这是本次抓包看到的 UDP 端口对
Version: 4：无连接 DCE/RPC（CL RPC）协议版本 4 。
Packet type: Response (2)：RPC 应答 PDU，不是 Request（0），也不是 Fault（3） 。
Seq: 0 / Serial: 0 / Serial High/Low：本次 RPC 序列号/串号字段，用于请求应答匹配。这里都是 0，要和前面 Request 对照。
Flags1: 0x0a（No Fack, Last Fragment）： Last Fragment  表示这是最后一片； No Fack  表示不要求/没有 FACK。
Flags2: 0x00：第二组标志，无特殊置位。
Data Representation: 100000： Little-endian / ASCII / IEEE ，说明字节序和数据表示。

RPC 核心标识(RPC嵌套在UDP中，相当于UDP 里面加了一层RPC，它规定要有应答)
Object UUID： dea00000-6c97-11d1-8271-000101044d 。被调用的 PNIO 对象实例，里面编码了设备/对象相关信息，不是接口 UUID 。
Interface UUID： dea00001-6c97-11d1-8271-00a02442df7d 。这是标准 PNIO Device/CM 接口 UUID，固定代表 PNIO 设备侧接口。
Interface Ver: 1：接口主版本 1，正常。
Activity： 44113518-04c8-1010-98f1-70ca4de1aa02 。DCE/RPC 的 activity ID，用来标识这次客户端 RPC 活动/会话，应和对应 Request 匹配。
Interface Hint / Activity Hint: 0xffff：无额外提示，正常。
Fragment len: 110：本 RPC 分片载荷 110 字节。
Fragment num: 0：分片号 0。
Complete stub data (110 bytes)：重组后的完整 stub 共 110 字节。
Payload stub data (110 bytes)：真正的 PNIO Connect 应答内容在这 110 字节里，DCE/RPC 头只是外壳 。
Auth proto: None (0)：无认证，PNIO CM 通常不做 RPC 认证。

Connect Response 里的 ARBlockRes，说明整条 AR 已经被设备接受
 
顶层 Connect 结果
 
Operation: Connect (0)：本次 RPC 调用是 PNIO CM 的 Connect。
Status: OK：Connect 整体返回成功。
ErrorCode: OK (0x00)：主错误码为 0。
ErrorDecode: OK (0x00)：错误解码为 0，没有附加解码错误。
ErrorCode1: OK (0)、ErrorCode2: OK (0)：两级详细错误码均为 0。
ArgsLength: 90（0x5A）：本次 Connect 响应参数体长度为 90 字节。
MaximumCount: 509：响应可容纳的最大计数值。
Offset: 0：当前数组从偏移 0 开始。
Size / ActualCount: 90：本次实际返回 90 字节，和 ArgsLength 对应。
BlockType = 0x8101：ARBlockRes，即 AR 块响应。请求是 0x0101，响应是 0x8101。
BlockLength = 30（0x1E）：块体 30 字节，另加 4 字节标准块头，所以显示  30(+4) 。
Version = 1.0：AR 块版本。
ARType = IO Controller AR（0x0001）：这是由 IO Controller 建立的标准 IO AR，不是 Supervisor AR 等其他类型。
ARUUID： 627399ec-0248-f349-8acb-5e0f56df3910 ，是这条应用关系的唯一编号，应和前面的 Connect Request 完全对应。
SessionKey = 58540：设备为这条 AR 分配的会话标识。后续 CM 交互可用它关联当前连接。
CMResponderMacAdd = 70:ca:4d:fe:2b:70：这里的 CM Responder 是响应方，也就是 IO Device 的 PN 口 MAC。
CMResponderUDPRTPort = 0x8892：响应方用于 PN RT/RTA 的端口标识，值为 0x8892。这里不要理解成普通 UDP 源端口，它对应 PROFINET EtherType 0x8892。

Input CR 响应
 

Output CR 响应
 
AlarmCR 响应
 

Connect Response 里的  ARServerBlockRes 
可理解为设备侧回给发起方PLC的“对端身份确认块”。
 
BlockType = 0x8106（ARServerBlockRes）：这个块设备回复plc的内容
BlockLength = 16（0x0010）：块体 16 字节，不含 4 字节标准块头，所以 Wireshark 写  16(+4) 。
Version = 1.0：块版本，主版本 1、次版本 0。
StationNameLength = 9（0x0009）：后面的站名有效长度是 9 个字符。
CMInitiatorStationName = ipt230pn1：CM 发起方站名，也就是 PLC/控制器侧在 CM 层使用的 NameOfStation，不是设备自己的名字。(PLC组态的名字)

Write request 帧：作用把一组带地址的数据写进设备：
如下：（如写根据槽和子槽写我们功能码参数）
API / Slot / Subslot：写到哪个对象（接口、模块、子槽、通道）
Index（记录号）：写哪一类数据（接口参数、MRP、模块参数、厂商参数等）
RecordData：具体内容和长度

建 AR 后，PLC 批量下发组态和接口参数：
0xE040 MultipleWrite：一次打包写多项
0x80B0 CombinedObjectContainer：组合对象容器
0x8051 / 0x8052（0/0x8000）：PN 接口的 MRP 等接口配置项
一句话：这些 Write 帧就是PLC写主要是启动参数化；
具体举例下面：

 

IODWriteReqHeader
BlockType = 0x0008：IODWriteReqHeader（写请求头）。
BlockLength = 60（0x3C）：块体 60 字节，另加 4 字节块头，即  60(+4) 。
Version = 1.0：块版本。
SeqNumber = 0：写服务自己的序号（不是 RPC Seq 1）。
ARUUID = 627399ec-...-56df3910：复用前面已建立的同一条 AR，不是新连接。

寻址字段
API = 0xFFFFFFFF
SlotNumber = 0xFFFF
SubslotNumber = 0xFFFF
这里是通配/聚合寻址，配合  Index = 0xE040（MultipleWrite） ，表示这是一次多记录批量写，而不是写某一个固定 API/Slot/Subslot 的单条普通记录。

记录数据
Index = 0xE040（MultipleWrite）：核心标识——批量写多个 record。
RecordDataLength = 1010（0x3F2）：实际记录数据区 1010 字节。
Len:1010（头部摘要）：与上面一致。
Padding = 24 byte：对齐填充，无业务含义。
1074（总参数）≈ 写头 + 1010 记录数据 + 填充/子项结构. 这帧是 CM/Record 类非实时写（WRREC / MultipleWrite 性质）。

外层 IODWriteReqHeader
 
IODWriteReqHeader
Seq:1（写服务序号）：这是写请求自己的序号，不是 RPC Seq。
ARUUID 相同： 627399ec-...-56df3910 ，仍在前面建好的同一条 AR 上。
API = 0x00000000：默认 API。
Slot = 0x0000，Subslot = 0x8000：指向设备的 PN 接口子槽，不是普通阀岛模块槽位。
Index = 0x80B0（CombinedObjectContainer）：组合对象容器写，属于聚合下发，不是单条普通 record。
RecordDataLength = 228（0xE4）：容器内容长度 228 字节， Len:228  对应。
Padding = 24 byte：对齐填充，
上一帧是  0xE040 MultipleWrite  的总大包（1010 字节）；包含（228 字节）无业务含义。

COContainerContent
API = 0、Slot = 0、Subslot = 0x8000：定位到 PN 接口。
Index = 0x8051（PDInterfaceMrpDataCheck for one subslot）：接口 MRP 数据检查项，针对这个接口子槽做 MRP 域参数校验/配置。
BlockHeader： Length=44(+4) ，块体 44 字节，版本 1.0。

PDInterfaceMrpDataCheck
MRP_DomainUUID： c3d687fe-789e-03a1-acdb-e5bfcbbc27b6 ，是工程侧给的 MRP 环网域标识。
MRP_Check = 0x00000000：当前检查控制位全 0。
MediaRedundancyManager = Disable（0x0）：关闭 MRP 管理器诊断检查。
MRP_DomainUUID = Disable the check（0x0）：不强制校验 MRP_DomainUUID 必须匹配。
reserved_1 = 0、reserved_2 = 0x00：保留字段，为 0 正常。

IODWriteRegHeader 的内容就是我们博途里面配置每个模块的功能码参数设置，如图：
 
设置槽为1，子槽为1 的模块的功能码0x2006，子索引为0x18，长度为1，设置值为0的参数

Write response 写响应帧就是对我们具体写入的参数进行响应是否ok？
 

主站发起 Control request 控制帧给从站（PLC 发 Control(4)）
就是DControl帧(Device 被控制（主站指挥从站）),常见说是End_of_Par：主站告诉从站我的参数下发完了，你开始应用吧；
 
SessionKey = 58839：当前 CM 会话号。

整体命令字为ControlCommand=0x0001 ，解析出来：
PrmEnd = 1：核心位，表示 Parameter End,参数结束准备可以进行周期数据交互。
ApplicationReady = 0：这一帧还不是 ApplicationReady。
Release = 0：这一帧还不是 Release。
Done = 0：请求侧不置 Done，Done 通常在设备响应或后续状态中体现。
ReadyForCompanion = 0：伴随 AR 相关位未置。
ReadyForRT Class 3 = 0：这里没有宣告 RT Class 3 就绪，不代表普通 RT Class 1 周期帧已经在跑。
PrmBegin = No PrmBegin (0)：这不是参数开始帧，而是参数结束帧。
这帧只表达一件事：参数写完了，参数化阶段到此结束，不等于已经进入 RUN过程数据跑起来，还要等从站回复是否接受和从站发控制帧给主站。

从站回复主站 Control response 
从站回复DControl.rsp  从站 → 主站   "参数已应用，硬件就绪"
 
解析为 ControlCommand = 0x0008  Done ：
PrmEnd = 0：响应里不再置请求侧的 PrmEnd 位。
ApplicationReady = 0：还没宣告应用就绪。
Release = 0：还没正式 Release。
Done = 1：设备确认 ParameterEnd 已处理完成。
ReadyForCompanion = 0：伴随 AR 未置位。
ReadyForRT Class 3 = 0：这里没有宣告 RT Class 3 就绪。
PrmBegin = 0：不是参数开始。
 
所以含义很明确：设备已经接受并处理完 PLC 下发的参数，回了 ParameterEnd Done。

从站发起 Control request 控制帧给主站（从站 发 Control(4)）
CControl.req   Controller Control Request(控制器被通知)   从站 → 主站   "我已经准备好进行数据通信了"（即 Appl. Ready）
 
ControlCommand = 0x0002：
PrmEnd = 0：不是参数结束
ApplicationReady = 1：核心位，表示应用就绪请求（从站应用层准备ok，等主站回复这帧就可以进行周期数据交互了）
Release = 0：这帧还不是正式 Release
Done = 0：请求侧不置 Done，Done 由设备响应回
ReadyForCompanion = 0
ReadyForRT Class 3 = 0：这里没有宣告 RT Class 3 就绪
PrmBegin = 0：不是参数开始

主站回复从站 Control response 
CControl.rsp | Controller Control Response | 主站 → 从站 | "收到，我们开始周期通信"
 
ControlCommand = 0x0008
解析为  Done ：
PrmEnd = 0
ApplicationReady = 0：响应侧不回置这个请求位
Release = 0：还没有正式 Release
Done = 1：主站已处理并确认 ApplicationReady 请求，并回了 Done。
ReadyForCompanion = 0
ReadyForRT Class 3 = 0
PrmBegin = 0

PNIO-CM 过程数据帧：
下面是 input CR 的，用户槽只有 DI 模块所以展现出一个：
 

下面是 Output CR 的，用户槽4阀片和DO模块所以展现出两个：
 
