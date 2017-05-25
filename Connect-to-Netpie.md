
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|   
|Query|AT+MGCN?|OK,NOT CONNECTED|Query | 
|Execute|AT+MGCN="ip",port|OK,Error|Connect to server with specific IP and Port|   

### Parameter Description
|Parameter name|Value|Meaning|
|-----|:-----:|:-----:|     
|ip|String up to 64 chars||
|port|||