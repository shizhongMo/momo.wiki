<!--用来声明xml的基本属性,用来指挥解析引擎如何去解析当前xml
通常一个xml都要包含并且只能包含一个文档声明
xml的文档必须在整个xml的最前面,在文档声明之前不能有任何内容-->
<?xml version="1.0" encoding="iso-8859-1"?>  <!-- 这一句相当于处理指令：用来指挥解析引擎如何解析XML文档内容 --version是必须存在的属性,表明当前xml所遵循规范的版本,目前位置都写1.0就可以了 --encoding 用来引擎在解析xml时使用的编码,一定要保证xml格式的数据在保存时使用的编码和解析时使用的编码必须一致,才不会有乱码问题-->
<!-- edited with Notepad++ by Olaf Westrik (Festo AG & Co. KG)
元素的定义
<元素名称 属性名称=“属性的值">
</元素名称>
如：<ProfileIdentification>PROFINET Device Profile</ProfileIdentification>

xsi:schemaLocation (架构版本：该版本标识符必须与文件名GSDML-设备行规-[架构版本].xsd的版本标识符一致；)

GSD文件主要组成结构
PROFINET设备GSD文件一般包括以下内容：
(1)总线接口(DAP=Device Access Point)；
(2)所有可能的模块和子模块(Module／Submodule)，以及模块参数；
(3)模块和子模块可用的槽和子槽(slots／Subslots)；
(4)诊断信息(Diagnosis)。
-->
<ISO15745Profile xmlns="http://www.profibus.com/GSDML/2003/11/DeviceProfile" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.profibus.com/GSDML/2003/11/DeviceProfile ..\xsd\GSDML-DeviceProfile-V2.34.xsd">
    <ProfileHeader>  <!--GSD文件一定是模块化，这个是 Profile 的头(行规头部)，后面肯定有个 /ProfileHeader 结束的头，/就是结束标志,规则头以 ProfileHeader 元素标记，包括了规则的标识、版本、名称、及ISO15745的相关信息，这个一般不怎么会改变，所以没有对具体内容进行说明。-->
        <ProfileIdentification>PROFINET Device Profile</ProfileIdentification>
        <ProfileRevision>1.00</ProfileRevision>
        <ProfileName>Device Profile for PROFINET Devices</ProfileName>
        <ProfileSource>PROFIBUS Nutzerorganisation e. V. (PNO)</ProfileSource>
        <ProfileClassID>Device</ProfileClassID>
        <ISO15745Reference>
            <ISO15745Part>4</ISO15745Part>
            <ISO15745Edition>1</ISO15745Edition>
            <ProfileTechnology>GSDML</ProfileTechnology>
        </ISO15745Reference>
    </ProfileHeader>	<!--//	/ProfileHeader 模块结束 -->
    <ProfileBody>		<!--// 这里是 profile 身体，下面肯定有结束-->
        <DeviceIdentity VendorID="0x014D" DeviceID="0x0103"> <!--VendorID 是设备厂家成为PI会员时申请到的唯一厂商标识，每个设备厂家均应使用合法的VendorID，已经注册的VendorID可在网站查询https://www.profibus.com/IM/Man_ID_Table.xml-->
            <InfoText TextId="IDT_DeviceIdentity"/>				<!-- IDT_DeviceIdentity 变量的值为 Value="CTEU bus coupler for PROFINET IO" -->
            <VendorName Value="Festo AG &amp; Co. KG"/>			<!--公司和阀相关的列表-->
        </DeviceIdentity>
        <DeviceFunction>	<!-- 设备功能 Family 这个标号然后携带属性（元素）来描述 下面这句话的意思是，Valves阀岛，而这个阀岛由 Festo 制造，并且这个设备具体为 CTEU-PN -->
            <Family MainFamily="Valves" ProductFamily="Festo CTEU-PN"/>	<!--Valves 是产品同一个产品有很多厂商制造的，然再到具体 VendorName 厂商，ProductFamily 指具体的产品设备，1.MainFamily-2.VendorName-3.ProductFamily对其进行分组 -->
        </DeviceFunction>
        <ApplicationProcess>
            <DeviceAccessPointList> <!-- DeviceAccessPointList 为设备访问点列表（DAP） -->
				<!--DeviceAccessPointItem 为设备访问点项(像分布式I/O的接口模块，分很多接口模块)，PhysicalSlots="0..2" 表示槽，0表示通信模块的槽，1~2为子槽给阀座用的，MinDeviceInterval="32"为31.25us的32倍数表示1ms的循环周期，要是31.25us的次方
				FixedInSlots： 使用该关键词的Module必须插入到设备中的固定槽位，在设备组态时默认插入到槽位中，用户不可手动修改；
				PNIO_Version：PROFINET设备实现所基于的 PROFINET 版本。当前最新版本为 V2.3。设备必须符合 DAP 声明的特定PN IO 版本的要求。
				ModuleIdentNumber：包含用于识别的模块标识号。值“0x0”是保留的。识别号唯一性。
				MinDeviceInterval：规定设备发送循环IO数据的最小时间间隔，时基31．25uS。例如MinDeviceInterval=32意味着设备可以每lms发送／接收数据。
				AddressAssignment：支持的地址分配方法，如：DCP、DHCP、LOCAL。
				IOConfigData：规定最大输入输出数据长度。DAP包含关于接口和端口的若干子模块：
				SubslotNumber=0x8000 代表总线接口，规定以下重要属性
				一Supports Realtime Classes：支持的RT类，如RT—Class—l、RT—Class一3
				一Supported Protocols：支持的协议，女ISNMP、LLDP
				—-DCP—Hello Supported：是否支持快速启动(FSU)
				一Supported Sendclock Factors：支持的发送时钟因子，取值1-128，时基31.25uS
				—-Supported Reduction Ratios：支持的压缩比，取值1-512
				—-Supported Role：是否支持媒体冗余协议(MRP)，Client、Manager
				SutslotNumber=0x8001--代表以太网端口，规定以下重要属性。-MAU TyPe：MAU类型，如16指示100BASETXFD，24指示1000BASELXFD—Writeable—IM—Records：定义可写的I&M，取值1-4。I&M0不可写
				AllowedInSlots：定义模块可被放置的槽号，取值OxOOOO—OxFFFF
				UsedInSlots：规定模块被放置的默认槽号，模块可被工程工具删除
				FixedInSlots：规定模块被放置的默认槽号，模块不可被工程工具删除。
				ModuleItemTarget：指向这个模块，如 I-Port VTUB-12 8，而 I-Port VTUB-12 8会在子模块里面 ModuleItem 针对一个个子模块描述
				ImplementationType: DAP中标准实现的描述，例如标准软件、控制器或ASIC解决方案,还有像厂商。
				DNS_CompatibleName：设备的默认名称。工程工具可以使用此属性来构建站名。
				ObjectUUID_LocalIndex：对象UUID的实例字段，应用层协议，使用VendorID、DeviceID和此字段，控制器可以建立 AR，而无需事先查询 EPM。
				RequiredSchemaVersion：为DAP创建有效配置数据所需的GSDML架构的最低版本。如果工程工具无法解释此模式版本，则应拒绝配置此DAP。出于兼容性原因，建议将RequiredSchemaVersion保持在尽可能低的水平。
				PowerOnToCommReady：定义从开机到DAP准备好通信（包括切换功能）的最长时间，单位为毫秒。 值0表示“未定义”，默认值：0
				NameOfStationNotTransferable：此属性表示DAP不支持在不重新发布NameOfStation的情况下更换设备。将此属性设置为“true”意味着设备没有包含NameOfStation的可传输存储介质。 如果设置为“true”，如果无法使用PROFINET控制器上的拓扑信息建立设备的标识，则特定设备需要由工具进行显式名称分配。 从GSDML V2.2到V2.3，此属性是可选的，默认为“false”
				SharedDeviceSupported：定义DAP是否支持共享设备。 通过将子模块分配给不同的IO控制器，功能共享设备允许IO控制器共享相同的IO设备。如果属性“SharedInputSupported”设置为true，则可以将输入子模块分配给多个IO控制器。所有其他类型的子模块（输出或混合输入/输出或无IO）应分配给单个IO控制器。 默认值：“false”
				MultipleWriteSupported：定义DAP是否能够在写服务的一个APDU内传输多个记录数据对象。PROFINET控制器可以将多个数据记录打包到一个多写容器中，总大小不超过属性MaxSupportedRecordSize中指示的大小。 注意：IODWriteMultipleReq服务仅在参数化阶段使用，需要额外的64个八位字节的IODWriteReqHeader。 默认值：“false” 如果属性PNIO_Version>=“V2.31”，则此属性应存在并为“真”，因为自PNIO V2.3以来，IODWriteMultiple是强制性的。
				DeviceAccessSupported：定义DAP是否支持设备访问。如果设置为“true”，则应支持至少一个设备访问AR，独立于属性 NumberOfAR 中指示的其他AR。 DeviceAccess功能允许IO监控器将数据记录写入IO设备的子模块，而无需建立完整的应用程序关系（即与IOCR、ApplicationReady回调…）。有关更多详细信息，请参阅PNO-2.722，应用层协议。 注：一致性类“D”设备和融合安全所需的CIM接口的设备访问AR在相关的通信接口项中进行了描述（参考见8.10.11，定义见8.27.1）。
				NumberOfDeviceAccessAR：定义并行支持多少个设备访问AR。 仅当DeviceAccessSupported属性为“true”时，才会出现。 注意：此属性独立于CIM_Resources/@NumberOfDeviceAccessAR属性。 允许值：>0
				CheckDeviceID_Allowed：定义DCP Identify ResPDU返回的VendorID、DeviceID和InstanceID（可选）是否适合检查正确的设备类型和实例。 在设备更换场景中，在完成自动名称分配之前，通常使用DCP Identify ResPDU来检查这是否是正确的设备。但是有些设备支持多个实例（具有不同的VendorID/DeviceID组合），DCP Identify只能返回一个组合，这可能不是所需的组合。在这种情况下，将此属性设置为“false”。然后，控制器应分配名称，而无需事先检查供应商ID/DeviceID/InstanceID。
				-->
                <DeviceAccessPointItem ID="DAP CTEU" PhysicalSlots="0..2" ModuleIdentNumber="0x01000001" MinDeviceInterval="32" ImplementationType="Festo" DNS_CompatibleName="CTEU-PN" AddressAssignment="DCP" FixedInSlots="0" ObjectUUID_LocalIndex="1" RequiredSchemaVersion="V2.25" PowerOnToCommReady="450" NameOfStationNotTransferable="true" SharedDeviceSupported="true" MultipleWriteSupported="true" DeviceAccessSupported="true" NumberOfDeviceAccessAR="1" CheckDeviceID_Allowed="true" PNIO_Version="V2.2">
                    <ModuleInfo>
                        <Name TextId="CTEU-PN"/>						<!--前端模块的名称-->
                        <InfoText TextId="IDT_DeviceIdentity"/>         <!-- IDT_DeviceIdentity 变量的值为 Value="CTEU bus coupler for PROFINET IO" 看 InfoText 就知道这个信息显示在博途的信息区-->
                        <VendorName Value="Festo AG &amp; Co. KG"/> 	<!--显示出来的公司和阀相关的列表，在产品前面，这里信息是这个通信CTEU-PN模块是Festo的-->
                        <OrderNumber Value="2201471"/>
                    </ModuleInfo>
                    <SubslotList>
						<!--
						SubslotNumber：包含子槽的编号。该编号在子槽列表中的所有子槽元素中应是唯一的。而32768 就是 0x8000 这个子槽固定；
						-->
                        <SubslotItem SubslotNumber="32768" TextId="Text_SubS_Interface"/> 	<!--表示通信模块，Text_SubS_Interface Value="IF"-->
                        <SubslotItem SubslotNumber="32769" TextId="Text_SubS_Port1"/>		<!--通信模块子端口Port1  Text_SubS_Port1 的值为 TP1-->
                        <SubslotItem SubslotNumber="32770" TextId="Text_SubS_Port2"/>		<!--通信模块子端口Port2  Text_SubS_Port2 的值为 TP2-->
                    </SubslotList>
                    <IOConfigData MaxDataLength="2880" MaxInputLength="256" MaxOutputLength="256"/>
                    <UseableModules>	<!--用户看到的模块，可以通过注释的方式将模块删除掉，这里整体的意思是 通信CTEU-PN模块（DAP）对应的子槽有-->
                        <ModuleItemRef ModuleItemTarget="I-Port VTUB-12 8" AllowedInSlots="1..2"/>	<!--//1~2个槽注意是拉出来当前的通信模块之后支持1~2个槽给阀座，而这个模块的名称为 I-Port VTUB-12 8-->
                        <ModuleItemRef ModuleItemTarget="I-Port VTUB-12 16" AllowedInSlots="1..2"/>	<!--//AllowedInSlots为槽，支持1~2个槽给阀座用的，可以通过注释的方式将模块删除掉,注释方式是!-- --，如下面-->
                        <ModuleItemRef ModuleItemTarget="I-Port VTUB-12 24" AllowedInSlots="1..2"/>
                        <ModuleItemRef ModuleItemTarget="I-Port VTUB-12 35" AllowedInSlots="1..2"/>
                    </UseableModules>
                    <VirtualSubmoduleList>	<!--通信子模块列表（这个就是前端模块），具体输入输出子模块,这里是描述整个模块 -->
                        <VirtualSubmoduleItem ID="DAP CTEU" MayIssueProcessAlarm="false" SubmoduleIdentNumber="0x00000001" Writeable_IM_Records="1 2 3"> 	<!--通信子模块成员（前端模块的 CTEU-PN）-->
                            <IOData/>
                            <ModuleInfo>
                                <Name TextId="CTEU-PN"/>
                                <InfoText TextId="IDT_DeviceIdentity"/>    <!-- IDT_DeviceIdentity 变量的值为 Value="CTEU bus coupler for PROFINET IO" -->
                            </ModuleInfo>
                        </VirtualSubmoduleItem>		<!--单个子模块结束-->
                    </VirtualSubmoduleList>
                    <SystemDefinedSubmoduleList>	<!--前端模块的 CTEU-PN和两个接口，整个模块针对 CTEU-PN 功能进行描述，并且SubmoduleIdentNumber="0x00000002"有层次， SupportedProtocols="SNMP;LLDP" 支持 "SNMP;LLDP" -->
                        <InterfaceSubmoduleItem ID="SubItem_1" SubslotNumber="32768" TextId="Text_I" SubmoduleIdentNumber="0x00000002" SupportedRT_Classes="RT_CLASS_1" SupportedProtocols="SNMP;LLDP" NetworkComponentDiagnosisSupported="true" DCP_HelloSupported="true" DelayMeasurementSupported="true">
                            <ApplicationRelations NumberOfAR="2">
                                <TimingProperties SendClock="32 64 128" ReductionRatio="1 2 4 8 16 32 64 128 256 512"/>		<!--循环周期选择-->
                            </ApplicationRelations>
                            <MediaRedundancy SupportedRole="Client"/>
                        </InterfaceSubmoduleItem> <!--整个模块针对接口功能进行描述，并且SubmoduleIdentNumber="0x00000003"有层次-->
                        <PortSubmoduleItem ID="SubItem_1P1" SubslotNumber="32769" TextId="Text_TP1" SubmoduleIdentNumber="0x00000003" MAUTypes="16" MaxPortRxDelay="350" MaxPortTxDelay="158" LinkStateDiagnosisCapability="Up+Down" PortDeactivationSupported="true" SupportsRingportConfig="false" IsDefaultRingport="true">
                            <MAUTypeList>
                                <MAUTypeItem Value="16" AdjustSupported="true"/>
                            </MAUTypeList>
                        </PortSubmoduleItem>
                        <PortSubmoduleItem ID="SubItem_1P2" SubslotNumber="32770" TextId="Text_TP2" SubmoduleIdentNumber="0x00000003" MAUTypes="16" MaxPortRxDelay="350" MaxPortTxDelay="158" LinkStateDiagnosisCapability="Up+Down" PortDeactivationSupported="true" SupportsRingportConfig="false" IsDefaultRingport="true">
                            <MAUTypeList>
                                <MAUTypeItem Value="16" AdjustSupported="true"/>
                            </MAUTypeList>
                        </PortSubmoduleItem>
                    </SystemDefinedSubmoduleList>
                    <Graphics>
                        <GraphicItemRef Type="DeviceSymbol" GraphicItemTarget="ID_Graph_1"/>	<!-- GraphicFile="GSDML-014D-0103-CTEU" ID="ID_Graph_1" 图片 -->
                    </Graphics>
                </DeviceAccessPointItem>
            </DeviceAccessPointList>

