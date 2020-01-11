Welcome to the PELEE wiki!


## SBNFit Ntuples

Macros for creating NTuples for SBNFit live in the `fileslimmer` subfolder.

Instructions for running these macros:
1. Make sure the line `TString dir = "/home/david/data/searchingfornues/v08_00_00_33/cc0pinp/0109/";` points to the correct folder where you are storing `searchingfornues` NTuples.
2. Compile macro, after starting `ROOT`, via `.L slimmerXXX.C` with `XXX` specific to each macro.
3. Run with `slimmerXXX("filename.root")` with the name of the file you wish to run on.
4. Output will be found in the directory where input is, with the same name as the input file plus `_sbnfit.root`

### slimmerTruth

This macro copies basic information for truth-studies of correlations. The macro is intended to be used only on nueintrinsic and numu samples. To run:
* On `numu`: make sure the line `if (fabs(nu_pdg) == 12) continue;` is un-commented.
* On `nue`: make sure the line is commented out.


### slimmer_nue

### slimmer_numu

### slimmer_1e0p