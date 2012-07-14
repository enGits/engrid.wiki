***This page is still under development...***

Mediawiki format template for images:
```
<center>
{| width="600px"
|| <a id="Figure-1" href="images/image_file.extension">
[[images/image_file.extension|width=600px]]</a> 
|-
|| Figure 1: Here you can place any text.
|}
</center>
```
Example below can be seen [here](Complete Mesh for a damper in a duct %28starting from an STL geometry%29#wiki-Figure-5):
```
<center>
{|
|| <a id="Figure-5" href="images/tutorial_01_06.png">
[[images/tutorial_01_06.png|width=500px]]</a> 
|-
|| Figure 5: Create Surface Mesh - You can copy from the code below:
<pre>
damper_top = 0.05;
damper_bottom = 0.05;
damper_left = 0.05;
damper_right = 0.05;
damper_back = 0.05;
</pre>
|}
</center>
```
