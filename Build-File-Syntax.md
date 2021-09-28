| build options       | num. parms. | order of parameters and units                                                    | Comment                                 |
|---------------------|-------------|----------------------------------------------------------------------------------|-----------------------------------------|
| sphere              | 7           | resname; resid_start; resid_stop;  x (nm); y (nm); z (nm); r (nm)                | resids define a range of resids         |
| rectangle           | 9           | resname; resid_start; resid_stop; x (nm); y (nm); z (nm); a (nm); b (nm); c (nm) | resids define a range of resids         |
| cylinder            | 8           | resname; resid_start; resid_stop; x (nm); y (nm); z (nm); r (nm); dz (nm)        | resids define a range of resids         |
| persistence_length  | 4           | WCM; lp (nm); first resid ; last resid                                           | resid define the first and last residue |
| rw_options          | 4           |                                                                                  |                                         |
| distance_restraints | 3           | resid 1, resid 2, distance (nm)                                                  | residu define two different residues    |