<!-- ******************************************************************************** -->
<!--                                                                                  -->
<!--    module list                                                                   -->
<!--    子槽进行描述                                                                  -->
<!-- ******************************************************************************** -->
<!-- AllowedInSubslots：定义子模块可被放置的子槽号，取值0x0000-0xTFFF； 			  -->
<!-- UsedInSubslots：规定子模块被放置的默认子槽号，子模块可被工程工具删除			  -->
<!-- Fixed In Subslots：规定子模块被放置的默认子槽号，子模块不可被工程工具删除。	  -->

            <ModuleList>   <!--这个是模块列表 ID="I-Port VTUB-12 8"为模块标识，ModuleIdentNumber="0x00000108"为模块标识号 --> 
                <ModuleItem ID="I-Port VTUB-12 8" ModuleIdentNumber="0x00000108">	<!-- Module ID：模块标识符,单个子模块阀座（子槽）的描述，上面已经规划好子槽对应的 DAP，所以这里只需要单独对子槽进行描述就可以，每一个Module都有唯一的ModuleIdentNumber-->
                    <ModuleInfo CategoryRef="C02 VTUB-12">	
                        <Name TextId="TID VTUB-12 8"/>		<!--模块名称-->
                        <InfoText TextId="Info VTUB-12 8"/>	<!--模块信息-->
                        <OrderNumber Value="553983"/>		<!--订货号-->
                    </ModuleInfo>
                    <VirtualSubmoduleList>											<!--子模块列表，具体输入输出子模块-->
                        <VirtualSubmoduleItem ID="I-Port VTUB-12 8" SubmoduleIdentNumber="0x00000001" MayIssueProcessAlarm="false"> <!--Submodule ID：模块标识符-->
                            <IOData>												<!--IO输入输出情况-->
                                <Output Consistency="All items consistency">		<!--只有输出-->
                                    <DataItem TextId="Outputbyte 0" DataType="Unsigned8" UseAsBits="true"/>
                                </Output>
                            </IOData>
                            <RecordDataList>										<!-- 模块的参数化配置（可选的）-->
                                <ParameterRecordDataItem Index="1" Length="8" TransferSequence="1">	<!-- Length="8"表示输出字节数为8-->
                                    <Name TextId="Port parameters"/>
                                    <Const Data="0x23,0x00,0x00,0x01,0x01,0x00,0x00,0x00" ByteOffset="0"/>
                                    <Ref TextId="PPAR:Expect device" DataType="Bit" ByteOffset="1" BitOffset="1" DefaultValue="0" Changeable="false" Visible="false"/>
                                    <Ref TextId="PPAR:Diagnose" DataType="Bit" ByteOffset="4" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Diagnose PL" DataType="Bit" ByteOffset="4" BitOffset="1" DefaultValue="1" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Fail state" ValueItemTarget="Fail state" DataType="Bit" ByteOffset="5" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                </ParameterRecordDataItem>
                            </RecordDataList>
                            <ModuleInfo>
                                <Name TextId="TID VTUB-12 8"/>
                                <InfoText TextId="Info VTUB-12 8"/>
                            </ModuleInfo>
                        </VirtualSubmoduleItem>
                    </VirtualSubmoduleList>
                </ModuleItem>
                <ModuleItem ID="I-Port VTUB-12 16" ModuleIdentNumber="0x00000110">
                    <ModuleInfo CategoryRef="C02 VTUB-12">
                        <Name TextId="TID VTUB-12 16"/>
                        <InfoText TextId="Info VTUB-12 16"/>
                        <OrderNumber Value="553983"/>
                    </ModuleInfo>
                    <VirtualSubmoduleList>
                        <VirtualSubmoduleItem ID="I-Port VTUB-12 16" SubmoduleIdentNumber="0x00000001" MayIssueProcessAlarm="false">
                            <IOData>
                                <Output Consistency="All items consistency">
                                    <DataItem TextId="Outputbyte 0" DataType="Unsigned8" UseAsBits="true"/>	<!--可以看到这个阀座的输出定义两个8bit的数据，并且输出大小为 2字节；而 UseAsBits="true" 表示使用bit表示数据；-->
                                    <DataItem TextId="Outputbyte 1" DataType="Unsigned8" UseAsBits="true"/>
                                </Output>
                            </IOData>
                            <RecordDataList>
                                <ParameterRecordDataItem Index="1" Length="8" TransferSequence="1">
                                    <Name TextId="Port parameters"/>
                                    <Const Data="0x23,0x00,0x00,0x02,0x01,0x00,0x00,0x00" ByteOffset="0"/>
                                    <Ref TextId="PPAR:Expect device" DataType="Bit" ByteOffset="1" BitOffset="1" DefaultValue="0" Changeable="false" Visible="false"/>
                                    <Ref TextId="PPAR:Diagnose" DataType="Bit" ByteOffset="4" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Diagnose PL" DataType="Bit" ByteOffset="4" BitOffset="1" DefaultValue="1" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Fail state" ValueItemTarget="Fail state" DataType="Bit" ByteOffset="5" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                </ParameterRecordDataItem>
                            </RecordDataList>
                            <ModuleInfo>
                                <Name TextId="TID VTUB-12 16"/>
                                <InfoText TextId="Info VTUB-12 16"/>
                            </ModuleInfo>
                        </VirtualSubmoduleItem>
                    </VirtualSubmoduleList>
                </ModuleItem>
                <ModuleItem ID="I-Port VTUB-12 24" ModuleIdentNumber="0x00000118">
                    <ModuleInfo CategoryRef="C02 VTUB-12">
                        <Name TextId="TID VTUB-12 24"/>
                        <InfoText TextId="Info VTUB-12 24"/>
                        <OrderNumber Value="553983"/>
                    </ModuleInfo>
                    <VirtualSubmoduleList>
                        <VirtualSubmoduleItem ID="I-Port VTUB-12 24" SubmoduleIdentNumber="0x00000001" MayIssueProcessAlarm="false">
                            <IOData>
                                <Output Consistency="All items consistency">
                                    <DataItem TextId="Outputbyte 0" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 1" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 2" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 3" DataType="Unsigned8" UseAsBits="true"/>
                                </Output>
                            </IOData>
                            <RecordDataList>
                                <ParameterRecordDataItem Index="1" Length="8" TransferSequence="1">
                                    <Name TextId="Port parameters"/>
                                    <Const Data="0x23,0x00,0x00,0x04,0x01,0x00,0x00,0x00" ByteOffset="0"/>
                                    <Ref TextId="PPAR:Expect device" DataType="Bit" ByteOffset="1" BitOffset="1" DefaultValue="0" Changeable="false" Visible="false"/>
                                    <Ref TextId="PPAR:Diagnose" DataType="Bit" ByteOffset="4" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Diagnose PL" DataType="Bit" ByteOffset="4" BitOffset="1" DefaultValue="1" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Fail state" ValueItemTarget="Fail state" DataType="Bit" ByteOffset="5" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                </ParameterRecordDataItem>
                            </RecordDataList>
                            <ModuleInfo>
                                <Name TextId="TID VTUB-12 24"/>
                                <InfoText TextId="Info VTUB-12 24"/>
                            </ModuleInfo>
                        </VirtualSubmoduleItem>
                    </VirtualSubmoduleList>
                </ModuleItem>
                <ModuleItem ID="I-Port VTUB-12 35" ModuleIdentNumber="0x00000123">
                    <ModuleInfo CategoryRef="C02 VTUB-12">
                        <Name TextId="TID VTUB-12 35"/>
                        <InfoText TextId="Info VTUB-12 35"/>
                        <OrderNumber Value="553983"/>
                    </ModuleInfo>
                    <VirtualSubmoduleList>
                        <VirtualSubmoduleItem ID="I-Port VTUB-12 35" SubmoduleIdentNumber="0x00000001" MayIssueProcessAlarm="false">
                            <IOData>
                                <Output Consistency="All items consistency">
                                    <DataItem TextId="Outputbyte 0" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 1" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 2" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 3" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 4" DataType="Unsigned8" UseAsBits="true"/>
                                    <DataItem TextId="Outputbyte 5" DataType="Unsigned8" UseAsBits="true"/>
                                </Output>
                            </IOData>
                            <RecordDataList>
                                <ParameterRecordDataItem Index="1" Length="8" TransferSequence="1">
                                    <Name TextId="Port parameters"/>
                                    <Const Data="0x23,0x00,0x00,0x06,0x01,0x00,0x00,0x00" ByteOffset="0"/>
                                    <Ref TextId="PPAR:Expect device" DataType="Bit" ByteOffset="1" BitOffset="1" DefaultValue="0" Changeable="false" Visible="false"/>
                                    <Ref TextId="PPAR:Diagnose" DataType="Bit" ByteOffset="4" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Diagnose PL" DataType="Bit" ByteOffset="4" BitOffset="1" DefaultValue="1" Changeable="true" Visible="true"/>
                                    <Ref TextId="PPAR:Fail state" ValueItemTarget="Fail state" DataType="Bit" ByteOffset="5" BitOffset="0" DefaultValue="0" Changeable="true" Visible="true"/>
                                </ParameterRecordDataItem>
                            </RecordDataList>
                            <ModuleInfo>
                                <Name TextId="TID VTUB-12 35"/>
                                <InfoText TextId="Info VTUB-12 35"/>
                            </ModuleInfo>
                        </VirtualSubmoduleItem>
                    </VirtualSubmoduleList>
                </ModuleItem>
            </ModuleList>

