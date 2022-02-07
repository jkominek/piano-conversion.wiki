Since this project is intended to be assembled by a variety of sources, I'm going to try and use parts which have a number of interchangeable replacements. This effort is even more critical with the on-going chip shortages.

The alternatives listed have NOT all been tested! Probably none of them have been tested! They looked ok on very quick inspection of the data sheet. You should double check these things. Obviously the footprint and pinouts will need to match, and I'll make a quick note of the most important other attribute to look out for.

"Boards" is a rough indicator of which boards you'll find the part used on. **A**DC, **M**ain, (**U**SB) Link, **L**ED Power, **M**IDI, **P**edal

<table>
<tr>
<td>Boards</td>
<td>Function</td>
<td>Designed / tested</td>
<td>Footprint</td>
<td>Supply</td>
<td>Alternatives</td>
<td>Important</td>
</tr>
<td>A M</td>
<td>MCU</td>
<td>STM32H743</td>
<td>TQFP-144</td>
<td>3.3V</td>
<td>STM32H753? 1MB or 2MB flash</td>
<td></td>
</td>
<tr>
<td>A M U</td>
<td>RS-485 transceiver</td>
<td>ISL83490</td>
<td>SOIC-8</td>
<td>3.3V</td>
<td>MAX14789E ADM4857ARZ MAX3077EESA</td>
<td>Full duplex, >=3Mbps</td>
</tr>
<tr>
<td>A</td>
<td>Quad op amp</td>
<td>LM324LVIPWR</td>
<td>TSSOP-14</td>
<td>3.3V</td>
<td>MCP6L04T-E/ST RS8754XQ MCP6V84-E/ST</td>
<td>Low noise, low bias current</td>
</tr>
</table>