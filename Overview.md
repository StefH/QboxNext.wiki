# Use Case
![](https://i.ibb.co/p67HZwW/overview.png)

## Flow
1. Qbox collects measurements from electricity meter and gas meter
2. Qbox send message to http://qserver.qurrent.nl, however this endpoint does not exists anymore
3. The PI Hole running on a PI Zero W returns the ip-address from the Web Api running in Azure Container
4. Qbox can now send the message to Web Api
5. The Web Api running as a Azure Container stores the state and measurements in Azure Table storage


### PI Hole
Use this command to link http://qserver.qurrent.nl to the ip-address from the Azure Container Instance 
``` sh
pihole -a hostrecord qserver.qurrent.nl 52.157.235.162
```