<!-- ******************************************************************************** -->
<!--                                                                                  -->
<!--    valuelist                                                                     -->
<!--    该部分包含了字段设备的单个参数具体值和关联文本之间的赋值。					  -->
<!-- ******************************************************************************** -->
            <ValueList>											<!--数值列表 -->
                <ValueItem ID="DisEnabled">						<!--下面的数值会根据 ID 来初始化对应 ID 模块的变量 -->
                    <Assignments>
                        <Assign TextId="Disabled" Content="0"/>	<!--使能和失能定义 -->
                        <Assign TextId="Enabled" Content="1"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="InactiveActive">
                    <Assignments>
                        <Assign TextId="Inactive" Content="0"/>	<!--非活动和活动定义 -->
                        <Assign TextId="Active" Content="1"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="ActiveInactive">					<!--活动和非活动定义 -->
                    <Assignments>
                        <Assign TextId="Active" Content="0"/>
                        <Assign TextId="Inactive" Content="1"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="Fail state">						<!--失败定义，在常规--》模块参数 -->
                    <Assignments>
                        <Assign TextId="Outputs reset" Content="0"/>
                        <Assign TextId="Outputs Hold last state" Content="1"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_Input_Debounce">
                    <Assignments>
                        <Assign TextId="I-Port:TI_Time_0005" Content="0"/>
                        <Assign TextId="I-Port:TI_Time_0030" Content="1"/>
                        <Assign TextId="I-Port:TI_Time_0100" Content="2"/>
                        <Assign TextId="I-Port:TI_Time_0200" Content="3"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_Input_Extension">
                    <Assignments>
                        <Assign TextId="I-Port:TI_Time_0005" Content="0"/>
                        <Assign TextId="I-Port:TI_Time_0150" Content="1"/>
                        <Assign TextId="I-Port:TI_Time_0500" Content="2"/>
                        <Assign TextId="I-Port:TI_Time_1000" Content="3"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_Extension">
                    <Assignments>
                        <Assign TextId="I-Port:TI_Extension_Off" Content="0"/>
                        <Assign TextId="I-Port:TI_Extension_On" Content="1"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_Pressure">
                    <Assignments>
                        <Assign TextId="I-Port:TI_mbar" Content="0"/>
                        <Assign TextId="I-Port:TI_kpa" Content="1"/>
                        <Assign TextId="I-Port:TI_psi" Content="2"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_ControllerSetting">
                    <Assignments>
