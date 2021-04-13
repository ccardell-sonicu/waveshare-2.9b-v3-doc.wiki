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
    <td rowspan="2" align="center">Set Interval between VCOM and Data</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">0</td>
    <td align="center">1</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">0</td>
    <td align="center">50H</td>
  </tr>
  <tr>
    <td align="center">0</td>
    <td align="center">1</td>
    <td colspan="2" align="center">VBD[1:0]</td>
    <td colspan="2" align="center">DDX[1:0]</td>
    <td colspan="4" align="center">CDI[3:0]</td>
    <td align="center">D7H</td>
  </tr>
</table> 

This command indicates the interval of VCOM and data output. When setting the vertical back porch, the total blanking will be kept (20 Hsync).  

&ensp; **VBD[1:0]:** Border data selection  
&ensp; KWR mode (KW/R=0)
<div align="center">
<table>
  <tr>
    <th align="center">DDX[0]</th>
    <th align="center">VBD[1:0]</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="4" align="center">0</td>
    <td align="center">00</td>
    <td align="center">Floating</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTR</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTW</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTB</td>
  </tr>
<tr>
    <td rowspan="4" align="center">1 (Default)</td>
    <td align="center">00</td>
    <td align="center">LUTB</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTW</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTR</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">Floating</td>
  </tr>
</table> 
</div>
 
&ensp; KW mode (KW/R=1)
<div align="center">
<table>
  <tr>
    <th align="center">DDX[0]</th>
    <th align="center">VBD[1:0]</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="4" align="center">0</td>
    <td align="center">00</td>
    <td align="center">Floating</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTBW (1→0)</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTWB (0→1)</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">Floating</td>
  </tr>
<tr>
    <td rowspan="4" align="center">1 (Default)</td>
    <td align="center">00</td>
    <td align="center">Floating</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTWB (0→1)</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTBW (1→0)</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">Floating</td>
  </tr>
</table> 
</div>


**DDX[1:0]: Data polarity**.  
&ensp; Under KWR mode (KW/R=0):  
&ensp; &ensp; DDX[1] is for RED data.  
&ensp; &ensp; DDX[0] is for B/W data,

<div align="center">
<table>
  <tr>
    <th align="center">DDX[1:0]</th>
    <th align="center">Data {Red, B/W}</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="4" align="center">00</td>
    <td align="center">00</td>
    <td align="center">LUTW</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTB</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTR</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTR</td>
  </tr>
<tr>
    <td rowspan="4" align="center">01 (Default)</td>
    <td align="center">00</td>
    <td align="center">LUTB</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTW</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTR</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTR</td>
  </tr>
</table> 

<table>
  <tr>
    <th align="center">DDX[1:0]</th>
    <th align="center">Data {Red, B/W}</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="4" align="center">10</td>
    <td align="center">00</td>
    <td align="center">LUTR</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTR</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTW</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTB</td>
  </tr>
<tr>
    <td rowspan="4" align="center">11</td>
    <td align="center">00</td>
    <td align="center">LUTR</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTR</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTB</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTW</td>
  </tr>
</table> 
</div>


&ensp; Under KWR mode (KW/R=0):  
&ensp; &ensp; DDX[1]=0 is for KW mode with NEW/OLD.  
&ensp; &ensp; DDX[1]=1 is for KW mode without NEW/OLD,

<div align="center">
<table>
  <tr>
    <th align="center">DDX[1:0]</th>
    <th align="center">Data {NEW, OLD}</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="4" align="center">00</td>
    <td align="center">00</td>
    <td align="center">LUTWW (0→0)</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTBW (1→0)</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTWB (0→1)</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTBB (1→1)</td>
  </tr>
  <tr>
    <td rowspan="4" align="center">01 (Default)</td>
    <td align="center">00</td>
    <td align="center">LUTBB (0→0)</td>
  </tr>
  <tr>
    <td align="center">01</td>
    <td align="center">LUTWB (1→0)</td>
  </tr>
  <tr>
    <td align="center">10</td>
    <td align="center">LUTBW (0→1)</td>
  </tr>  
  <tr>
    <td align="center">11</td>
    <td align="center">LUTWW (1→1)</td>
  </tr>
</table> 

<table>
  <tr>
    <th align="center">DDX[1:0]</th>
    <th align="center">Data {NEW}</th>
    <th align="center">LUT</th>
  </tr>
  <tr>
    <td rowspan="2" align="center">10</td>
    <td align="center">0</td>
    <td align="center">LUTBW (1→0)</td>
  </tr>
  <tr>
    <td align="center">1</td>
    <td align="center">LUTWB (0→1)</td>
  </tr>
  <tr>
    <td rowspan="2" align="center">11 (Default)</td>
    <td align="center">0</td>
    <td align="center">LUTWB (1→0)</td>
  </tr>
  <tr>
    <td align="center">1</td>
    <td align="center">LUTBW (0→1)</td>
  </tr>
</table> 
</div>

![](https://github.com/ccardell-sonicu/waveshare-2.9b-v3-doc/blob/master/images/R50_CDI_1.png)