xml 文件知识
1.	Xlm 的基本信息,注意在云端可以使用打开方式定位到本地安装的 Altova XMLSpy 2013 工具，如图：
 
打开之后，虽然要点时间
 
从规范知道，ESI(xml)文件是用于描述EtherCAT从站设备信息的描述文件,需要从站的代码、EEPROM存储的信息、主站识别的信息,必须三者一致才能正常使用。


下面是 ecat阀岛的 xml
 
 
2.	数据类型结构规范
DataType组下主要描述数据类型，在定义数据类型时,必须注意与从站软件中所定义的对象类型一致,并且准确的计算数据结构中每一个元素的偏移位置,元素的操作属性、类型,以及整个对象结构大小,如下图示例:。
 
这个数据类型可以自定义的，和c语言的结构体类型一样，然后在对象字典里面使用的时候需要对象字典的格式满足这个类型的；如图是 ecat 阀岛针对每一组功能码进行定义的数据类型：
	 
其中将0x2000的类型DT2000展开之后如图：
 
每个子索引是什么，以及数据大小和偏移是多少，以及读写熟悉等多按照功能写；等下面定义的对象字典的时候按照这个类型直接针对哪个组来定义；
有个SubIdx这个子索引在阀岛中使用的是功能码的子索引加1的方式,而特殊的0子索引不需要加1,也不能删除,这个0表示全部读取;
注意：BitOffs 的值只要间隔大于 BitSize，关键是保证索引和组对上功能码，这个 BitOffs不能前后的bit重叠；
3.	Object(对象字典)
Object组下声明对象定义,类似C语言的变量声明,Object组下声明的对象属性应与DataType中的对应,包括对象大小,偏移量,操作属性,其中有一点需要注意的是,声明默认值时,必须注意DataType定义的元素类型,如果定义的是无符号8位USINT,那么默认值的范围只能在0~0xFF,不允许默认值与所声明的类型不相符,正确示例如下图:
 
DT1A00 类型的子索引0的类型是8，所以数据范围为0~0xff，而下面的对象使用这个类型，定义范围0~4，在0~0xff的范围：
 
0x2000的对象字典使用上面定义的DT2000,那么对象字典为：
 
按照类型中的定义的顺序一个个排序写好包括默认值；
4.	ESI文件版本号规范
ESI文件的版本号由ESI文件中描述的设备名称决定,并且该信息被存放在ESC的
EEPROM中,需要定义一个功能码显示ESI文件的版本号，也就是上电之后，主站将 eeprom 的权限释放之后，从站可以读取 eeprom 中放这个版本号地址，将数据读取出来并且放到对应的功能码显示出来；
如果需要升级ESI文件,需要同时修改ESI文件中的版本号,如下图所示:
 
5.	非slot模式规范
针对单轴设备,或者IO模块类型的设备,采用非slot模式,也就是没有什么曹，如下图:
 
6.	Slot 模式规范
针对多轴设备,必须有两个ESI文件,优先使用带有slot模式的ESI描述文件,除非主
站不支持,才会使用不带slot模式的ESI文件;带有slot模式的ESI文件如下图
 
阀岛的：
 
7.	编写例程
要求在可配置PDO (RxPDO-0x1600,TxPDO-0x1A00)基础上增加一组固定PDO(RxPDO-0x1700,TxPDO-0x1B00)。RxPDO-0x1600,TxPDO-0x1A00组PDO描述如图所示,"Fixed"=0表支持在PLC中增减PDO个数,"Fixed"=1时不支持修改。
Fixed 作用：
0：PDO映射可以更改，即可以删除或添加PDO条目 
1：PDO内容不可配置，即完整的PDO内容是固定的；PDO条目（EntryType）的属性Fixed被覆盖
 
"Fixed"这个值很关键，比如我们在对象字典中并没有定义相关的对象，如没有定义 #0x1A10 对象，那么在过程数据又用这个对象那么就需要将"Fixed"这个值设置为0；还有就定义了对象，那么里面的成员小于我们使用的 pdo，那么也要设置为0；如：
 
而过程数据用到 1A10,那么有：
 
Mandatory 作用
0：PDO赋值可变（例如，对象0x1C12的内容可以改变）
1: PDO 必须分配给默认的 SyncManager
注：如果没有为SyncManager分配默认PDO（参见属性Sm），则不应设置强制位。

"Sm"为数据映射通道,规定在SM2作RxPDO映射,在SM3件TXPDO映射。如阀岛的：
 
索引0x1600,0x1A00对象字典及数据结构在网格视图中的位置,如下图所示:
 
 
而对于阀岛对象字典中只有 TPDO 定义
 