<!--                        <Assign TextId="I-Port:TI_universal" Content="0"/> -->
                        <Assign TextId="I-Port:TI_fast" Content="1"/>
                        <Assign TextId="I-Port:TI_universal" Content="2"/>
                        <Assign TextId="I-Port:TI_gentle" Content="3"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_InputSignal">
                    <Assignments>
<!--                        <Assign TextId="I-Port:TI_currentvalue" Content="0"/> -->
                        <Assign TextId="I-Port:TI_currentvalue" Content="1"/>
                        <Assign TextId="I-Port:TI_comparator" Content="2"/>
                        <Assign TextId="I-Port:TI_currentvalue_comparator" Content="3"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="I-Port:VIT_SignalFilter">
                    <Assignments>													<!--分配-->
                        <Assign TextId="None" Content="0"/>
                        <Assign TextId="2 values" Content="1"/>
                        <Assign TextId="4 values" Content="2"/>
                        <Assign TextId="8 values" Content="3"/>
                        <Assign TextId="16 values" Content="4"/>
                        <Assign TextId="32 values" Content="5"/>
                        <Assign TextId="64 values" Content="6"/>
                        <Assign TextId="128 values" Content="7"/>
                        <Assign TextId="256 values" Content="8"/>
                        <Assign TextId="512 values" Content="9"/>
                        <Assign TextId="1024 values" Content="10"/>
                        <Assign TextId="2048 values" Content="11"/>
                        <Assign TextId="4096 values" Content="12"/>
                        <Assign TextId="8192 values" Content="13"/>
                        <Assign TextId="16384 values" Content="14"/>
                        <Assign TextId="32768 values" Content="15"/>
                    </Assignments>
                </ValueItem>
                <ValueItem ID="IPorterror">
                    <Assignments>
                        <Assign TextId="TID_IOLError_00000" Content="0"/>
                        <Assign TextId="TID_IOLError_20480" Content="20480"/>
                    </Assignments>
                </ValueItem>
            </ValueList>

