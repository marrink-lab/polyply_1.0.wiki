under construction
## 1 - Introduction
In this tutorial we will learn how to write vermouth (.ff) input files, which are used by polyply to generate polymer itp-files. This tutorial covers standard cases and concepts. For an in-depth view see the documentation on the file format. As a hands on example we will generate input files for atomistic polyethylene glycol in the GROMOS 2016H66 force-field. 

Polyply is a residue oriented program. This means it is based upon the fact that polymers can be split into residues (i.e. monomers) and those residues are then to be connected. The input files reflect this notion in the sense that they exists two simple directives. Here we call a directive anything that has the following format `[ directive ]`. If you are familiar with the GROMACS itp files you will know that to define the a molecule you need to start by writing a `[molecultype]` directive followed by a `[atoms]` directive, a `[bonds]` directive and so forth. The vermouth input file format is very similar to this style of writing input files. Coming back to polymers: We need in general two directive types. The `[moleculetype]` directive is used to define all atoms and bonded interactions that are within a single residue. On the other hand the `[link]` directive specifies all bonded interactions that link two residues together. Both of them together will enable you to write custom polymer itp-files in a very efficient manner. First we see how to write the `[moleculetype]` directive.

## 2 - Definitions of residues

## 3 - Definitions of links

## 4 - Useful notes