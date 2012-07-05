Welcome to the engrid wiki!

# Welcome to the engrid wiki!
[[images/GenericLauncherMesh_01.png|align=center|width=200px]]
Example of a mesh created by enGrid



!(images/GenericLauncherMesh_01.png "example of a mesh created by enGrid")


[[images/GenericLauncherPressYPlus.png|thumb|y+ and pressure computed on the example mesh]]
The wiki is starting to build up but please keep in mind that some pages are still incomplete and others still need some updating.
== Introduction ==
enGrid is an open-source mesh generation software with CFD applications in mind. enGrid uses the Netgen [http://sourceforge.net/projects/netgen-mesher/] library for tetrahedral grid generation and an in-house development for prismatic boundary layer grids.
Internally, enGrid uses the VTK [http://www.vtk.org] data structures as well as the <tt>*.vtu</tt> ﬁle format. 

Currently enGrid has interfaces to Blender [http://www.blender.org], Gmsh, and STL files. Gmsh [http://geuz.org/gmsh/] can be used to import STEP and IGES ﬁles and it can also be used for simple geometry modelling.

Since the 1.2 release, enGrid provides native export to OpenFOAM® [http://www.openfoam.com]; this includes export capabilities for complete OpenFOAM cases (including boundary conditions), as well as experimental support for polyhedral cells.

enGrid is released under the GPL and we hope that it is a useful addition to the open-source CFD community.
This manual is very much a work in progress and does not claim to be finished, comprehensive, complete, or anything else. We hope that, even in this early stage, it offers some help while using enGrid!

== Chapters ==
* [[Installation|Installation]]
* [[Manual/Tutorials|Tutorials]]
* [[Manual/Element_Types|Element Types]]

== Release Notes ==
* [[Release Notes 1.3]]

== Development Notes ==
* [[Development]] - main page for the various development notes.

== Disclaimers ==
* OpenFOAM® is a registered trade mark of the [http://www.openfoam.org OpenFOAM Foundation].
* VTK is a registered trade mark of Kitware
* Gmsh is a registered trade mark of Christophe Geuzaine and Jean-François Remacle