<!-- ******************************************************************************** -->
<!--                                                                                  -->
<!--    diagnostic messages 诊断消息                                    			  -->
<!--    该部分包含了通道的诊断信息，即通道的错误编号及其描述                          -->
<!-- ******************************************************************************** -->
<!-- 
PROFINET通过报警(Alarm Item)来支持三类通道诊断。
(1)System Defined Channel Diagnosis：系统定义诊断；
(2)Profile Channel Diagnosis：行规特定诊断；
(3)Manufacturer Specific Diagnosis：制造商特定诊断。
-->
            <ChannelDiagList>														<!--通道诊断列表-->
                <ChannelDiagItem ErrorType="1000">
                    <Name TextId="TID_IOLError_00000"/>
                    <Help TextId="Help"/>
                </ChannelDiagItem>
            </ChannelDiagList>
            <UnitDiagTypeList>
                <UnitDiagTypeItem UserStructureIdentifier="2">
                    <Name TextId="I-Port error"/>
                    <Ref TextId="I-Port error" ByteOffset="0" DefaultValue="0" DataType="Unsigned16" ValueItemTarget="IPorterror"/>
                </UnitDiagTypeItem>
            </UnitDiagTypeList>

            <GraphicsList>															<!--图形列表-->
                <GraphicItem GraphicFile="GSDML-014D-0103-CTEU" ID="ID_Graph_1"/>	<!--GSD 文件下面的图片-->
            </GraphicsList>
            <CategoryList>															<!--类别列表,如是 CPV 类型还是VTUG...-->
                <CategoryItem ID="C02 VTUB-12" TextId="Category VTUB-12"/>
            </CategoryList>

            <ExternalTextList>														<!--外部文本列表-->

