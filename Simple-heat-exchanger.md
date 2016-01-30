# Simple Heat Exchanger
This tutorial describes how to use enGrid in order to create a mesh with regions which is suitable to simulate conjugate heat transfer with OPENFOAM®'s chtMultiRegionSimpleFoam.

<font color=red>
<b>
This tutorial should be considered as a starting point and as an invitation to try and improve it. For the beginning it isn't much more than a collection of screen-shots. Please try it and if you get stuck ask for help. If you succeed, we would be very glad if you could use your experiences to improve this tutorial! I find it very difficult to write a good tutorial for enGrid, because most things are obvious to me, because I wrote most of the software.
</b>
</font>

The complete case with all meshing steps and the OPENFOAM® case set-up can be found here:

<a href="https://github.com/enGits/enGrid_SteadyChtExample">
https://github.com/enGits/enGrid_SteadyChtExample
</a>

## Geometry modelling with Blender

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/Blender_01.png">[[images/Tutorial_HeatExchanger/Blender_01.png|width=400px]]
</a></tr></td>
<tr><td>Geometry inside Blender</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_01.png">[[images/Tutorial_HeatExchanger/enGrid_01.png|width=400px]]
</a></tr></td>
<tr><td>Geometry after import of *.begc file</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_02.png">[[images/Tutorial_HeatExchanger/enGrid_02.png|width=400px]]
</a></tr></td>
<tr><td>Output of mesh consistency check</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_03.png">[[images/Tutorial_HeatExchanger/enGrid_03.png|width=400px]]
</a></tr></td>
<tr><td>Definition of volumes</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_04.png">[[images/Tutorial_HeatExchanger/enGrid_04.png|width=400px]]
</a></tr></td>
<tr><td>Mesh size specifications</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_05.png">[[images/Tutorial_HeatExchanger/enGrid_05.png|width=400px]]
</a></tr></td>
<tr><td>Completed surface mesh for all surfaces</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_06.png">[[images/Tutorial_HeatExchanger/enGrid_06.png|width=400px]]
</a></tr></td>
<tr><td>Volume mesh of solid region</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_07.png">[[images/Tutorial_HeatExchanger/enGrid_07.png|width=400px]]
</a></tr></td>
<tr><td>Volume mesh of cold water region</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_08.png">[[images/Tutorial_HeatExchanger/enGrid_08.png|width=400px]]
</a></tr></td>
<tr><td>Volume mesh of hot water region</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_09.png">[[images/Tutorial_HeatExchanger/enGrid_09.png|width=400px]]
</a></tr></td>
<tr><td>Inlet and outlet extrusion</tr></td>
</table></center>

<center><table>
<tr><td><a href="images/Tutorial_HeatExchanger/enGrid_10.png">[[images/Tutorial_HeatExchanger/enGrid_10.png|width=400px]]
</a></tr></td>
<tr><td>Volume definition for extruded patches</tr></td>
</table></center>
