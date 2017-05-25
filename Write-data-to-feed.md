
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|   
|Execute|AT+MGWF=mode,"feedname","data","api key"|-|Write data to feed| 
  

### Parameter Description
|Parameter name|Value|Meaning|
|-----|:-----:|:-----:|     
|mode|0|Write data to feed without need of Api key|
|mode|1|Write data to feed with Api key|
|feedname|Name of feed||
|data|String up to 1024 chars||
|api key|String up to 1024 chars (Can leave it empty if mode is set as 0)||