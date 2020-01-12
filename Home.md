Welcome to the PELEE wiki!


Currently operating off branch `separateccpi0sample`.

### GENIE-TUNE

Cuts applied in notebook to remove events with bad weights. 

```
for i,df in enumerate(df_v):
    
    df.loc[ df['weightTune'] < 0, 'weightTune' ] = 1.
    df.loc[ df['weightTune'] == np.inf, 'weightTune' ] = 1.
    df.loc[ df['weightTune'] > 100, 'weightTune' ] = 1.
```

### Weights tips and tricks

These items should already be incorporated in the code in this repository.

1. For data/mc comparisons, MC needs to be scaled by both `weightSpline` and `weightTune`. Their product is stored as `weightSplineTimesTune`.
2. For universes for flux systematics, again both factors need to be applied.
3. For universes for genie xsec systematics, tune-weights are already applied, and one needs only scale by `weightSpline`.


## SBNFit Ntuples:

Macros for creating NTuples for SBNFit live in the `fileslimmer` subfolder.

Instructions for running these macros:
1. Make sure the line `TString dir = "/home/david/data/searchingfornues/v08_00_00_33/cc0pinp/0109/";` points to the correct folder where you are storing `searchingfornues` NTuples.
2. Compile macro, after starting `ROOT`, via `.L slimmerXXX.C` with `XXX` specific to each macro.
3. Run with `slimmerXXX("filename.root")` with the name of the file you wish to run on.
4. Output will be found in the directory where input is, with the same name as the input file plus `_sbnfit.root`

Weight branches:
* `leeweight`: weight for nues to scale to MB-LEE model.
* `weightSpline`: spline bug-fix weight.
* `weightTune`: GENIEv3 MICROBOONE-TUNE (from external T2K data)
* `weightSplineTimesTune`: product of bug-fix and tune weights. Both need to be applied so this is what you want to use.

### slimmerTruth

This macro copies basic information for truth-studies of correlations. The macro is intended to be used only on nueintrinsic and numu samples. To run:
* On `numu`: make sure the line `if (fabs(nu_pdg) == 12) continue;` is un-commented.
* On `nue`: make sure the line is commented out.


### slimmer_nue

### slimmer_numu

### slimmer_1e0p