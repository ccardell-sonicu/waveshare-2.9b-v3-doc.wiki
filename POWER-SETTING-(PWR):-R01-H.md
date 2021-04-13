
<table>
  <tr>
    <th align="center">Action</th>
    <th align="center">W/R</th>
    <th align="center">C/D</th>
    <th align="center">D7</th>
    <th align="center">D6</th>
    <th align="center">D5</th>
    <th align="center">D4</th>
    <th align="center">D3</th>
    <th align="center">D2</th>
    <th align="center">D1</th>
    <th align="center">D0</th>
  </tr>
  <tr>
    <td rowspan="6" align="center">Selecting Internal/External Power</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">01H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">VDS_EN</td>
    <td align="center">VDG_EN</td>
    <td align="center">03H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td align="center">VCOM_HV</td>
    <td colspan="2" align="center">VGHL_LV[1:0]</td>
    <td align="center">00H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td colspan="6" align="center">VDH[5:0]</td>
    <td align="center">26H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td colspan="6" align="center">VDL[5:0]</td>
    <td align="center">26H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">-</td>
    <td align="center">-</td>
    <td colspan="6" align="center">VDHR[5:0]</td>
    <td align="center">03H</td>
  </tr>
</table>

**VDS_EN**: Source power selection  
&ensp; 0: External source power from VDH/VDL/VDHR pins.   
&ensp; **1: Internal DC/DC function for generating VDH/VDL/VDHR. (Default).**   

**VDG_EN**: Gate power selection  
0 : External gate power from VGH/VGL pins  
**1 : Internal DC/DC function for generating VGH/VGL. (Default)**  

**VCOM_HV**: VCOM Voltage Level  
**0 : VCOMH=VDH+VCOM_DC, VCOML=VDL+VCOM_DC. (Default)**  
1 : VCOMH=VGH, VCOML=VGL  

**VGHL_LV[1:0]:** VGH / VGL Voltage Level selection.  
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R01_PWR_1.png)

**VDH[5:0]:** Internal VDH power selection for B/W pixel. **(Default value: 100110b)**
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R01_PWR_2.png)


**VDL[5:0]:** Internal VDL power selection for B/W pixel. **(Default value: 100110b)**
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R01_PWR_3_1.png)
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R01_PWR_3_2.png)


**VDHR[5:0]:** Internal VDHR power selection for Red pixel. **(Default value: 000011b)**
![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R01_PWR_4.png)
