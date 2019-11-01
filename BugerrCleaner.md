Please leave your story about fighting against bugs in OpenSees or your genius thoughts against errors...

1. Error LNK2016:module unsafe for SAFESEH image## This was found when I moved to Visual Studio 2013.
  solution: OpenSees project->property->linker->advanced->turn off SAFESEH

2.After downloading the OpenSees source code package (3.0.0) from Berkeley website, I tried to build it on my fresh PC. A few errors occur:1)Tcl version: Tcl8.6 for 64bit OS should be used with Win64;2) Python should be installed. Mine is Python3.7 and I installed it in C:/Program files. The python directory should be configured to your installation for the property settings of OpenSeesPy  (header file and library file directory);3) Some Fortran libraries are missing in version 3.0.0 in Win64/lib. I found them in the previous package and I copied them back to version3.0.0. Now it is running through visual studio 2019.