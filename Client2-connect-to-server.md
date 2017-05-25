
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|   
|Query|AT+CCS1?|OK,NONE,LISTENING,WAITING, WRITING, READING|Query CLIENT1 status| 
|Execute|AT+CCS1="ip",port|OK,Error|Connect to server with specific Ip and Port|   

### Parameter Description
|Parameter name|Value|Meaning|
|-----|:-----:|:-----:|     
|ip|String up to 64 chars||
|port|||