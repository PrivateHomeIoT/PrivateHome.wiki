# MQTT communication (only for interested people)

## General information
* Every message is encrypted with AES 128bit CBC --> random IVs
* general message structure: ```<16 byte IV><encrypted message>```
* The ESPFirmware expects to get a uint8_t* or byte* as MQTT-message.
* The server gets a comma-seperated array of ints between 0 and 255.

## MQTT-Subscriptions of the ESP

##### ```home/switch/cmd/<randomCode with 10 chars [a-Z0-9]>```
* transmits control signals
* only output available
* random code changes when the ESP or the server reboots
* random code can be changed with a setup message
* message protocol: ```{"pin":<pinNumber as uInt8_t>, "value": <value as int 0...1023>}```

##### ```home/setup/<setupID ([a-Z0-9]) with 5 digits>```
* transmits configuration of the ESP    
* setupID is the ID entered in the initial setup 
* transmits always the entire configuration
* inputs are actually not implemented, but has to be send with the message  
* other allows you to add additional config values for that specific type 
* message protocol: 
```
{"randomCode":<randomCode with 10 chars [a-Z0-9]>, 
 "outputs":[{"pin":<pinNumber as uInt8_t>, "value": <value as int 0...1023>}, ...], 
 "inputs":[{"pin":<pinNumber as uInt8_t>, "inputType": <EnumKey as Int>}, ...], 
 "other":[{"id": <id as uInt8_t>, "otherType": <EnumKey as Int>, ...}, ...]}
```

### Enum inputType
```
digital = 0
analog  = 1
```

### Enum otherType
```
generic = 0
mhzSend = 1
mhzRecive = 2
ultrasonicDistance = 3
```

## MQTT-Subscriptions of the server

##### ```home/status/<randomCode with 10 chars [a-Z0-9]>```
* ability for receiving sensor values
* response of the ESP to output changes
* message protocol: ```{"pin":<pinNumber as uInt8_t>, "value": <value as decimal 0.0>)```

##### ```home/setupRequest/<setupID ([a-Z0-9]) with 5 digits>```
* send by the ESP to get the config
* server sends config
* message content is the setupID