# Welcome to the engrid wiki!

**This wiki is currently being migrated from the old wiki which is still accessible [here](http://engits.eu/wiki/index.php/Main_Page). The main reason is the increasing number of abuse attempts on the original wiki page; lately we have about 5-10 spam user registrations per day.**

We will not add new information to this page until the migration is finished. So, for now, you can access the most up to date information on the original wiki page.

<table align="right">
<tr><td>
  [[images/GenericLauncherMesh_01.png|width=300px]]
</td></tr>
<tr><td><div align="center"><i>
  example of a mesh created by enGrid
</i></div></td></tr>

<tr><td>
  <br/>
  [[images/GenericLauncherPressYPlus.png|width=300px]]
</td></tr>
<tr><td><i>
  y+ and pressure computed on the example mesh
</i></td></tr>
</table>

# Introduction
enGrid is an open-source mesh generation software with CFD applications in mind. enGrid uses the [Netgen](http://sourceforge.net/projects/netgen-mesher/) library for tetrahedral grid generation and an in-house development for prismatic boundary layer grids.
Internally, enGrid uses the [VTK](http://www.vtk.org) data structures as well as the <tt>*.vtu</tt> ﬁle format. 

Currently enGrid has interfaces to [Blender](http://www.blender.org), Gmsh, and STL files. [Gmsh](http://geuz.org/gmsh/) can be used to import STEP and IGES ﬁles and it can also be used for simple geometry modelling.

Since the 1.2 release, enGrid provides native export to [OpenFOAM®](http://www.openfoam.com); this includes export capabilities for complete OpenFOAM cases (including boundary conditions), as well as experimental support for polyhedral cells.

enGrid is released under the GPL and we hope that it is a useful addition to the open-source CFD community.
This manual is very much a work in progress and does not claim to be finished, comprehensive, complete, or anything else. We hope that, even in this early stage, it offers some help while using enGrid!

# Chapters
* [[Installation]]
* [[Tutorials]]
* [[Element Types]]
* [Getting Help and Support](http://engits.eu/en/support)

# How to Help
* [[Reporting a Bug found on enGrid]]
* [[How to help with enGrid's wiki]]
* [[How to help with enGrid's code]]

# Release Notes
* [[Release Notes 1.3]]

# Development Notes
* [[Development]] - main page for the various development notes.

# Disclaimers 
* OpenFOAM® is a registered trade mark of the [OpenFOAM Foundation](http://www.openfoam.org).
* VTK is a registered trade mark of Kitware
* Gmsh has been created by Christophe Geuzaine and Jean-François Remacle
