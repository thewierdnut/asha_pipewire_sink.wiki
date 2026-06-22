Device support status: 

| Device                | Adapter             | Status  | Comments   
| --------------------- | ------------------- | ------- | ---------- 
| [Starkey Arc AI](https://github.com/thewierdnut/asha_pipewire_sink/wiki/Starkey-Arc-AI)        | ASUS USB-BT500      | Partial | Works reliably for one ear. ASUS does not support DLE. |
| Starkey Arc AI        | Intel Wi-Fi 6 AX200 | Good    | Have to force 2M PHY on, but works for both ears.         |
| Starkey Arc AI        | Intel Wi-Fi 6 AX210 | Good    | Works with or without 2M PHY                          |
| Starkey Arc AI        | Foxconn / Hon Hai Mediatek | Good    | Fails at kernel 6.1, works with kernel 6.10. Requires CAP_NET_RAW |
| Starkey Arc AI        | BCM2711 / Raspberry Pi 4B | Good    | No phy2m support. Does not work with 2.4 ghz wifi connected. |
| [Signias Styletto 7AX](https://github.com/thewierdnut/asha_pipewire_sink/wiki/Signia-Styletto-7AX) | Intel AX211         | Fair    | Works in one ear reliably, works in both ears with some stuttering due to interference|
| MED-EL Hearing Device | Intel Wi-Fi 6 AX200 | Fair    | Stereo works, some stuttering                             |
| MED-EL AudioStream | Intel Wi-Fi 6 AX210 | Fair    | Difficult to get connected, but works fine afterwards       |
| [Oticon More 1](https://github.com/thewierdnut/asha_pipewire_sink/wiki/Oticon-More-1) | Intel Wi-Fi 6 AX200 | Good    | Works well, unless another device tries to take it over.        |
| [Oticon More 1](https://github.com/thewierdnut/asha_pipewire_sink/wiki/Oticon-More-1) | Intel Wi-Fi 6 AX210 | Good    | Works well. Restart sometimes needed to reconnect.        |
| Oticon Real 1 Minirite R | Intel AX210 | Good | Stable, as long as 2M PHY is enabled |
| Bernafon Alpha 3 ITC | Foxconn / Hon Hai MediaTek | Good | Requires CAP_NET_RAW access to set the celength |
| Bernafon Alpha 3 ITC | Intel AX200 | Good | Some audio drops, but stable. |
| Cochlear Nucleus 7   | MediaTek MT7922 | None | Does not work. This device initiates its own parameter update, which causes the kernel to ignore any parameter we set. Recommend setting CAP_NET_RAW on the asha_pipewire_sink binary. |
| Cochlear Nucleus 7   | BCM20703A1 | Poor | Requires CAP_NET_RAW, Extremely low range |
| TruHearing TH 7      | Lite-On 04ca:4005 | Poor | One ear works for a few seconds at a time. This Lite-On chip does not appear to support DLE |
|Signia Pure Charge&Go IX 7| Intel Wi-Fi 6 AX200 | Good| Basically Stable|
| TruHearing TH 7      | Lite-On 04ca:4005 | Poor | One ear works for a few seconds at a time. This Lite-On chip does not appear to support DLE |
| Widex Moment 330 | Edimax BT8500 | Bad | A few seconds of time for just one ear. Traces show that this dongle does not use DLE. |
| Resound Vivia 4060S | Mediatek MT7921 | Poor | Audio works for about 30 seconds at a time. |