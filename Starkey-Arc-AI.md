These are the primary hearing-aids used by the developer to test with. 

## Bluetooth Device Information:
|                        |             |
|------------------------|-------------|
|Manufacturer Name       | Audibel     |
|Model number            | Arc AI 1200 |
|Software revision string| 6.11.1.0.0  |
|Firmware revision string| 6.11.1.0.0  |
|Hardware revision string| "R02 "      |

## Quirks:
The left side tends to drop if you connect it second. I don't know if this is a asha_pipewire_sink bug, or something with these hearing-aids. Connecting the hearing-aids before streaming, or connecting the left hearing-aid first works fine. This behavior went away after an HA firmware update.

Sending a AudioControlPoint &lt;&lt;stop&gt;&gt; command does not result in a AudioStatusPoint notification. 

## Bluetooth Services:
I've only listed the services/characteristics of which I have gleaned some information. 
### Service 896c9518-d4ea-11e1-af45-58b035fea743
Some sort of hearing aid status service. This is similar to 7d74f4bd-c74a-4431-862c-cce884371592, but some of the characteristics are formatted differently, or use different units. 
| UUID | Flags | Notes |
|------|-------|-------|
|5446e448-d711-11e4-b9d6-1681e6b88ec1|notify, read, write, write-without-response| The settings for the "memory". |
|5446e255-d711-11e4-b9d6-1681e6b88ec1|notify, read, write, write-without-response| The settings for the "memory". |
|896c9770-d4ea-11e1-af49-58b035fea743|read,write,write-without-response| The "memory" currently selected. (i.e. "Normal", "Stream Boost", etc)|
|896c9950-d4ea-11e1-af56-58b035fea743|read|Ascii serial number of remote device|
|896c9932-d4ea-11e1-af55-58b035fea743|read|Ascii serial number of this device|
|896c990a-d4ea-11e1-af54-58b035fea743|read|0 for left, 1 for right, 2 for cross|
|60fb6208-9b02-468e-aba8-b702dd6f543a|notify,read|Two byte value. The first byte is battery level in percent. Second byte is a bit field, where 0 is eeprom access threshold, and 2 is optical sensor threshold|

### Service 48ddf118-efd0-48fc-8f44-b9b8e17be397
Some sort of device status/logging mechanism.
| UUID | Flags | Notes |
|------|-------|-------|
|38278651-76d7-4dee-83d8-894f3fa6bb99|notify| I get notifications from this all the time. I'll add some details below|

#### 38278651-76d7-4dee-83d8-894f3fa6bb99 behavior
This seems to have a two byte header, followed by a variable number of bytes.
| Header | Body      | Description | Notes |
|--------|-----------|-------------|-------|
| 00 14  | MM VV 00  | Volume changed. MM is 1 if muted, 0 otherwise, VV is value from 0 to 255 | This gets sent whenever I change the volume, either by writing to f3f594f9-e210-48f3-85e2-4b0cf235a9d3 or using the buttons on the hearing aid|
| 01 94  | MM        | MM 00 when muted, 01 otherwise. | This is triggered whenever I mute/unmute, but also when I start/stop streaming. I don't think it is directly related to the mute status, but may be indicating some other feature |
| 00 34  | SS        | Stream state, 01 Started, 02 stop, 03 syncing?. | ACP Start goes from 03 -> 01. ACP Stop goes to 02. I never hear audio when it is in state 03. If I turn on one hearing aid and then stream, it stays in state 03 for a while, and then switches to state 01 spontaneously. If I switch on the other hearing aid, it goes from 3 to 1 immediately.  |
| 00 24  | SS        | 05 when streaming 00 when not. | I haven't seen other values. Notifications and value matches a391c6f1-20bb-495a-abbf-2017098fbc61 |


### Service 7d74f4bd-c74a-4431-862c-cce884371592 
Another hearing aid status service, similar to 896c9518-d4ea-11e1-af45-58b035fea743
This service seems to be present on other hearing devices as well, and these hearing aids actually advertise their presence via LE Advertising events.
| UUID | Flags | Notes |
|------|-------|-------|
|f3f594f9-e210-48f3-85e2-4b0cf235a9d3|notify,read,write| Hearing aid volume (not streaming volume). Ranges from 0 to 255, and sends notifications when you use the external volume buttons |
|7be94a55-8d91-4592-bc0f-ea3664ccd3a9|read,write| The currently active "memory" or profile|
|a391c6f1-20bb-495a-abbf-2017098fbc61|notify,read,write| Profile index? Related to 7be94a55-8d91-4592-bc0f-ea3664ccd3a9 |
|497eeb9e-b194-4f35-bc82-36fd300482a6|read| ascii serial number of paired device|
|c97d21d3-d79d-4df8-9230-bb33fa805f4e|read| ascii serial number of this device|
|24e1dff3-ae90-41bf-bfbd-2cf8df42bf87|notify, read| Battery level, from 0 to 10|

### Service 8341f2b4-c013-4f04-8197-c4cdb42e26dc
I don't know what this is, but three out of the four characteristics crash the hearing aid when I attempt to read them. 
