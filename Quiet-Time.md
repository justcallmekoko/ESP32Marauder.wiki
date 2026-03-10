# Quiet Time
During a quiet time attack, the Marauder sends specially crafted frames which force target devices to stop transmitting for a specified amount of time. In order to perform the attack, you must [Scan APs](https://github.com/justcallmekoko/ESP32Marauder/wiki/scan-aps) and [Select](https://github.com/justcallmekoko/ESP32Marauder/wiki/select-aps) a target access point before executing the attack itself. For more information, please see this PDF detailing [Quiet Time](https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/verz-ma-ehedem/schaub/2009-LCN-channel-switch.pdf) attacks.

## CLI Usage
`attack -t quiet`