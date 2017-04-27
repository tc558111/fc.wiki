The calibration of the CLAS12 Pre-shower Calorimeter is a collective effort by C. Smith (University of Virginia), N. Compton(Ohio University) and T. Chetry(Ohio University).

This wiki will focus mainly on [CalDrawDB.java](https://github.com/tc558111/fc/blob/master/clas-fc/src/org/clas/fcmon/tools/CalDrawDB.java) explaining about what it does.

In the class, CalDrawDB, three detector units are considered - PCAL: 0, ECinner: 1 and ECouter: 2. For PCAL, there are valid  \zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s} 