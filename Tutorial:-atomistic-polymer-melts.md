UNDER CONSTRUCTION

## 1 - Introduction
Polyply facilitates the easy generation of polymer melts. In this tutorial we are going to use polyply to generate itp files and starting configurations for polymer melt simulations using pure PEO and a blend of the two polymers. In this case we will consider poly(methyl acrylate) (PMA) and poly(methyl methacrylate) (PMMA) in the GROMOS 2016H66 force-field. This tutorial illustrates in general how to setup a atomistic melt for the homo-polymers and a statistical copolymer. It also illustrates how to deal with tacticity in these two polymer classes. 

## 2a - Generating a residue graph with appropriate chirality/tacticity
Both PMMA and PMA contain a chiral center in the monomeric repeat unit, which gives rise to tacticity in polymers. Tacticity essentially describes the relative chirality of neighbouring monomeric repeat units. In atactic polymers the distribution is completely random, whereas in isotactic all monomeric repeat units have the same chirality. In polyply the chirality has to be set as an attribute in the residue graph. Internally the labels R and S are used for vinyl polymers. However, it should be noted that these are not necessarily corresponding to the IUPAC definitions of R and S. They are rather used as relative labels (i.e. two monomeric repeat units of S have the same chirality and R and S opposite). Thus a polymer of pure S or pure R would be considered isotactic, whereas a statistical distribution would be atactic. To generate the sequence for any linear polymer and add a label such as chirality to it, we gen use the gen_seq tool can be used as follows:
```
gen_seq -from_string <name:#monomers:1:resname-1.0> -o polymer.json -name polymer -seq name -label chiral:R-0.5,S-0.5
```
In this command the `-from_string` flag tells the program we want to generate a polymer from string syntax. The string consists of the name followed by ':' the number of monomers, and the degree of branching which is 1 for a linear polymer. The last field of the string contains the residue names and probabilities for that residue in the polymer. For generating atactic PMMA and PMA of 100 repeat units the commands are:
```
gen_seq -from_string <A:100:1:PMA-1.0> -o PMA.json -name PMA -seq A -label chiral:R-0.5,S-0.5
```
```
gen_seq -from_string <A:100:1:PMMA-1.0> -o PMMA.json -name PMMA -seq A -label chiral:R-0.5,S-0.5
```
The .json files contain the graph information for atactic PMA and PMMA with labels indicating the chirality. Note running the command multiple times will generate different chirality distribution each time. For a single residue we just used 'resname-1.0', but for having more than one residue the syntax is 'resnameA-probA,resnameB-probB'. So to generate the sequence for a statistical copolymer, we simply have to adjust the string describing our A block and run the following command:
```
gen_seq -from_string <A:100:1:PMA-0.5,PMMA-0.5> -o PMMA_co_PMA.json -name PMMA_co_PMA -seq A -label chiral:R-0.5,S-0.5
```

## 2b - How does polyply deal with chirality in structure generation
Polyply does not specifically take care to create residues with the appropriate chirality. Instead the chirality should be enforced by including a appropriate improper dihedral. That dihedral angle only has to be present for the energy minimization step to push the appropriate conformation unless the force-field defines such an dihedral angle by default. For example, in GROMOS PMA the chiral hydrogen is missing. Thus within GROMOS an improper dihedral angle is utalized by default to set the chirality. In contrast for PMMA that is not the case, because the methyl group is represented explicitly. In this case we have implemented such a dihedral angle in the library and it is switched on by setting the 'eq_polyply' define statement in the mdp file. Note that the user must use this setting at least in the energy minimization to ensure the expected chirality.  

## 3 - Generating an itp file
Next we need to generate an itp file for the polymers that we want to study. Polyply is shipped with a range of polymer input files collected in libraries, which can be used to generate itp files for polymers. Note that you can also implement your own polymer definition. To do so check out the tutorial on generating your own polymer library. If you have any trouble always feel free to raise an issue. To inspect which libraries are available within polyply run: 
```
polyply -list-lib
```
You should see that a library for 2016H66 polymers is implemented. Next we want to invoke the `gen_itp` sub-program to generate an itp file. For a single polymer the command has the following basic structure. Run `polyply gen_itp -h` for more options.
```
polyply gen_itp -lib <library_name> -o <filename>.itp -name <name of polymer> -seqf <graph-file>.json
```
To generate the itp files for PMA, PMMA, and the copolymer we simply run:
```
polyply gen_itp -lib 2016H66 -o PMA.itp -name PMA -seqf PMA.json
```
```
polyply gen_itp -lib 2016H66 -o PMMA.itp -name PMMA -seqf PMMA.json
```
```
polyply gen_itp -lib 2016H66 -o PMA_co_PMMA.itp -name PMA_co_PMMA -seqf PMMA_co_PMA.json
```
This generates all required itp files.

## 3 - Generating starting coordinates
To generate starting coordinates all you need is the target topology file. First we need the interaction parameters. Those you can download [here](). Next write the topology file. Here we generate a melt of 200 polymers of all three species. In this case the topology file looks as follows:
```
#include "gromos2016H66/forcefield.itp"
#include "PMA.itp"
#include "PMMA.itp"
#include "PMA_co_PMMA.itp"
[ system ]
; name
Melt of PMA, PMMA, PMMA-co-PMA

[ molecules ]
; name  number
PMA 50
PMMA 50
PMMA_co_PMMA 100
``` 
To create starting coordinates we call the `gen_coords` sub-program with the general command looking as follows:
```
polyply gen_coords -p <topfilename> -o <filename>.gro -name <name> -dens <density>
```
In order to generate coordinates you have two options for setting the system size: (1) you set the box size (i.e. `-box <x> <y> <z>`); keep in mind only rectangular boxes are currently supported. (2) you provide the overall system density using `-dens`. Most of the time it is convenient to provide the target system density. Note that sometimes it is convenient to set the target density a little lower than what is expected in the simulation to gain a speed up in the structure generation. Subsequently, however, the system needs longer to relax. To further speed-up the installation you can install the [numba package](https://numba.pydata.org/). For our example, we will generate the melt at a target density of 1100 kg/cm3, which is the density of PMMA at 413K. The overall command for our polymer melt becomes:
```
polyply gen_coords -p system.top -o melt.gro -name melt -dens 1100
``` 
This should take about 3 minuets on a single CPU provided you installed numba. Once you have generated your melt you fill need to first run an energy minimization. However, make sure to set the '-Deq_polyply' flag when running an energy minimization. This will make sure that the chirality of PMMA is set correctly as explained before. After energy minimization we recommend to run a few nanoseconds with flexible bonds using a 10fs time-step in order for the system to relax further before using constraints to possibly increase the time-step to 20fs. 
 