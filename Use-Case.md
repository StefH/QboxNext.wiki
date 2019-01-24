# Overview
![](https://github.com/StefH/QboxNext/blob/master/resources/overview.png)

## Flow
0. Qbox collects measurements from electricity meter and gas meter
1. Qbox send message to http://qserver.qurrent.nl, however this endpoint does not exists anymore
2. The PI Hole running on a PI Zero W returns the ip-address from the Web Api running in Azure Container
3. Qbox scan now send the message to Web Api
4. The Web Api stores the state and measurements in Azure Table storage