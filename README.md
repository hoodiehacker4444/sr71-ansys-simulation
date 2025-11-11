# SR-71 Blackbird CFD Model - Description

This repo stores a working ansys simulation of a full 3d modeled sr71 run through cfd at several points in its flight
trajectory. Namely, one point at about 5000 feet above sea level, one at around 31000 feet above sea level, and 1 at the
blackbird’s cruising altitude of 85000 feet. The speed of the object is set to mach 0.5, mach 1.5, and mach 3.3
respectively, to match realistic flight conditions. You can find the 3d geometry files, mesh files, and simulation
result files. If you run them on ansys, they should look like this:

* Geometry file:
![Geometry file](screenshots/image1.png?raw=true "Geometry file")

* Mesh file:
  ![Mesh file](screenshots/image2.png?raw=true "Mesh file")

* Fluent CFD Simulation (temperature contour):
  ![Fluent CFD Simulation (temperature contour)](screenshots/image3.png?raw=true "Fluent CFD Simulation (temperature contour)")

# Files:

* [sr71CFD1.wbpj](sr71CFD1.wbpj) - the main workbench project file for the CFD model (`sr71CFD.wbpj` is my first
  attempt, can be ignored, here for completeness)
* [sr71mesh1.wbpj](sr71mesh1.wbpj) - the main workbench project file for the mesh model  (`sr71mesh0.wbpj` is my first
  attempt, can be ignored, here for completeness)
* [spaceclaimmodel1.scdoc](spaceclaimmodel1.scdoc), [sr71geometry1.scdoc](sr71geometry1.scdoc) - Native SpaceClaim
  geometry files. Contain parametric geometry, colors, layers, constraints, etc.
* [other_models](other_models) - other SR-71 modes available on the web I used as an example.
