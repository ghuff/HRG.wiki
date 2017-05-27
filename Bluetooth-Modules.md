<table>

<tbody>

<tr>

<td><p></td>

</tr>

<tr>

<td>The code below can be used to adjust the parameters on the JY-MCU Bluetooth module using the <a href="[http://thingylab.com/wiki/hc06_linvor_1.5_at_command_set](http://thingylab.com/wiki/hc06_linvor_1.5_at_command_set)" class="urlextern" title="http://thingylab.com/wiki/hc06_linvor_1.5_at_command_set" rel="nofollow">HC06 (Linvor 1.5) AT Command Set</a> and an Arduino.</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td><pre class="code cpp"><span class="coMULTI">/*</td>

</tr>

<tr>

<td>Arduino sketch to change the parameters of the JY-MCU Bluetooth module.</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>*** Please note you need a 1 sec delay in-between AT commands ***</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>AT+BAUDx</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>- Use this command to change the baud rate</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>x-------rate</td>

</tr>

<tr>

<td>1-------1200</td>

</tr>

<tr>

<td>2-------2400</td>

</tr>

<tr>

<td>3-------4800</td>

</tr>

<tr>

<td>4-------9600</td>

</tr>

<tr>

<td>5------19200</td>

</tr>

<tr>

<td>6------38400</td>

</tr>

<tr>

<td>7------57600</td>

</tr>

<tr>

<td>8-----115200</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>AT+PINxxxx</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>- Any 4 digit combination can be used to set the PIN of the device.</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>AT+NAMExxxxx</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>- Set the name of the device up to 20 characters in length.</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>AT+VERSION</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>- Return the version of the device.</td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>*/</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td><span class="co2">#include &lt;SoftwareSerial.h&gt;</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td>SoftwareSerial mySerial<span class="br0">&#40;</span><span class="nu0">11</span>, <span class="nu0">10</span><span class="br0">&#41;</span><span class="sy4">;</span> <span class="co1">// RX, TX</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td><span class="kw4">void</span> setup<span class="br0">&#40;</span><span class="br0">&#41;</span></td>

</tr>

<tr>

<td><span class="br0">&#123;</span></td>

</tr>

<tr>

<td>mySerial.<span class="me1">begin</span><span class="br0">&#40;</span><span class="nu0">9600</span><span class="br0">&#41;</span><span class="sy4">;</span></td>

</tr>

<tr>

<td>delay<span class="br0">&#40;</span><span class="nu0">1000</span><span class="br0">&#41;</span><span class="sy4">;</span></td>

</tr>

<tr>

<td>mySerial.<span class="me1">print</span><span class="br0">&#40;</span><span class="st0">&quot;AT+BAUD8&quot;</span><span class="br0">&#41;</span><span class="sy4">;</span> <span class="co1">// Set baud rate to 115200</span></td>

</tr>

<tr>

<td>delay<span class="br0">&#40;</span><span class="nu0">1000</span><span class="br0">&#41;</span><span class="sy4">;</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td><span class="co1">// mySerial.begin(115200);</span></td>

</tr>

<tr>

<td><span class="co1">// delay(1000);</span></td>

</tr>

<tr>

<td><span class="co1">// mySerial.print(&quot;AT+BAUD4&quot;); // Set baud rate to 9600</span></td>

</tr>

<tr>

<td><span class="co1">// delay(1000);</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td><span class="co1">// mySerial.begin(9600);</span></td>

</tr>

<tr>

<td><span class="co1">// delay(1000);</span></td>

</tr>

<tr>

<td><span class="co1">// mySerial.print(&quot;AT+NAMEBriantsBTMod&quot;);</span></td>

</tr>

<tr>

<td><span class="co1">// delay(1000);</span></td>

</tr>

<tr>

<td><span class="br0">&#125;</span></td>

</tr>

<tr>

<td>&nbsp;</td>

</tr>

<tr>

<td><span class="kw4">void</span> loop<span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#123;</span></td>

</tr>

<tr>

<td><span class="co1">// Nothing needed here</span></td>

</tr>

<tr>

<td><span class="br0">&#125;</span></pre></td>

</tr>

</tbody>

</table>

The Rubik's Cube is the most popular puzzle on the World. Learn how to solve it with [the easiest method](https://ruwix.com/the-rubiks-cube/how-to-solve-the-rubiks-cube-beginners-method/).