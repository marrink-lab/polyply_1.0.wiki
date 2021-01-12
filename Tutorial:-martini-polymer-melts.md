## 1 - Introduction
Polyply facilitates the easy generation of polymer melts. In this tutorial we are going to use polyply to generate itp files and starting configurations for polymer melt simulations using pure PEO and a blend of the two polymers. Note that all basic steps apply in the same manner to all-atom models. 

## 2 - Generating an itp file
First we need to generate an itp file for the polymers that we want to study. Polyply is shipped with a range of polymer input files collected in libraries, which can be used to generate itp files for polymers. Note that you can also implement your own polymer definition. To do so check out the tutorial on generating your own polymer library. If you have any trouble always feel free to raise an issue. To inspect which libraries are available within polyply run: 
```
polyply -list-lib
```
You should see that a library for martini2 polymers is implemented. Next you can check that the building block you require is present in the library by running:
```
polyply -list-blocks martini2_polymers
```
To check any other library simply replace `martini2_polymers` by the library name. Running the command tells us that there are parameters for both PS and PEO present. Note that there is not always links to combine different polymers with each other. Next we want to invoke the `gen_itp` sub-program to generate an itp file. For a single polymer the command has the following basic structure. Run `polyply gen_itp -h` for more options.
```
polyply gen_itp -lib <library_name> -o <filename>.itp -name <name of polymer> -seq [<monomer-name>:<number of monomers>, ...]
```
To generate PEO of length 200 we simply need to provide the library name using `-lib`, a name for the itp file using `-o`, a name using `-name` and the sequence of the polymer using `-seq`. In this case the sequence is just 200 residues of PEO (i.e. `-seq PEO:200`). The full command would be:
```
polyply gen_itp -lib martini2_polymers -o PEO200.itp -name PEO -seq PEO:200
```
This generates the required itp file. To do the same for PS simply change PEO to PS. If you need more complex polymer-sequences check out the advanced polymer tutorial. 
## 3 - Generating starting coordinates
To generate starting coordinates all you need is the target topology file. First we need the interaction parameters. Those you can download [here](http://cgmartini.nl/images/parameters/polymers/Linear/PEG/martini_v2.0_PEO_PS_CNP.itp). Next write the topology file. In our case let generate a melt of 200 polymers. In this case the topology file looks as follows:
```
#include "martini_v2.0_PEO_PS_CNP.itp"
#include "PEO200.itp"
[ system ]
; name
Melt of PEO 200

[ molecules ]
; name  number
PEO 200
``` 
To create starting coordinates we call the `gen_coords` sub-program with the general command looking as follows:
```
polyply gen_coords -p <topfilename> -o <filename>.gro -name <name> -dens <density>
```
In order to generate coordinates you have two options for setting the system size: (1) you set the box size (i.e. `-box <x> <y> <z>`); keep in mind only rectangular boxes are currently supported. (2) you provide the overall system density using `-dens`. Most of the time it is convenient to provide the target system density. Note that sometimes it is convenient to set the target density a little lower than what is expected in the simulation to gain a speed up in the structure generation. Subsequently, however, the system needs to relax longer. As long as the relaxation is faster than generating the system at target density this can give large speed-ups. If you are in don't open an issue. to further speed-up the installation you can install the [numba package](https://numba.pydata.org/). For our example, we will generate PEO at target density of 1100 kg/cm3, which is the Martini system density. In addition we are going to set the maximum force that is allowed for beads to overlap in the random-walk to 8000 to speed-up the system generation (i.e. `-mf 8000`). Increasing the maximum force value will give you a speed-up at the expense of more overlaps in the structure. As long as you can energy minimize your system you can safely increase it from the conservative default value. The overall command for our polymer melt becomes:
```
polyply gen_coords -p system.top -o melt.gro -name PEO -dens 1100 -mf 8000
``` 
This should take about 3 minuets on a single CPU provided you installed numba. Once you have generated your melt you fill need to first run an energy minimization, followed by a short NpT equilibriation. In order to generate the polymer blend you simply have to generate an itp file for PS as well. Subsequently simply add it to your your topology file and run the command above again. This will generate the polymer blend. 
 