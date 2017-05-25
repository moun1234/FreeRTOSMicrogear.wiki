## AT+CW - Config wifi connection
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|   
|Query|AT+CW?|CONNECTED <IP>,ERROR|Query AP status| 
|Execute|AT+CW="ssid","pass"|OK,Error|Connect to Ap|   

### Parameter Description
|Parameter name|Value|Meaning|
|-----|:-----:|:-----:|     
|ssid|String up to 64 chars||
|pass|String up to 64 chars||