添加PDO:
PDOy具有可修改的属性,即图中"Fixed"为0;PDO固定组和可修改组间具有互斥性,
因此添加"Exclude"互斥列。
GridView界面支持包括不同xml文件之间的复制粘贴,所以"Exclude"列既可以从外
界添加也可以对前面列进行粘贴然后修改名称。
 
 
 
注意事项:
1.添加"Index"功能码得考虑功能码是否为过程数据、有没不有互斥关系;
2.此外,"2st receive PDO",区分Tx与Rx数据,"Name"包含的序号和名称明显不同;
3.另外,"Object"中的"Tpye"和"DataType"中"Name"一一对应,"Type"定义参考ETG2000标准;
4.数据大小'BitSize'务必计算所有子索引数据大小,如下图所示。
 
5."Object"中的"Info"和"DataType"中"SubItem"数据类型的范围一一对方应,下图为"Object"中的"Info"子索引中注意事项。
 
6."Flags"为对象处理的权限,常见内容如下表所示。
Access 是 COE Access Type
ro:只读(默认值)
rw:读写。
wo:只写。

Category 使用对象有 
m:强制
o:可选。
c:有条件的
 

PdoMapping 子项目可以映射为PDO。
t、T:发送PDO。
r、R:接收PDO。
tr、TR、rt、RT:发送或接收PDO。

SafetyMapping子项目可以映射到安全数据或安全参数集中。
si、SI:安全输入。
so、SO:安全输出。
sio、SIO:安全输入或输出。
Sp、SP:安全参数集。

7.如下图所示,"Sm"行的"DefaultSize"要和分配通道PD00组的"BitLen"列大小保
持一致。
 

8.	默认值:无法映射(元素不可用)。数据类型在 Altova XMLSpy 2013 这个工具怎么添加，下面用 0x1B00 为例子添加：下面是 0x1B00 数据类型的：
 
先在0x1B01上右键选择插入元素
 
之后按照 0x1B01 将 0x1B00的元素先填写好：
 
添加 SubItem,其实这个是右键添加子元素然后采用表格的方式添加其他的，因为我们参考0x1B01这个类型，这个类型是一个表格的方式，所以我们添加子元素
 
之后点击上面的表格
 
就有
 
可以进行追加行
 
添加11行之后列的话可以按照添加子元素的方式：
 
添加完之后，将文字按照 0x1B01 复制上来：
 
 Flag 的位置采用添加子元素的方式

 
注意列表里面计算每个成员的时候 SubIndex 000 比较特殊的，一定要有 ，并且偏移是16，bitsize可以是 8bit(0~255)或16bit 的类型，如图：
 
 

下面是 IPT230 开发的 xml 文件
1.	下面是编写完 ipt230 xml 的效果
 
有槽配置solt0~slot9，那么slot9 只能插入 IPT230 48 Valves和IPT230 48 Valves Diagnostic Inputs 两个模块 IPT230 48 Valves 只管输出阀片数据，IPT230 48 Valves Diagnostic Inputs 既有输出阀片的数据又有诊断数据的输入，客户可以根据需求要不要诊断数据；
选中某个槽之后并且点击想加入的模块之后点击变更就可以配置好这个模块在这个槽中，如果不想要这个槽就选中槽点击删除就可以了；
阀片的槽永远放在最后面的的槽，如有两个扩展模块，那么slot0~slot1按照实物的排列从左到右加入对应的槽，然后 slot2 就加入阀片的模块
2.	槽是怎么生成的，如图，在 dc 的同个等级下加入 slot
 
MaxSlotCount 表示有多少个槽，如slot0~slot9为10个，那么这个值就为10
SlotPdoIncrement表示两个连续插槽的PDO起始索引之间的距离，如为16表示16个SlotIndexIncrement之后就是下一个槽的 pdo起始索引，这个在对象字典里面 0Xf000 里面定义好，如：
typedef struct OBJ_STRUCT_PACKED_START {
UINT16 u16SubIndex0; /**< \brief SubIndex0*/
UINT16 u16Moduleindexdistance; /*这个就是模块与模块之间的索引距离*/
UINT16 u16Maximumnumberofmodules; /*支持的模块有多少个如10个slot */
}OBJ_STRUCT_PACKED_END
TOBJF000;
然后使用这个结构体类型定义 sModulardeviceprofile 变量并且初始化为：
PROTO TOBJF000 sModulardeviceprofile
#ifdef
CiA402
={2,0x10,MAX_MOUDLE} //0x10为16，MAX_MOUDLE模块数量宏，为10
#endif
而汇川对 SlotIndexIncrement 下发的16和代码定义的0x10在 ecat 做了处理，因为汇川的功能是按照100大小去划分组的，所以这个0x10相当于100，因为在ipt210中定义了6组的，所以当找到第一组的pdo之后再找下一组pdo就要+100；如图6组的pdo，ipt230要定义10组
 