<!-- ******************************************************************************** -->
<!--                                                                                  -->
<!--    standard (english) text 标准（英文）文本 （分英文和德语）                     -->
<!--                                                                                  -->
<!-- ******************************************************************************** -->
                <PrimaryLanguage>
                    <Text TextId="IDT_DeviceIdentity" Value="CTEU bus coupler for PROFINET IO"/>
                    <Text TextId="CTEU-PN" Value="CTEU-PN"/>

                    <Text TextId="Text_SubS_Interface" Value="IF"/>
                    <Text TextId="Text_SubS_Port1" Value="TP1"/>
                    <Text TextId="Text_SubS_Port2" Value="TP2"/>
                    <Text TextId="Text_I" Value="PN-IO Interface"/>
                    <Text TextId="Text_TP1" Value="Port 1"/>
                    <Text TextId="Text_TP2" Value="Port 2"/>

                    <Text TextId="Off" Value="Off"/>
                    <Text TextId="On" Value="On"/>
                    <Text TextId="Enabled" Value="Enabled"/>
                    <Text TextId="Disabled" Value="Disabled"/>
                    <Text TextId="Inactive" Value="Inactive"/>
                    <Text TextId="Active" Value="Active"/>
                    <Text TextId="Input" Value="Input"/>
                    <Text TextId="Inputs" Value="Inputs"/>
                    <Text TextId="Output" Value="Output"/>
                    <Text TextId="Outputs" Value="Outputs"/>

                    <Text TextId="Inputbyte 0" Value="Inputbyte 0"/>
                    <Text TextId="Inputbyte 1" Value="Inputbyte 1"/>
                    <Text TextId="Inputbyte 2" Value="Inputbyte 2"/>
                    <Text TextId="Inputbyte 3" Value="Inputbyte 3"/>
                    <Text TextId="Inputbyte 4" Value="Inputbyte 4"/>
                    <Text TextId="Inputbyte 5" Value="Inputbyte 5"/>
                    <Text TextId="Inputbyte 6" Value="Inputbyte 6"/>
                    <Text TextId="Inputbyte 7" Value="Inputbyte 7"/>
                    <Text TextId="Inputbyte 8" Value="Inputbyte 8"/>
                    <Text TextId="Inputbyte 9" Value="Inputbyte 9"/>
                    <Text TextId="Inputbyte 10" Value="Inputbyte 10"/>
                    <Text TextId="Inputbyte 11" Value="Inputbyte 11"/>
                    <Text TextId="Inputbyte 12" Value="Inputbyte 12"/>
                    <Text TextId="Inputbyte 13" Value="Inputbyte 13"/>
                    <Text TextId="Inputbyte 14" Value="Inputbyte 14"/>
                    <Text TextId="Inputbyte 15" Value="Inputbyte 15"/>
                    <Text TextId="Inputbyte 16" Value="Inputbyte 16"/>
                    <Text TextId="Inputbyte 17" Value="Inputbyte 17"/>
                    <Text TextId="Inputbyte 18" Value="Inputbyte 18"/>
                    <Text TextId="Inputbyte 19" Value="Inputbyte 19"/>
                    <Text TextId="Inputbyte 20" Value="Inputbyte 20"/>
                    <Text TextId="Inputbyte 21" Value="Inputbyte 21"/>
                    <Text TextId="Inputbyte 22" Value="Inputbyte 22"/>
                    <Text TextId="Inputbyte 23" Value="Inputbyte 23"/>
                    <Text TextId="Inputbyte 24" Value="Inputbyte 24"/>
                    <Text TextId="Inputbyte 25" Value="Inputbyte 25"/>
                    <Text TextId="Inputbyte 26" Value="Inputbyte 26"/>
                    <Text TextId="Inputbyte 27" Value="Inputbyte 27"/>
                    <Text TextId="Inputbyte 28" Value="Inputbyte 28"/>
                    <Text TextId="Inputbyte 29" Value="Inputbyte 29"/>
                    <Text TextId="Inputbyte 30" Value="Inputbyte 30"/>
                    <Text TextId="Inputbyte 31" Value="Inputbyte 31"/>
                    <Text TextId="Outputbyte 0" Value="Outputbyte 0"/>
                    <Text TextId="Outputbyte 1" Value="Outputbyte 1"/>
                    <Text TextId="Outputbyte 2" Value="Outputbyte 2"/>
                    <Text TextId="Outputbyte 3" Value="Outputbyte 3"/>
                    <Text TextId="Outputbyte 4" Value="Outputbyte 4"/>
                    <Text TextId="Outputbyte 5" Value="Outputbyte 5"/>
                    <Text TextId="Outputbyte 6" Value="Outputbyte 6"/>
                    <Text TextId="Outputbyte 7" Value="Outputbyte 7"/>
                    <Text TextId="Outputbyte 8" Value="Outputbyte 8"/>
                    <Text TextId="Outputbyte 9" Value="Outputbyte 9"/>
                    <Text TextId="Outputbyte 10" Value="Outputbyte 10"/>
                    <Text TextId="Outputbyte 11" Value="Outputbyte 11"/>
                    <Text TextId="Outputbyte 12" Value="Outputbyte 12"/>
                    <Text TextId="Outputbyte 13" Value="Outputbyte 13"/>
                    <Text TextId="Outputbyte 14" Value="Outputbyte 14"/>
                    <Text TextId="Outputbyte 15" Value="Outputbyte 15"/>
                    <Text TextId="Outputbyte 16" Value="Outputbyte 16"/>
                    <Text TextId="Outputbyte 17" Value="Outputbyte 17"/>
                    <Text TextId="Outputbyte 18" Value="Outputbyte 18"/>
                    <Text TextId="Outputbyte 19" Value="Outputbyte 19"/>
                    <Text TextId="Outputbyte 20" Value="Outputbyte 20"/>
                    <Text TextId="Outputbyte 21" Value="Outputbyte 21"/>
                    <Text TextId="Outputbyte 22" Value="Outputbyte 22"/>
                    <Text TextId="Outputbyte 23" Value="Outputbyte 23"/>
                    <Text TextId="Outputbyte 24" Value="Outputbyte 24"/>
                    <Text TextId="Outputbyte 25" Value="Outputbyte 25"/>
                    <Text TextId="Outputbyte 26" Value="Outputbyte 26"/>
                    <Text TextId="Outputbyte 27" Value="Outputbyte 27"/>
                    <Text TextId="Outputbyte 28" Value="Outputbyte 28"/>
                    <Text TextId="Outputbyte 29" Value="Outputbyte 29"/>
                    <Text TextId="Outputbyte 30" Value="Outputbyte 30"/>
                    <Text TextId="Outputbyte 31" Value="Outputbyte 31"/>

                    <Text TextId="System parameters" Value="System parameters"/>				<!--系统常数（选择该模块在博途的下面就有-->
                    <Text TextId="Port parameters" Value="Port settings"/>						<!--模块参数-->
                    <Text TextId="PPAR:Diagnose" Value="Suppress all diagnostics messages"/>
                    <Text TextId="PPAR:Diagnose PL" Value="Suppress missing load voltage diagnostics message"/>
                    <Text TextId="PPAR:Fail state" Value="Fail-state"/>
                    <Text TextId="Outputs reset" Value="Outputs reset"/>
                    <Text TextId="Outputs Hold last state" Value="Outputs Hold last state"/>
                    <Text TextId="PPAR:Tool change mode" Value="Tool Change Mode"/>
                    <Text TextId="PPAR:Expect device" Value="Expect device (TBD)"/>

                    <Text TextId="DPar I-Port" Value="I-Port device parameter"/>				<!--IO变量（选择该模块在博途的下面就有）-->
                    <Text TextId="DParbyte 0" Value="Byte 0"/>
                    <Text TextId="DParbyte 1" Value="Byte 1"/>
                    <Text TextId="DParbyte 2" Value="Byte 2"/>
                    <Text TextId="DParbyte 3" Value="Byte 3"/>
                    <Text TextId="DParbyte 4" Value="Byte 4"/>
                    <Text TextId="DParbyte 5" Value="Byte 5"/>
                    <Text TextId="DParbyte 6" Value="Byte 6"/>
                    <Text TextId="DParbyte 7" Value="Byte 7"/>
                    <Text TextId="I-Port:TI_DiagnosisParameter" Value="DiagnosisParameter"/>
                    <Text TextId="I-Port:TI_DiagnosisLimits" Value="DiagnosisLimits"/>
                    <Text TextId="I-Port:TI_DiagnosisVout" Value="DiagnosisVout"/>
                    <Text TextId="I-Port:TI_DimensionUnit" Value="Dimension unit"/>
                    <Text TextId="I-Port:TI_ControllerSetting" Value="Controller setting"/>
                    <Text TextId="I-Port:TI_InputSignal" Value="Input signal type"/>
                    <Text TextId="I-Port:TI_SignalFilter" Value="Filter measured value"/>
                    <Text TextId="I-Port:TI_LowerLimit" Value="Lower limit"/>
                    <Text TextId="I-Port:TI_UpperLimit" Value="Upper limit"/>
                    <Text TextId="I-Port:TI_CCLimit" Value="Condition counter limit"/>

                    <Text TextId="None" Value="None"/>
                    <Text TextId="Odd" Value="Odd"/>
                    <Text TextId="Even" Value="Even"/>
                    <Text TextId="2 values" Value="2 values"/>
                    <Text TextId="4 values" Value="4 values"/>
                    <Text TextId="8 values" Value="8 values"/>
                    <Text TextId="16 values" Value="16 values"/>
                    <Text TextId="32 values" Value="32 values"/>
                    <Text TextId="64 values" Value="64 values"/>
                    <Text TextId="128 values" Value="128 values"/>
                    <Text TextId="256 values" Value="256 values"/>
                    <Text TextId="512 values" Value="512 values"/>
                    <Text TextId="1024 values" Value="1024 values"/>
                    <Text TextId="2048 values" Value="2048 values"/>
                    <Text TextId="4096 values" Value="4096 values"/>
                    <Text TextId="8192 values" Value="8192 values"/>
                    <Text TextId="16384 values" Value="16384 values"/>
                    <Text TextId="32768 values" Value="32768 values"/>

                    <Text TextId="I-Port:TI_mbar" Value="mbar"/>
                    <Text TextId="I-Port:TI_kpa" Value="kPa"/>
                    <Text TextId="I-Port:TI_psi" Value="psi"/>
                    <Text TextId="I-Port:TI_fast" Value="Fast"/>
                    <Text TextId="I-Port:TI_universal" Value="Universal"/>
                    <Text TextId="I-Port:TI_gentle" Value="Gentle"/>
                    <Text TextId="I-Port:TI_currentvalue" Value="Current value"/>
                    <Text TextId="I-Port:TI_comparator" Value="Comparator bit"/>
                    <Text TextId="I-Port:TI_currentvalue_comparator" Value="Current value and comparator bit"/>

                    <Text TextId="Category VTUB-12" Value="Valves VTUB-12"/>	<!--//通过这个 Value 来显示当前的模块名字有哪些 -->
                    <Text TextId="TID VTUB-12 8" Value="VTUB-12-8"/>			<!--//显示子模块 VTUB-12-8  -->
                    <Text TextId="TID VTUB-12 16" Value="VTUB-12-16"/>
                    <Text TextId="TID VTUB-12 24" Value="VTUB-12-24"/>
                    <Text TextId="TID VTUB-12 35" Value="VTUB-12-35"/>
                    <Text TextId="Info VTUB-12 8" Value="VTUB-12 valveterminal with 5..8 valves"/>		<!--当选择 VTUB-12-8 的时候会在信息栏下面显示-->
                    <Text TextId="Info VTUB-12 16" Value="VTUB-12 valveterminal with 9..16 valves"/>
                    <Text TextId="Info VTUB-12 24" Value="VTUB-12 valveterminal with 17..24 valves"/>
                    <Text TextId="Info VTUB-12 35" Value="VTUB-12 valveterminal with 25..35 valves"/>

                    <Text TextId="I-Port:TI_Beh_SCO" Value="Permanent switch off after short circuit"/>
                    <Text TextId="I-Port:TI_DeviceFamily" Value="I/O Modules CTSL"/>
                    <Text TextId="I-Port:TI_DeviceName_1" Value="CTSL 16 Inputs M8"/>
                    <Text TextId="I-Port:TI_DeviceName_2" Value="CTSL 16 Inputs M12"/>
                    <Text TextId="I-Port:TI_DeviceParameters" Value="Device parameters"/>
                    <Text TextId="I-Port:TI_DeviceText_1" Value="Digital input module with 16 channels, 24VDC, PNP, M8 connector"/>
                    <Text TextId="I-Port:TI_DeviceText_2" Value="Digital input module with 16 channels, 24VDC, PNP, M12 connector"/>
                    <Text TextId="I-Port:TI_Ev1" Value="Event1"/>
                    <Text TextId="I-Port:TI_Ev2" Value="Event2"/>
                    <Text TextId="I-Port:TI_EvDescr1" Value="Supply voltage underrun"/>
                    <Text TextId="I-Port:TI_EvDescr2" Value="Short circuit sensor supply"/>
                    <Text TextId="I-Port:TI_Extension_Off" Value="Signal extension inactive"/>
                    <Text TextId="I-Port:TI_Extension_On" Value="Signal extension active"/>
                    <Text TextId="I-Port:TI_Input0" Value="Input 0"/>
                    <Text TextId="I-Port:TI_Input1" Value="Input 1"/>
                    <Text TextId="I-Port:TI_Input10" Value="Input 10"/>
                    <Text TextId="I-Port:TI_Input11" Value="Input 11"/>
                    <Text TextId="I-Port:TI_Input12" Value="Input 12"/>
                    <Text TextId="I-Port:TI_Input13" Value="Input 13"/>
                    <Text TextId="I-Port:TI_Input14" Value="Input 14"/>
                    <Text TextId="I-Port:TI_Input15" Value="Input 15"/>
                    <Text TextId="I-Port:TI_Input2" Value="Input 2"/>
                    <Text TextId="I-Port:TI_Input3" Value="Input 3"/>
                    <Text TextId="I-Port:TI_Input4" Value="Input 4"/>
                    <Text TextId="I-Port:TI_Input5" Value="Input 5"/>
                    <Text TextId="I-Port:TI_Input6" Value="Input 6"/>
                    <Text TextId="I-Port:TI_Input7" Value="Input 7"/>
                    <Text TextId="I-Port:TI_Input8" Value="Input 8"/>
                    <Text TextId="I-Port:TI_Input9" Value="Input 9"/>
                    <Text TextId="I-Port:TI_Input_Debounce" Value="Input debounce time"/>
                    <Text TextId="I-Port:TI_Input_Extension" Value="Signal extension time"/>
                    <Text TextId="I-Port:TI_Inputs" Value="Inputs"/>
                    <Text TextId="I-Port:TI_Monitor_SCO" Value="Suppress short circuit diagnostics"/>
                    <Text TextId="I-Port:TI_No" Value="No"/>
                    <Text TextId="I-Port:TI_Time_0005" Value="0,5 ms"/>
                    <Text TextId="I-Port:TI_Time_0030" Value="3 ms"/>
                    <Text TextId="I-Port:TI_Time_0100" Value="10 ms"/>
                    <Text TextId="I-Port:TI_Time_0150" Value="15 ms"/>
                    <Text TextId="I-Port:TI_Time_0200" Value="20 ms"/>
                    <Text TextId="I-Port:TI_Time_0500" Value="50 ms"/>
                    <Text TextId="I-Port:TI_Time_1000" Value="100 ms"/>
                    <Text TextId="I-Port:TI_VendorText" Value=""/>
                    <Text TextId="I-Port:TI_VendorUrl" Value="http://www.festo.com"/>
                    <Text TextId="I-Port:TI_Yes" Value="Yes"/>

                    <Text TextId="PRDIDT_Hide" Value="hidden"/>

                    <Text TextId="I-Port error" Value="I-Port error "/>
                    <Text TextId="TID_IOLError_00000" Value="No error"/>
                    <Text TextId="TID_IOLError_20480" Value="Device hardware fault"/>
                    <Text TextId="TID_IOLError_36000" Value="Short circuit at I-Port"/>
                    <Text TextId="TID_IOLError_36097" Value="Failed to set fail-state"/>
                    <Text TextId="TID_IOLError_65367" Value="Preset/Actual mismatch: inserted and configured modules are not the same"/>
                    <Text TextId="Help" Value="Help"/>

                </PrimaryLanguage>
            </ExternalTextList>
        </ApplicationProcess>
    </ProfileBody>	<!--最终 Profile 身体结束-->
</ISO15745Profile>
