## Welcome to the SiafuProject wiki !

You will find here weekly reports regarding the work I have made during my 3 mounth internship.

### May 4th to May 7th 2021
- Installation of the tools required to produce and compile Cpp code
- Reading of parts of the Java code (Office Simulation and the main interfaces)
- Installation of the tools required to work on the node inside the Grid'5000 platform, which is used to realise tests of the code.
- Learning of the basics of Cpp language

### May 10th to May 12th 2021
- Siafu, Controller and Simulation files rewrited using Cpp language
- Reading of documentation regarding Context Simulation (https://webmail.etu.univ-grenoble-alpes.fr/service/home/~/?auth=co&loc=fr&id=29065&part=2 and https://webmail.etu.univ-grenoble-alpes.fr/service/home/~/?auth=co&loc=fr&id=29092&part=2)

### May 17th to May 21th 2021
- New hierarchy for files, headers files are now inside the "include" repertory
- Implementation of Progress, World
- Started implementing SimulationData, researches regarding a library which let the user parse XML files (RapidXML). Essential for the interpretation of configuration files.
- Presentation regarding the work done and Q&A
- New page added to the wiki (difficulties)

### May 25th to May 28th 2021
- Implementation of SimulationData & DirectorySimulationData
- Work on makefile, two folders added (obj for .o files, bin for binaries)
- Corrections and tests of the first methods implemented (Siafu.cpp & Controller.cpp)

### May 31th to June 4th 2021
- Tests (t_Controller, t_Simulation)
- Controller can handle thread creation, lauch and destruction (Simulation)
- Debbugging Cpp using GDB
- More work on Makefiles

### June 7th to June 11th 2021
- Oral presentation to head teacher (Arnaud Legrand)
- CoordinateTools, Position, Gradient, Place, Publishable classes implemented

### June 14th to June 18th 2021
- Implementation of classes contained inside siafu.model package (Agent and World)
- Interpretation of png files (required to create map and places) using methods from the stb project : https://github.com/nothings/stb/blob/master/stb_image.h

### June 21th to June 25th 2021
- New makefile to compile tests
- SimulationData, Controller, Simulation, World tests
- Map interpretation
- Started implementing World & Context Model (Thiago's part of the code)

### June 28th to July 2th 2021
- Finished implementing Thiago's part of the code (Agent/World Context & Constants)
- Started implementing PersistentCachedMap used to save & load the Gradients used to construct the map inside files (using boost::serialization package)

### July 5th 2021 to July 9th 2021
- Corrected PersistentCachedMap (using an other and simplier library called cereal)
- Corrected Map generation using a File Comparator 
- Presentation to the team

### July 19th to July 23th 2021
- Corrected Agents generation
- Started correcting Agent/World models 
- Both versions (Java/C++) put in "fixed scenario" mode (no random generation for the virus transmission) in order to conduct tests

### July 26th to July 30th 2021
- Corrected memory managment
- Instauration of parallelization for the Gradient Generation
- Conduct tests to output the difference of time using between C++ and Java version of the project
- Optimization of the calculateGradients function, which was too time consuming compared to the Java version





