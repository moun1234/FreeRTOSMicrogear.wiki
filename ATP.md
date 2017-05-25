## ATP - Setup Push mode
  
|Type|Instruction|Response|Function|  
|-----|:-----:|:-----:|-----|   
|Execute|ATP=mode|OK,NONE|Set push mode for ESP8266|   

### Parameter Description
|Parameter name|Value|Meaning|
|-----|:-----:|:-----:|     
|mode|1|push on, ESP8266 will print MQTT message if there is incoming message|
|mode|0|push off, ESP8266 will silence if message is coming|

