## About G-codes
[<--- Home](Home)<br>
<b> G-code (also RS-274)</b>, which has many variants, is the common name for the most widely used numerical control (NC) programming language. It is used mainly in computer-aided manufacturing for controlling automated machine tools. G-code is sometimes called <i>G programming language</i>.
<br><br>
In fundamental terms, G-code is a language in which people tell computerized machine tools how to make something. The how is defined by instructions on where to move, how fast to move, and through what path to move. The most common situation is that, within a machine tool, a cutting tool is moved according to these instructions through a toolpath, cutting away excess material to leave only the finished workpiece. The same concept also extends to noncutting tools such as forming or burnishing tools, photoplotting, additive methods such as 3D printing, and measuring instruments
### Common letter addresses
- <b>G</b><br> Address for preparatory commands. G commands often tell the control what kind of motion is wanted (e.g., rapid positioning, linear feed, circular feed, fixed cycle) or what offset value to use.
- <b>M</b><br> Miscellaneous function. Action code, auxiliary command; descriptions vary. Many M-codes call for machine functions, which is why people often say that the "M" stands for "machine", although it was not intended to.
- <b>N</b><br> Line (block) number in program. System parameter number to be changed using G10
- <b>O</b><br> Program name. For example, O4501. For many years it was common for CNC control displays to use slashed zero glyphs to ensure effortless distinction of letter "O" from digit "0". Today's GUI controls often have a choice of fonts, like a PC does.
- <b>X</b><br> Absolute or incremental position of X axis. Also defines dwell time on some machines (instead of "P" or "U").
- <b>Y</b><br> Absolute or incremental position of Y axis 	
- <b>Z</b><br> Absolute or incremental position of Z axis. The main spindle's axis of rotation often determines which axis of a machine tool is labeled as Z.