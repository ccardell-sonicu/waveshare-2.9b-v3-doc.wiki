| Action                             |  W/R  |  C/D  |   D7  |  D6   |  D5   |  D4   |  D3   |  D2   |  D1    |  D0    |     |  
| :----:                             | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---:  | :---:  |:---:|  
| Selecting Internal/External Power  |   0   |   0   |   0   |   0   |   0   |   0   |   0   |   0   |   0    |   1    | 01H |  
|                                    |   0   |   1   |   -   |   -   |   -   |   -   |   -   |   -   | VDS_EN | VDG_EN | 03H |


**RES[1:0]**: Display Resolution setting (source x gate)  
&ensp; 00b: 96x230 (Default) Active source channels: S0 ~ S95. Active gate channels: G0 ~ G229.   
&ensp; 01b: 96x252 Active source channels: S0 ~ S95. Active gate channels: G0 ~ G251.  
&ensp; 10b: 128x296 Active source channels: S0 ~ S127. Active gate channels: G0 ~ G295.  
&ensp; 11b: 160x296 Active source channels: S0 ~ S159. Active gate channels: G0 ~ G295.  
 
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R00_PSR_1.png)

REG: LUT selection  
&ensp; **0: LUT from OTP. (Default)**  
&ensp; 1: LUT from register. 
  
KW/R: Black / White / Red  
&ensp; **0: Pixel with Black/White/Red, KWR mode. (Default)**  
&ensp; 1: Pixel with Black/White, KW mode.
   
UD: Gate Scan Direction maximum resolution active resolution  
&ensp; 0: Scan down. First line to Last line: Gn-1 → Gn-2 → Gn-3 → ...→ G0  
&ensp; **1: Scan up. (Default)** First line to Last line: G0→G1→G2→ ... ... . → Gn-1 

SHL: Source Shift Direction  
&ensp; 0: Shift left. First data to Last data: Sn-1 ? Sn-2 ? Sn-3 ? ... ? S0  
&ensp; **1: Shift right. (Default)** First data to Last data: S0 →S1 → S2 → ... ... . → Sn-1  

SHD_N: Booster Switch  
&ensp; 0: Booster OFF  
&ensp; **1: Booster ON (Default)**  
When SHD_N becomes LOW, charge pump will be turned OFF, register and SRAM data will keep until VDD OFF. And Source/Gate/Border/VCOM will be released to floating.  

RST_N: Soft Reset  
&ensp; 0: Reset. Booster OFF, Register data are set to their default values, all drivers will be reset, and all functions will
Be disabled. Source/Gate/Border/VCOM will be released to floating.  
&ensp; **1: No effect (Default).**  