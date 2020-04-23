|Class|Methods|Called|
|---|---|---|
|PlayerRegisterCBEvent|Player getPlayer()|On player registering the CheatBreaker  network channel|
|PlayerUnregisterCBEvent|Player getPlayer()|On player unregistering the CheatBreaker network channel|
|PlayerRegisterLCEvent|Player getPlayer()|On player registering the Lunar Client network channel|
|PlayerUnregisterLCEvent|Player getPlayer()|On player unregistering the Lunar Client network channel|
|CBPacketReceivedEvent|Player getPlayer(), CBPacket getPacket()|On incoming packet from player running CheatBreaker|
|CBPacketSentEvent|Player getPlayer(), CBPacket getPacket()|On sending a packet to player running CheatBreaker|
|LCPacketReceivedEvent|Player getPlayer(), LCPacket getPacket()|On incoming packet from player running Lunar Client|
|LCPacketSentEvent|Player getPlayer(), LCPacket getPacket()|On sending a packet to player running Lunar Client|