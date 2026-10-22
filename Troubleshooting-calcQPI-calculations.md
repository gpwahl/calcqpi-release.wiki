This page is meant to provide some guidance about how to troubleshoot calcQPI calculations.

### Check the log file
One of the first things to do if things don't go as expected is to check the log file or output, and see whether what calcQPI is trying to do is what you want it to do. Look out for parsing errors in the input file, i.e. did it catch all the parameter that you passed on? Are the parameters displayed at the beginning of the calculation what you expected them to be?

### Check the wave function file
Whether you use Slater-type orbitals for orbitals obtained from DFT calculations, it is always worth having a look at the orbitals to see whether they look like what you expect, and whether, e.g., the window is large enough and/or the sampling is sufficiently dense. You can also check whether they are in the right place and of the symmetry you would have expected. When using an IDL file as input, you can directly plot it, when using Slater-type orbitals directly in calcQPI, write them to file with 'mkwffile' and then look at the IDL file. Be mindful of non-orthogonal unit cells.
