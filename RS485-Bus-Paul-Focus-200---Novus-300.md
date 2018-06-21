The Paul Bus is a serial RS485 with 9 Bits (yes 9 - not 8! see [knx-user-forum.de: Neues Plugin ComfoAir (KWL Wohnraumlüftung Zehnder, Paul, Wernig)](https://knx-user-forum.de/forum/supportforen/smarthome-py/31291-neues-plugin-comfoair-kwl-wohnrauml%C3%BCftung-zehnder-paul-wernig/page6))

|Byte No.|1+2|3|4|5+6|7-31|
|---|---|---|---|---|---|
|Description|2 Source Address|Command|Data Length|2 Checksum|n Data|
|Example|01 02|80|05|7d 8c|00 00 00 00 00|

Known Addresses
|Address|Name|
|---|---|
|0100|TFT (Display)|
|0101|Master|
|0102|TFT (Bedienteil)|
|0103|?|
|0104|Slave|
|0105|Defrosterheizung|
|0106|Elektroheizregister|
|0107|EWT-Klappe|
|0108|Defrosterheizung|