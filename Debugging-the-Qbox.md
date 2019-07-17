It's also possible to connect your Qbox to a Windows based system in order to test the connection and the WebApi.

This manual is based on the Linux version [Qserver_op_Raspberry_Pi3_installeren](https://qboxnext.miraheze.org/wiki/Qserver_op_Raspberry_Pi3_installeren).

### 0. Configure a static ip-address for your ethernet connection
![]( https://raw.githubusercontent.com/StefH/QboxNext/master/Tools/dhcpsrv2.5.2/ethernet_ipv4_settings.png)

### 1. Install dhcpsrv
Install this DhcpServer from https://www.dhcpserver.de

### 2. Use this configuration:
```
[SETTINGS]
IPPOOL_1=10.0.0.1-254
IPBIND_1=10.0.0.1
AssociateBindsToPools=1
Trace=1
DeleteOnRelease=0
ExpiredLeaseTimeout=3600
InstallAsService=7

[GENERAL]
LEASETIME=86400
NODETYPE=8
SUBNETMASK=255.255.255.0
AllowDNSQuery=0

[DNS-SETTINGS]
EnableDNS=1
DEFAULTIPADDR=10.0.0.1

[TFTP-SETTINGS]
EnableTFTP=0
ROOT=C:\Tools\dhcpsrv2.5.2\wwwroot
WritePermission=0

[HTTP-SETTINGS]
EnableHTTP=1
ROOT=C:\Tools\dhcpsrv2.5.2\wwwroot
```

Where **C:\Tools** is the location where **dhcpsrv** should be installed. This configuration makes sure that all DNS queries from a device (the QBox) resolve to 10.0.0.1 -> the static ip-address where the WebApi is running.

### 3. Connect QBox
Connect the Qbox using an ethernet cable to your pc, and if all is correct, dhcp server should list your Qbox:
![](https://raw.githubusercontent.com/StefH/QboxNext/master/Tools/dhcpsrv2.5.2/screen.png)


### 4. Receive the messages
When the WebApi started, the messages from the Qbox are correctly received.