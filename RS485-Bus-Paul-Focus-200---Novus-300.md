The Paul Bus is a serial RS485 with 9 Bits (yes 9 - not 8! see [knx-user-forum.de: Neues Plugin ComfoAir (KWL Wohnraumlüftung Zehnder, Paul, Wernig)](https://knx-user-forum.de/forum/supportforen/smarthome-py/31291-neues-plugin-comfoair-kwl-wohnrauml%C3%BCftung-zehnder-paul-wernig/page6))
## Package Format
|Byte No.|1+2|3|4|5+6|7-31|
|---|---|---|---|---|---|
|Description|2 Source Address|Command|Data Length (except CMD 87!)|2 Checksum|n Data|
|Example|01 02|80|05|7d 8c|00 00 00 00 00|

## Commands
|Command|Length|Data Length|Example|Name|Comment|
|---|---|---|---|---|---|
|00|20|14|00 00 00 0e 7b 01 01 00 05 17 06 12 02 00 37 25 13 04 00 00|Timer: Runtime or current time, 7=?(01), 8=?(00), 9=Weekday (Mo=1), 10=Monthday+1, 11=Month, 12=Year, 13=?(02), 14=?(00), 15=Second, 16=Minute, 17=Hour, 18=?(04), 19=?(00), 20=?(00)|No address and no command id!|
|80|11| 5|01 05 80 05 65 4b 00 00 00 00 00|Address broadcast request|The address in byte 1+2 is not the source address, its the target address|
|81|24|12|01 01 81 12 3e 37 00 00 01 07 01 8f 00 45 54 41 30 30 33 36 45 32 39 41|Address broadcast answer|The data contains the S/N, firmware version etc. (e.g.: .......ETA0036E29A)|
|82| ? |
|83| 6| 0|01 00 83 00 7f 38|?| |
|84| 6| 0 |01 04 84 00 28 7d|I'm alive| |
|85|nn|nn|01 00 85 3f 56 51 00 00 00 00 00 03 00 00 00 00 00 00 00 00 00 00 00 00 05 00 00 00 06 00 00 07 00 00 08 00 00 0a 00 83 54 65 6d 70 46 72 6f 6d 42 75 53 44 45 46 52 0b 00 04 16 06 12 0c 00 39 02 16 0f 00 00|Status? / Set ventilation level|6. Byte Subcommand?|
|86| ?|
|87| ?| ?|01 01 87 83 47 6a 00 ee b0|?|The 4. byte is not the length!|

##Checksum
2. Byte changed and Checksum changed:
01 02 80 05 7d 8c 00 00 00 00 00
01 03 80 05 ae cb 00 00 00 00 00
01 04 80 05 b6 0c 00 00 00 00 00
01 05 80 05 65 4b 00 00 00 00 00
01 06 80 05 10 83 00 00 00 00 00
01 07 80 05 c3 c4 00 00 00 00 00
01 08 80 05 01 1d 00 00 00 00 00

## Known Addresses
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