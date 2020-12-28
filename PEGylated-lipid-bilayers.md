## Introduction 
With polyply it becomes easy to combine your polymer with any existing bio-molecules. One example is the creation of PEGylated lipid bilayers. PEGylated lipids are lipids to which PEG is covalently attached. Depnding on the grafting density (i.e. concentration of those lipids in the bilayer) the chain dimensions fall into one of two regimes. In the low concentration regime, known as “mushroom regime”, the chains are well-separated, interact minimally, and therefore move freely within a space approximating a half-sphere.[1] In contrast, in the high grafting density regime (“brush regime”), the polymer chains are close in space and repel each other. This repulsion leads to more extended chain dimensions than in the mushroom regime. More information about PEGylated lipid bilayers can be found here [] [] []. In this tutorial we learn how to create bilayers in the two regimes using the Martini force-field. 

## Generating an itp-file 
First we need to generate an itp-file for the PEGylated lipid we want to study. To do so we first have to [download](http://cgmartini.nl/index.php/force-field-parameters/lipids) the lipid itp file. [Note](#useful-notes) not all lipid types are currently supported. Once we have the lipid itp file we simply invoke the itp-file generation tool (polyply gen_itp):
```
polyply gen_itp -lib martini2_polymers -o pegylated_lipid.itp -name PEL -seq <lipid-name>:1 PEO:<number of monomers>
```
In the above command <lipid-name> is the residue name of the lipid (e.g. POPC). Let us generate a specific example namely PEGylated POPC with 50 residues of PEG. We will use this lipid as an example in the rest of the tutorial. To generate the itp file run the following command:
```
polyply gen_itp -lib martini2_polymers -o pegylated_lipid.itp -name PEL -seq POPC:1 PEO:50 OHter:1 
```

## Generating starting coordinates
Now that we have the itp-file, we will learn how to generate the starting coordinates. This is done in two steps: (1) First use [insane]() or [TS2CG]() to generate a lipid bilayer of your choice. Don't add water or ions yet! (2) Subsequently use the polyply coordinate generation tool to add the polymer. For the sake of this Tutorial generate a we generate a lipid bilayer of 100 POPC lipids in each leaflet. We begin by generating coordinates for the mushroom state. 
 
### Coordinates for the mushroom state
The mushroom state is characterized by an unrestricted chain tethered to the lipid bilayer.  


## Useful Notes
- implemented lipids DPPE, DOPC, POPC, DPPC, DOPE 
- if you'd like another PEGylated lipid please raise an issue and we'll help you asap 
- currently only flat bilayers are supported