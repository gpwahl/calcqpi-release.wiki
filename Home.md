Welcome to the wiki for the calcqpi-release version!

# CalcQPI
<img width="150" height="150" alt="Calcqpi-logo" src="https://github.com/user-attachments/assets/08933925-6e22-40cb-be9a-d4941748803f" />

CalcQPI is a code to calculate quasi-particle interference using the continuum Green's function approach. It is based on a formalism developed by A. Kreisel, P. Hirschfeld and collaborators [1, 2] to model quasi-particle interference (QPI) and understand the electronic structure of quantum materials. 

Homepage: <https://wahl.wp.st-andrews.ac.uk/calcqpi>

Github: <https://github.com/gpwahl/calcqpi-release> 

This version accompanies the paper
P. Wahl, L.C. Rhodes, C. A. Marques, calcQPI: A versatile tool to simulate quasiparticle interference, [SciPost Physics Codebases 61 (2025)](https://doi.org/10.21468/SciPostPhysCodeb.61)

Key references are:
1. A. Kreisel, P. Choubey, T. Berlijn, W. Ku, B. M. Andersen, and P. J. Hirschfeld. Phys. Rev. Lett. 114, 217002 (2015)
2. A. Kreisel, C.A. Marques, L.C. Rhodes, X. Kong, T. Berlijn, R. Fittipaldi, V. Granata, A. Vecchione, P. Wahl, and P.J. Hirschfeld. npj Quantum Materials 6, 1 (2021).

The calcQPI code uses tightbinding models provided in Wannier90 format (_hr.dat) and the corresponding wave functions to simulate the continuum local density of states, which provides a good approximation to what would be measured in a scanning tunneling microscope as quasi-particle interference. The code has been tested and used in a number of publications, and works well for square and hexagonal lattices.

This wiki provides reference information about how to use calcQPI.