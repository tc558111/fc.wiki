The calibration of the CLAS12 Pre-shower Calorimeter is a collective effort by C. Smith (University of Virginia), N. Compton(Ohio University) and T. Chetry(Ohio University).

This wiki will focus mainly on [CalDrawDB.java](https://github.com/tc558111/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/CalDrawDB.java) explaining about what it does.

In the class, CalDrawDB, three detector units are considered - PCAL: 0, ECinner: 1 and ECouter: 2.In these units there are three layers of strips namely U, V and W which overlap with each other. If one consider the overlap of valid two strips, [CalDrawDB.java](https://github.com/tc558111/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/CalDrawDB.java) defines it as `validoverlap` while valid overlap of three strips is termed `validpixel` in the code. The width of a scintillation strip is 4.5 cm while the angle of the sector base parallel to the beamline is 62.8941.