SlotIndexIncrement表示槽的pdo之间的索引距离，如为1，表示1字节的增量；
IdentifyModuleBy 表示识别模块
DownloadModuleIdentList表示当0：模块标识列表未下载到设备 当为1：在从预操作到安全操作状态变化期间，将模块标识列表0xF030下载到设备
Slot 配置好之后，那么每个模块也要在配置的时候加入 DependOnSlot，不然PDO索引不会根据 slot 的位置进行调整，DependOnSlot 为0：索引未适配，当为1：索引根据设备描述的元素Slots中的插槽号和SlotindexIncrement值进行调整,如图：
 
注意：用于元素模块中的PDO映射条目
3.	模块的编写的时候注意 ModuleIdent的值要统一写是16进制还是10进制，最好每个 id 间隔大点，防止和其他xml文件下的模块的 id 冲突，不然在添加xml之后去配置发现下面报错“System.NullReferenceException:未将对象引用设置到对象的实例。”：当修改模块名字如从 IPT230 48 Valves Diagnostic Inputs修改为 IPT230 48 Valves And 32 Diag Inputs 的时候，那么这个 ModuleIdent 的值要修改为其他值，因为 ModuleIdent 的值已经和 IPT230 48 Valves Diagnostic Inputs 绑定了，而 IPT230 48 Valves And 32 Diag Inputs 新的名字也要和新的 ModuleIdent 绑定，不然不会更新新的模块名或者报错；如：
 
 
每个槽里面的也对应修改
 
注意可以修改 SlotIndexIncrement 的值来进行跳一个组进行映射，如果是out和int的话会先连续然后下一组才跳，如图：
 
 
#x0000104 和 IPT230 48 Valves Diagnostic Inputs 绑定， #x0000098 和 IPT230 48 Valves Diagnostic Inputs 绑定，这里修改 id 那么 slot的地方也要更新；
 
上面的情况还有一种就是模块里面的内容命名的时候和其他模块重名了也会报，如：
 
两个相同，也需要去修改另外的一个 ModuleIdent的值和槽里面的值，不然也会报同样错误；
4.	编写模块的 RxPdo 或 TxPdo 的时候不要加 LcId  1033(表示该区域的元素字符为英语)，不然会出现添加 xml 之后槽位置的模块的全是空的
 
5.	在 ipt 阀岛中必须要 rxpdo 和 txpdo 一起存在才能正常的组态，不然就报没有哪个的错误，如当组态只有 48bit 控制阀片，没有 txpdo 数据的时候，plc 错误信息上报：“2000.01.12 04:12:53 0x10050082 IPT230 A ECT CM 输入PDO配置无效,从站地址(1001),从站AL状态码(16#1E) 1、从站不支持输出PDO对象字典配置数量,调整输入PDO”说输入 pdo 无效，也就是没有 txpdo,组态如图：
 
当只有 txpdo 的时候，注意我们编写 xml 的时候rxpdo 有一个单独放在最开始安装xml 就有一个 SysCtrl，这个 SysCtrl 主要的作用是在 plc 的上位机上显示“EtherCATI/O映射”，如果没有它就没有办法显示，如图：
 
 
而这个rxpdo也是占用一个轴，所以在配置10个solt的时候，要算上这个，代码上的 MAX_AXES_NUM_CFG 和 MAX_PDOASSIGN 配置轴的大小要配置11，而不是10；所以要保证只有 txpdo，xml 文件要先将这个 rxpdo 删除掉，然后直接组态 DI 的数据，然后报错信息是“2000.01.12 04:25:110x10050081 IPT230 A ECT CM
输出PDO配置无效,从站地址(1001),从站AL状态码(16#1D) 1、从站不支持输出PDO对象字典配置数量,调整输出PDO”，可以看出报输出 pdo 数据无效；
答：问了找一金是由于之前 ecat 做报错机制的时候没有完善导致当使用上面的场景的时候在插拔网线会出现不能检测断掉连接的场景；所以可以在 xml 的开头加入两个预留的字段，如图使用的功能地址一样（不能写0），可以主站发送数据从站返回一样的数据：
 
 
6.	在程序进行对象字典定义的时候，像下面的是数值是数据类型的大小，如0x08表示8bit，而0x10表示16bit，0x20 是32bit，而是不是有多少个成员；如下asEntryDesc0xF000的变量用在数据映射中：
OBJCONST TSDOINFOENTRYDESC
OBJMEM asEntryDesc0xF000[3] = {
{DEFTYPE_UNSIGNED8,0x8, ACCESS_READ },
{DEFTYPE_UNSIGNED16, 0x10, ACCESS_READ},
{DEFTYPE_UNSIGNED16, 0x10, ACCESS_READ}};
7.	对象字典的数据映射，也就是应用层和对象字典的数据交互怎么进行：
 
8.	
