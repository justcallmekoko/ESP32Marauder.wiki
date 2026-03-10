# Channel Switch
During the channel switch attack, the Marauder device sends specially crafted frames which force target devices to switch to a channel other than the one their associated WiFi access point occupies, degrading or completely stopping communications between client devices and the access point. In order to perform the attack, you must [Scan APs](scan-aps) and [Select](select-aps) a target access point before executing the attack itself. For more information, please see this PDF detailing [Channel Switch](https://www.uni-ulm.de/fileadmin/website_uni_ulm/iui.inst.100/institut/verz-ma-ehedem/schaub/2009-LCN-channel-switch.pdf) attacks.

## CLI Usage
`attack -t csa`