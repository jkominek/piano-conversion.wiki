Since this project is intended to be assembled by a variety of sources, I'm going to try and use parts which have a number of interchangeable replacements. This effort is even more critical with the on-going chip shortages.

The alternatives listed have NOT all been tested! Probably none of them have been tested! They looked ok on very quick inspection of the data sheet. You should double check these things. Obviously the footprint and pinouts will need to match, and I'll make a quick note of the most important other attribute to look out for.

"Count" is how many you'd need for an absolutely maxed out version of this project.

"Boards" is a rough indicator of which boards you'll find the part used on. **A**DC, **M**ain, (**U**SB) Link, **L**ED Power, MI**D**I, **P**edal. A question mark indicates the part is optional on that part.

(𝔍) next to a part number indicates that it is, or was, available in the JLCPCB SMT parts catalog. I don't distinguish between basic and extended parts. This does not, and cannot indicate actual availability for purchase at any particular time in the future.

<table>
<tr>
<td>Count</td>
<td>Boards</td>
<td>Function</td>
<td>Designed / tested</td>
<td>Footprint</td>
<td>Supply</td>
<td>Alternatives</td>
<td>Important</td>
</tr>
<td>9</td>
<td>A M</td>
<td>MCU</td>
<td>STM32H743</td>
<td>TQFP-144</td>
<td>3.3V</td>
<td>STM32H743/STM32H753 in 1 and 2MB flash. All 𝔍</td>
<td></td>
</td>
<tr>
<td>16</td>
<td>A M U</td>
<td>RS-485 transceiver</td>
<td>ISL83490 (𝔍)</td>
<td>SOIC-8</td>
<td>3.3V</td>
<td>MAX14789E (𝔍), ADM4857ARZ, MAX3077EESA (𝔍)</td>
<td>Full duplex, >=3Mbps</td>
</tr>
<tr>
<td>48</td>
<td>A</td>
<td>Quad op amp</td>
<td>LM324LVIPWR (𝔍)</td>
<td>TSSOP-14</td>
<td>3.3V</td>
<td>MCP6L04T-E/ST (𝔍), RS8754XQ (𝔍), MCP6V84-E/ST, TLV4314QPWRQ1</td>
<td>Low noise, low bias current</td>
</tr>
<tr>
<td>9</td>
<td>A M</td>
<td>3.3V Switching Regulator</td>
<td>VR05S3V3</td>
<td>3 SIP / TO-220</td>
<td>5V</td>
<td>MEZD71201A-F (tall!)</td>
<td>Minimal external circuitry</td>
</tr>
<tr>
<td>8</td>
<td>A</td>
<td>4.5V Linear Regulator</td>
<td></td>
<td>SOT-23-5</td>
<td>5V</td>
<td>LP2985AIM5X-4.5/NOPB, LP2985AIM5-4.5/NOPB (𝔍), RP130N451D-TR-FE, TCR2EF45,LM(CT (???)</td>
<td>Low noise</td>
</tr>
<tr>
<td>8</td>
<td>A</td>
<td>3.3V Linear Regulator</td>
<td></td>
<td>SOT-23-5</td>
<td>5V</td>
<td>TCR3UF33A NCP115ASN330T2G AP2127K-3.3TRG1 WL9003S5-33 LN1154B332MR-G LP3992-33B5F BCT2019EUKV33</td>
<td>Low noise</td>
</tr>
<tr>
<td>8</td>
<td>A</td>
<td>2.0V Precision Voltage Reference</td>
<td></td>
<td>SOT-23-5</td>
<td>5V</td>
<td>MAX8510@1.8V LM4120IM5-2.0 REF2920</td>
<td>Low noise</td>
</tr>
<tr>
<td>1-9</td>
<td>A? M</td>
<td>USB ESD Protection</td>
<td>USBLC6-2SC6 (𝔍)</td>
<td>SOT-23-6</td>
<td>n/a</td>
<td>MAX3207EAUT (𝔍) (current board revs would need bodge wire!)</td>
<td>USB appropriate</td>
</tr>
<tr>
<td>1</td>
<td>M</td>
<td>20MHz oscillator</td>
<td>O 20,0-JO32-B-1V3-1-T1-LF</td>
<td>"4-SMD"</td>
<td>3.3V</td>
<td>OT322520MJBA4SL Q33310F70051500</td>
<td>Absolute and temperature stability</td>
</tr>
<tr>
<td>1</td>
<td>M</td>
<td>MicroSD card socket</td>
<td>114-00841-68</td>
<td>unique?</td>
<td>n/a</td>
<td></td>
<td></td>
</tr>
<tr>
<td>9</td>
<td>M</td>
<td>N-channel FET</td>
<td></td>
<td>SOT-23-3</td>
<td>n/a</td>
<td>PMV15ENEAR, DMG3414UN, KI2312, 2N7002 (𝔍)</td>
<td>On @ 3.3Vgs; cost</td>
</tr>
<tr>
<td>8</td>
<td>M</td>
<td>P-channel FET</td>
<td>SI2365EDS-T1-GE3</td>
<td>SOT-23-3</td>
<td>n/a</td>
<td>AP3415E, AO3400-SOT23 (𝔍)</td>
<td><50mOhm Rdson @ -4.5Vgs</td>
</tr>
<tr>
<td>8</td>
<td>L</td>
<td>Single op amp</td>
<td>MCP6V51</td>
<td>MSOP-8</td>
<td> >=12V</td>
<td></td>
<td>Low drift</td>
</tr>
<tr>
<td>8</td>
<td>L</td>
<td>N-chan Power MOSFET</td>
<td>IRF610</td>
<td>TO-220</td>
<td>n/a</td>
<td>too many to count</td>
<td>Broad linear region, fully on @ <12V. Pins are GDS</td>
</tr>
<tr>
<td>17</td>
<td>A M L</td>
<td>Indicator LEDs</td>
<td>Various</td>
<td>0805</td>
<td>n/a</td>
<td></td>
<td> >=20mA continuous current, Pretty colors</td>
</tr>
<tr>
<td>1</td>
<td>L?</td>
<td>I2C I/O</td>
<td>MCP23017</td>
<td>SOIC-28</td>
<td>3.3V</td>
<td>Might not be any</td>
<td>Features</td>
</tr>
<tr>
<td>1</td>
<td>D</td>
<td>8MHz oscillator</td>
<td>O 8,0-JO32-B-1V3-1-T1-LF</td>
<td>"4-SMD"</td>
<td>3.3V</td>
<td>OT32258MJBA4SL ; Other frequencies also options</td>
<td>Cheap</td>
</tr>
<tr>
<td>1</td>
<td>D</td>
<td>I2C UART</td>
<td>SC16IS740</td>
<td>TSSOP-16</td>
<td>3.3V</td>
<td>Nothing?</td>
<td>Software compatibility with original part?</td>
</tr>
<tr>
<td>1</td>
<td>D</td>
<td>Optoisolator</td>
<td>TLP185(SE</td>
<td>SOIC-6</td>
<td>n/a</td>
<td>TLP183(TPL,E</td>
<td>Footprint; Consult MIDI spec</td>
</tr>
<tr>
<td>1</td>
<td>D</td>
<td>Open drain buffer</td>
<td>74LVC1G07GW</td>
<td>SC-70-5</td>
<td>n/a</td>
<td>SN74LVC1G07DBVR</td>
<td></td>
</tr>
<tr>
<td>1</td>
<td>P</td>
<td>I2C ADC</td>
<td>ADS7830</td>
<td>TSSOP-16</td>
<td>3.3V</td>
<td></td>
<td></td>
</tr>
<tr>
<td>4</td>
<td>D</td>
<td>Pedal jack</td>
<td>SJ-63053A</td>
<td>custom</td>
<td>n/a</td>
<td></td>
<td>Footprint only</td>
</tr>
<tr>
<td>4</td>
<td>M</td>
<td>Dual 8P8C connectors</td>
<td>E5908-0T0343-L</td>
<td>custom?</td>
<td></td>
<td></td>
<td>Footprint</td>
</tr>
<tr>
<td>8</td>
<td>A</td>
<td>Single 8P8C connector</td>
<td>54601-908WPLF</td>
<td>custom?</td>
<td></td>
<td></td>
<td>Footprint</td>
</tr>
<tr>
<td>4</td>
<td>D P L</td>
<td>NPN BJT</td>
<td></td>
<td>SOT-23-3</td>
<td>n/a</td>
<td></td>
<td>DC gain; low cost</td>
</tr>
<tr>
<td>8</td>
<td>L</td>
<td>Through-hole resistors</td>
<td>many</td>
<td>many</td>
<td>n/a</td>
<td></td>
<td>Lowest thermal coefficient you can afford; absolute tolerance irrelevant</td>
</tr>
<tr>
<td>176</td>
<td>A</td>
<td>TIA Feedback resistors</td>
<td>many</td>
<td>0805</td>
<td>n/a</td>
<td></td>
<td>Low noise, low thermal coefficient, <=2% absolute tolerance</td>
</tr>
</table>

# Notes

## General
If you're having trouble getting the RS-485 transceivers, you could probably use LVDS tranceivers. Note LVDS and RS485 aren't compatible, so you'd have to decide to use them for the entire project, no mixing and matching! I haven't tested it (and have no plans to do so), but there are pin-compatible LVDS transceivers like the SN75LVDS179D that you could drop in instead of the RS-485 transceiver.

## LED power board
Definitely some parts missing off the LED power board. The design may shift.

## ADC Board
The ADC board has only been tested with switching regulators, like the listed VRVxxx part. A linear regulator should also work.

A linear regulator would produce less electrical noise, and more heat. If you were to write special firmware for the ADC board which drew much more current than the stock firmware, the heat may become an issue.

If you want to try and use a linear regulator for the digital +3.3VDC on the ADC board, the main characteristics of interest would be low quiescent current, and the lowest possible junction-to-ambient thermal resistance. The MCP1825S-3302E/AB claims a typical resistance of 29.4C/W, and was the lowest I found in a half-hearted search.

A final determination of what sorts of regulator you should use, and what sorts of regulators you could use here, will have to wait for "final completion" of the ADC board.