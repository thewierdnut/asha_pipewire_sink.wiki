These are the primary hearing-aids used by the developer to test with. 

## Bluetooth Device Information:
|                        |             |
|------------------------|-------------|
|Manufacturer Name       | Signia      |
|Model number            | Styletto 7AX|
|Software revision string| 7.5.0       |
|Firmware revision string| 10.70.0.0/20.19.852.2 |
|Hardware revision string| RF4 Rev.B   |

## Bluetooth Services:
I've only listed the services/characteristics of which we have gleaned some information. 

### Service 7d74f4bd-c74a-4431-862c-cce884371592 
| UUID | Flags | Notes |
|------|-------|-------|
|f3f594f9-e210-48f3-85e2-4b0cf235a9d3|notify,read,write| Hearing aid volume (not streaming volume). Ranges from 0 to 255|
|497eeb9e-b194-4f35-bc82-36fd300482a6|read| ascii serial number of paired device|
|c97d21d3-d79d-4df8-9230-bb33fa805f4e|read| ascii serial number of this device|
|24e1dff3-ae90-41bf-bfbd-2cf8df42bf87|notify, read| Battery level, from 0 to 10|
|4656d3ac-c2df-4096-96e7-713580b69ccd|notify, read, write| Profile index |
|a391c6f1-20bb-495a-abbf-2017098fbc61|notify, read, write| Profile index. Can change the profile by writing to the left device|