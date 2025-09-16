# APDU 和 PDU 区别
1. 协议数据单元PDU（ProtocolDataUnit）是指层次之间传递的数据单位。协议数据单元(ProtocolDataUnit)物理层的PDU是数据位（bit），数据链路层的PDU是数据帧（frame），网络层的PDU是数据包（packet），传输层的PDU是数据段（segment），其他更高层次的PDU是数据（data）。
2. APDU（ApplicationProtocolDataUnit--应用协议数据单元）：比如 PUD 到了上层之后应用层数据还自己有自己的协议；如使用网络传输奥比协议，到了应用层之后将奥比协议拿到了还进行进一步解析。还比如 modbus rtu 协议到了应用层之后还根据地址去解析地址去找到功能码执行相关的功能；
