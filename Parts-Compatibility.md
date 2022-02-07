Since this project is intended to be assembled by a variety of sources, I'm going to try and use parts which have a number of interchangeable replacements. This effort is even more critical with the on-going chip shortages.

The alternatives listed have NOT all been tested! Probably none of them have been tested! They looked ok on very quick inspection of the data sheet. You should double check these things. Obviously the footprint and pinouts will need to match, and I'll make a quick note of the most important other attribute to look out for.

"Boards" is a rough indicator of which boards you'll find the part used on. **A**DC, **M**ain, (**U**SB) Link, **L**ED Power, MI**D**I, **P**edal. A question mark indicates the part is optional on that part.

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
<tr>
<td>A M</td>
<td>3.3V Switching Regulator</td>
<td></td>
<td>3 SIP / TO-220</td>
<td>5V</td>
<td></td>
<td>Minimal external circuitry</td>
</tr>
<tr>
<td>A? M</td>
<td>USB ESD Protection</td>
<td>USBLC6-2SC6</td>
<td>SOT-23-6</td>
<td>n/a</td>
<td>MAX3207EAUT (current board revs would need bodge wire!)</td>
<td>USB appropriate</td>
</tr>
<tr>
<td>M</td>
<td>20MHz oscillator</td>
<td>?</td>
<td>?</td>
<td>3.3V</td>
<td></td>
<td>Absolute and temperature stability</td>
</tr>
<tr>
<td>M</td>
<td>MicroSD card socket</td>
<td>?</td>
<td>custom?</td>
<td>n/a</td>
<td></td>
<td></td>
</tr>
<tr>
<td>M</td>
<td>N-channel FET</td>
<td>?</td>
<td>SOT-23-3</td>
<td>n/a</td>
<td></td>
<td>Low Rdson</td>
</tr>
<tr>
<td>M</td>
<td>P-channel FET</td>
<td>?</td>
<td>SOT-23-3</td>
<td>n/a</td>
<td></td>
<td>Low Rdson</td>
</tr>
<tr>
<td>L</td>
<td>Single op amp</td>
<td>MCP6V51</td>
<td>MSOP-8</td>
<td> >=12V</td>
<td></td>
<td>Low drift</td>
</tr>
<tr>
<td>L</td>
<td>Power MOSFET</td>
<td>?</td>
<td>TO-220</td>
<td>n/a</td>
<td></td>
<td>Broad linear region</td>
</tr>
<tr>
<td>A M L</td>
<td>Indicator LEDs</td>
<td>Various</td>
<td>0805</td>
<td>n/a</td>
<td></td>
<td> >=20mA continuous current, Pretty colors</td>
</tr>
<tr>
<td>L?</td>
<td>I2C I/O</td>
<td>MCP23017</td>
<td>SOIC-28</td>
<td>3.3V</td>
<td>Might not be any</td>
<td>Features</td>
</tr>
<tr>
<td>D</td>
<td>8MHz oscillator</td>
<td>?</td>
<td>?</td>
<td>3.3V</td>
<td>Lots of options, including other frequencies</td>
<td>Cheap</td>
</tr>
<tr>
<td>D</td>
<td>I2C UART</td>
<td>SC16IS740</td>
<td>TSSOP-16</td>
<td>3.3V</td>
<td></td>
<td>Software compatibility with original part?</td>
</tr>
<tr>
<td>D</td>
<td>Optoisolator</td>
<td>TLP185(SE</td>
<td>SOIC-6</td>
<td>n/a</td>
<td></td>
<td>Consult MIDI spec</td>
</tr>
<tr>
<td>D</td>
<td>NOT gate</td>
<td>74LVC1G07</td>
<td>SC-70-5</td>
<td>n/a</td>
<td></td>
<td></td>
</tr>
<tr>
<td>P</td>
<td>I2C ADC</td>
<td>ADS7830</td>
<td>TSSOP-16</td>
<td>3.3V</td>
<td></td>
<td></td>
</tr>
<tr>
<td>D</td>
<td>Pedal jack</td>
<td>SJ-63053A</td>
<td>custom</td>
<td>n/a</td>
<td></td>
<td>Footprint only</td>
</tr>
</table>

Definitely some parts missing off the LED power board. The design may shift.