# **this tutorial is under construction**

## Preliminaries

We can use the Martini 3 library in polyply to generate topologies for disordered proteins from a sequence fasta file. These topologies have been adjusted from the default Martini 3 amino acid topologies to adjust protein-water interactions, and improve the bonded parameters for IDPs.

PLEASE NOTE: This is **not** designed to generate topologies for Martini 3 proteins with folded domains. If you are not sure you are working with an IDP, check your sequence before using this tool. We advise using [Metapredict](https://metapredict.net/) for this purpose. If you have a multidomain protein, it is best to use Martinize + the go_Virt.py script prepared for the Martini 3 Go model paper (put link). If you have a significant disordered region, the go_Virt.py script can then be used to selectively apply disordered parameters to the correct regions, but please not that this has not been extensively tested, so may not be correct for your particular system.

Please cite x

## Parameter generation

To begin, we need a fasta file with the IDP sequence. The fasta file must specify `PROTEIN` in the header for polyply to interpret it correctly. Here, we use the example of an artifical disordered protein, as designed by [Dzuricky et al.](http://www.nature.com/articles/s41557-020-0511-7), with 10 octapeptide repeat units. We'll call the file `WT10.fasta`

```
> WT10 PROTEIN
SKGPGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGRGDSPYSGY
```

Once we have our disordered sequence, we can use the `gen_params` program of polyply to generate the simulation input topology:

```
polyply gen_params -seqf WT10.fasta -name WT10 -o WT10.itp -lib martini3
```

Which will generate a topology file containing the parameters for the input protein.

## Using IDP topologies

The Martini 3 approach to IDPs uses virtual Go sites along the backbone to effectively adjust the backbone-water interaction. Using the protocol above to generate parameters automatically introduces these virtual sites (along with other improved bonded interactions). For example, the first few residues of the toplogy for the WT10 IDP discussed above now read:

```
[ atoms ]
  1 Q5    1 SER BB   1    1
  2 TP1   1 SER SC1  1  0.0
  3 VS    1 SER CA   1  0.0 0.0
  4 P2    2 LYS BB   2  0.0
  5 SC3   2 LYS SC1  2  0.0
  6 SQ4p  2 LYS SC2  2  1.0
  7 VS    2 LYS CA   2  0.0 0.0
  8 SP1   3 GLY BB   3  0.0
  9 VS    3 GLY CA   3  0.0 0.0
 10 SP2a  4 PRO BB   4  0.0
 11 SC3   4 PRO SC1  4  0.0
 12 VS    4 PRO CA   4  0.0 0.0
...
```

where an atom called `CA` of type `VS` has been introduced into each residue. Before running a simulation you must ensure that in your main itp file:
1. VS is defined in your `[ atomtypes ]` directive
2. An interaction is defined between `VS` and `W` in your `[ nonbond_params ]` directive. 

The suggested parameters for the latter from the Go Martini 3 paper are $\sigma$ = 0.465 and $\epsilon$ = 0.5, representing an increase in the strength of the protein-water interaction of around 10%. However, if you find your IDP does not perform well with these parameters, then the value of $\epsilon$ can be readily adjusted.


## Polyply vs. go_Virt.py

Possibly put a longer example comparing the two methods here?







