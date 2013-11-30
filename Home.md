# Welcome to the enGrid wiki!


# Introduction

<div class="right">
<table>
<tr><td>
  [[images/GenericLauncherMesh_01.png|width=300px]]
</td></tr>
<tr><td align="center"><i>
  example of a mesh created by enGrid
</i></td></tr>
</table>
</div>


enGrid is an open-source mesh generation software with CFD applications in mind. enGrid uses the [Netgen](http://sourceforge.net/projects/netgen-mesher/) library for tetrahedral grid generation and an in-house development for prismatic boundary layer grids.
Internally, enGrid uses the [VTK](http://www.vtk.org) data structures as well as the <tt>*.vtu</tt> ﬁle format. 

Currently enGrid has interfaces to [Blender](http://www.blender.org), Gmsh, and STL files. [Gmsh](http://geuz.org/gmsh/) can be used to import STEP and IGES ﬁles and it can also be used for simple geometry modelling.

Since the 1.2 release, enGrid provides native export to [OpenFOAM®](http://www.openfoam.com); this includes export capabilities for complete OpenFOAM cases (including boundary conditions), as well as experimental support for polyhedral cells.

Since the 1.4 release, enGrid provides native export to [SU2](http://su2.stanford.edu).

enGrid is released under the GPL and we hope that it is a useful addition to the open-source CFD community.
This manual is very much a work in progress and does not claim to be finished, comprehensive, complete, or anything else. We hope that, even in this early stage, it offers some help while using enGrid!

# Chapters
<div class="right">
<table style="float: right">
<tr><td>
  <br/>
  [[images/GenericLauncherPressYPlus.png|width=300px]]
</td></tr>
<tr><td><i>
  y+ and pressure computed on the example mesh
</i></td></tr>
</table>
</div>

* [[Installation]]
* [[Tutorials]]
* [[Element Types]]
* [[Tips & Tricks]]
* [Getting Help and Support](http://engits.eu/en/support)

# How to Help
* [[Reporting a Bug found on enGrid]]
* [[How to help with enGrid's wiki]]
* [[How to help with enGrid's code]]

# Release Notes
* [[Release Notes 1.3]]
* [[Release Notes 1.4]]

# Development Notes
* [[Development]] - main page for the various development notes.
* [[Debian package development]] - documentation on how to generate Debian packages.

# Disclaimers 
* OpenFOAM® is a registered trade mark of the [OpenFOAM Foundation](http://www.openfoam.org).
* VTK is a registered trade mark of Kitware
* Gmsh has been created by Christophe Geuzaine and Jean-François Remacle

# Old wiki
The old wiki is still accessible [here](http://engits.eu/wiki/index.php/Main_Page). Backups of that wiki are available at the [[Old Wiki backups]] page. The main reason for the transition is the increasing number of abuse attempts on the original wiki page; lately (July 2012) we have about 5-10 spam user registrations per day.