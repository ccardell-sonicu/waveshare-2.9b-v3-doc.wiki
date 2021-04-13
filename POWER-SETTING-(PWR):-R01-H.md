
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
&ensp; 0 : External source power from VDH/VDL/VDHR pins.   
&ensp; **1 : Internal DC/DC function for generating VDH/VDL/VDHR. (Default).**   
