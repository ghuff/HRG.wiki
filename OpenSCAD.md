<table>

<tbody>

<tr>

<td><h1 class="sectionedit1" id="mcad">MCAD</h1></td>

</tr>

<tr>

<td><div class="level1"></td>

</tr>

<tr>

<td><p></td>

</tr>

<tr>

<td>Each OpenSCAD release bundles an up-to-date copy of the <a href="[https://github.com/openscad/MCAD](https://github.com/openscad/MCAD)" class="urlextern" title="https://github.com/openscad/MCAD" rel="nofollow">MCAD Standard Library</a>. The code isn&#039;t that great, but it does appear to have a few useful things. Most notably, it includes metric nut and bolt holes.</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td></div></td>

</tr>

<tr>

<td><h1 class="sectionedit2" id="dimensioning">Dimensioning</h1></td>

</tr>

<tr>

<td><div class="level1"></td>

</tr>

<tr>

<td><p></td>

</tr>

<tr>

<td>OpenSCAD internally represents geometry using an arbitrary length unit (call it a <code>unit</code>). The export tool decides on the correspondence between <code>units</code> and real lengths (for example, Skeinforge defaults to 1 <code>unit</code> = 1 mm). For most structures, this doesn&#039;t pose a problem, but if you are trying to match the scaling of parts you don&#039;t control, you need to decide what a <code>unit</code> actually means. Additionally, the datasheets for different parts might work in mils or mm, and you need to be able to easily interoperate with them.</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td><p></td>

</tr>

<tr>

<td>This task can be simplified using these OpenSCAD functions to explicitly annotate dimensions. Note that there is an implicit assumption that 1 <code>unit</code> = 1 mm. There is nothing sacred about this assumption, but there&#039;s nothing wrong with it either. You will still need to set a proper correspondence in the export tool.</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td><pre class="code">//</td>

</tr>

<tr>

<td>// Dimensioning functions</td>

</tr>

<tr>

<td>//</td>

</tr>

<tr>

<td>// OpenSCAD works in dimensionless units (though most output pipelines default</td>

</tr>

<tr>

<td>// to assuming that one unit is one millimiter). For this reason, actual</td>

</tr>

<tr>

<td>// dimensioned quantites should be expressed using the conversion functions</td>

</tr>

<tr>

<td>// below.</td>

</tr>

<tr>

<td>//</td>

</tr>

<tr>

<td>// Convert from mm to common scale.</td>

</tr>

<tr>

<td>function mm(q) = q;</td>

</tr>

<tr>

<td>// Convert from cm to common scale.</td>

</tr>

<tr>

<td>function cm(q) = mm(10 * q);</td>

</tr>

<tr>

<td>// Convert from inches to common scale.</td>

</tr>

<tr>

<td>function inch(q) = mm(25.4 * q);</td>

</tr>

<tr>

<td>// Convert from mil to common scale.</td>

</tr>

<tr>

<td>function mil(q) = mm(inch(q / 1000));</pre></td>

</tr>

<tr>

<td><p></td>

</tr>

<tr>

<td>Hopefully these functions will be working their way into the MCAD standard library.</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td></div></td>

</tr>

<tr>

<td><h1 class="sectionedit3" id="setting_facet_scale">Setting Facet Scale</h1></td>

</tr>

<tr>

<td><div class="level1"></td>

</tr>

<tr>

<td><p></td>

</tr>

<tr>

<td>You may have noticed that, depending on the scale at which you are working, cylinders and spheres are highly faceted. The internal CSG representation of OpenSCAD can&#039;t really work with curved surfaces, so they are automatically borken down into facets. The easiest way to control faceting behavior is with the <code>$fs</code> variable, which controls the minimum facet size. You need to set this variable appropriately for your scale, keeping in mind the actual positioning accuracy of your output device:</td>

</tr>

<tr>

<td></p></td>

</tr>

<tr>

<td><pre class="code">// If I am working at the centimeter scale, 1 mm facets might be a good idea (or perhaps 0.5 mm).</td>

</tr>

<tr>

<td>$fs = mm(1);</pre></td>

</tr>

<tr>

<td></div></td>

</tr>

</tbody>

</table>