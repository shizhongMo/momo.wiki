GSD文件学习
1. 在 festo 的阀岛里面分了很多种类的通信模块和阀座，通信模块分了3种：
 
这三个在 GSD 文件的表现是：
 
 
 
 
针对这个我们可以分开模块去看，对于语句会有开始和结束，如开始
<UseableModules>
结束 </UseableModules> 多一个/
而对于阀座我们注意有个过滤：
 
当选择通信模块的时候会将阀座过滤掉；
下面是阀座：
 
这里的阀座很多，所以要找到对应的模块；
 
这里的模块list就是对里面每个模块进行描述的；
下面的一下信息会在博图里面见到
 
 
 
 
 
2. 这个GSD 文件在后面显示分德语和英语：
 
 
这里的变量需要显示的内容看 value，也是博图显示界面，如：
 
Text TextId="PPAR:Diagnose" 是变量，而 Value="Suppress all diagnostics messages"/> 为显示内容；
3. 对于阀座的显示可以使用注释掉不显示或删除掉：
 
这个是 CTEU-PN 通信模块下对应的阀座；所以阀座显示的内容在
<UseableModules> 的下面，如删除掉剩下 VTUB-12
 

4. 备注和内容可以看下面的文件，需要注意下面的文件一个是有备注的，有备注的不能安装在博图会报错，所以多了个没有备注，但是删除了的；
 
5. 博图界面显示和 gsd 文件对于的地方：
 
 
GSD文件夹的图片对于GSD内容：
 
 
这个图片只是显示而已不能点击啥，点击还是靠外面的；
通信模块名字，订货号，说明：
 
 
 
可以看到 IDT_DeviceIdentity 这个变量的值在  Value="CTEU bus coupler for PROFINET IO"/ 定义，所以显示的内容注意看变量最终的赋值是什么；可以知道 GSD 文件的变量是怎么定义的，内容的赋值是怎么样的；
 
 
 
 

 
 
可以看到这个阀座的输出定义两个8bit的数据，并且输出大小为 2字节；而 UseAsBits="true" 表示使用bit表示数据；

下面是通信模块的io循环周期设置：连接在同一个PROFINET网络上的多个从站设备可能需要发送数据的频率并不相同
 
 



GSD 文件作用是：用来描述PROFINET设备的功能，包含工程与设备数据交换相关的数据；通过DAP（Device Access Points-设备访问点）的定义描述整个设备族；描述与模块（Modules）相关的信息，并用于已定义的DAP；

文件命名：GSDML-[架构版本]-[制造商名称]-[设备族名称]-[GSD发布日期].xml，如：GSDML-V2.31-Renesas-TPS1-Template-20170222.xml
GSDML-V2.34-Festo-CTEU-20230915.xml
下面是每个区域解释：
架构版本：该版本标识符必须与文件名GSDML-设备行规-[架构版本].xsd的版本标识符一致；如在 GSD 文件里面定义了：
xsi:schemaLocation="http://www.profibus.com/GSDML/2003/11/DeviceProfile ..\xsd\GSDML-DeviceProfile-V2.31.xsd"

制造商名称：该名称允许使用连字符和空格。为了防止不同的设备制造商生成相同的文件名，推荐使用PNO-ID（VendorID）作为名称中的一部分，但貌似很多厂家都没有接受这种建议，如上面的文件名，直接使用设备族来体现制造商名称和设备，但还是文件名字和设备名有区别，还是推荐使用ProductFamily作为设备族名称；

设备族名称：定义在GSDML中描述的设备族，在该名称中允许使用连字符和空格；
<Family MainFamily="I/O" ProductFamily="Renesas TPS-1 solution board"/>
<Family MainFamily="Valves" ProductFamily="Festo CTEU-PN"/>   这里解释的意思是Valves产品下面包含CTEU-PN设备族；

GSD发布日期：必须以"yyyymmdd"来指定

文件结构：
如文件的编码是 ISO 15745，它规定整个文件：由行规头部（Profile Header）和行规体（Profile Body）组成。
 

根元素：
<ISO15745Profile xmlns="http://www.profibus.com/GSDML/2003/11/DeviceProfile" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.profibus.com/GSDML/2003/11/DeviceProfile ..\xsd\GSDML-DeviceProfile-V2.34.xsd">
...
</ISO15745Profile>
xmlns：表明元素ISO15745Profile的默认命名空间；
xmlns：xsi：表明XSD文件的命名空间；
xsi:schemaLation：指明XSD文件的路径，不同架构版本的xsd路径不同。

行规头部：
规则头以ProfileHeader元素标记，包括了规则的标识、版本、名称、及ISO15745的相关信息，这个一般不怎么会改变，所以没有对具体内容进行说明。
 
行规体： ProfileBody
规则体包含了PROFINET I/O设备（子站）的实际数据，由三个部分组成：
1、Device Identity（设备标识块）：包含了用于确认该设备的标识信息；
2、Device Function（设备功能块）：包含了用于描述设备功能的数据；
3、Application Process（应用过程块）：这是整个通用站描述文件的主要部分，包含了设备访问点列表、模块列表、子模块列表、值列表等PROFINET I/O设备的数据。

设备标识：DeviceIdentity
 
 
VendorID（供应商标识）：16Bit，由制造商向PI协会申请授权；
DeviceID（设备标识）：16Bit，用于IO现场设备的详细区分，由制造商定义，不需要向PI协会申请授权；
InfoText（描述信息）：用于描述产品信息；
VendorName（供应商名字）：可以自己修改，根据公司名字填写。

设备功能：DeviceFunction
 

<!--示例-->
<DeviceFunction>
    <Family MainFamily="I/O" ProductFamily="Renesas TPS-1 solution board"/>
</DeviceFunction>

MainFamily（主系列）：可选项Drives，Encoders，Gateway，I/O，Valves，Sensors；
ProductFamily（产品系列）：可以自己修改。
1.MainFamily-2.VendorName-3.ProductFamily对其进行分组
 

在编写博途界面配置功能原理是将配置的信息每次下载PLC程序的时候会采用连接帧将配置的信息发送到从站，从站接收到之后会调用回调函数，然后在回调函数里面去数据进行实现解析；
编写这个 GSD 文件的时候需要注意
 
TransferSequence值一定要从1开始；而 Index 不一定要从1开始，可以跳着：如图：
 
Length 的大小计算是根据一个功能块里面占用的字节数来决定的，如：
 
这里占用了3个 byte 那么长度为3
ByteOffset的计算也是根据前面多少字节来算的，最开始从0开始：
 
DefaultValue的默认值正常情况下不能采用十六进制，默认采用10进制的，不然报错如图：
 
博途安装编写好的 GSD 文件可能不会显示中文，也有可能显示上次的中文，但是功能是刷新的了，需要关闭博途再打开就好了。不然有时候一些是中文一些是英文：如图：
 
Changeable如果为 true 表示这个字段可以让客户修改，如果为 false就是不能修改，如图：
 



