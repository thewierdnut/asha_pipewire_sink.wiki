## Bluetooth Device Information:
|                        |             |
|------------------------|-------------|
|Manufacturer Name       | Oticon      |
|Model number            | More 1      |
|Software revision string| 6.11.1.0.0  |
|Firmware revision string| 6.11.1.0.0  |
|Hardware revision string| "R02 "      |


## Bluetooth Services:
I've only listed the services/characteristics of which I have gleaned some information. 

### Service 7d74f4bd-c74a-4431-862c-cce884371592 
Another hearing aid status service, similar to 896c9518-d4ea-11e1-af45-58b035fea743
| UUID | Flags | Notes |
|------|-------|-------|
|f3f594f9-e210-48f3-85e2-4b0cf235a9d3|notify,read,write| Hearing aid volume (not streaming volume). Ranges from 0 to 255, and sends notifications when you use the external volume buttons |
|7be94a55-8d91-4592-bc0f-ea3664ccd3a9|read,write| The currently active profile |
|497eeb9e-b194-4f35-bc82-36fd300482a6|read| ascii serial number of paired device|
|c97d21d3-d79d-4df8-9230-bb33fa805f4e|read| ascii serial number of this device|
|24e1dff3-ae90-41bf-bfbd-2cf8df42bf87|notify, read| Battery level, from 0 to 10|