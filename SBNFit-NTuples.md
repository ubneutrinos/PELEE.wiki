This page refers to the latest v48 NTuples.

### POT scaling & file location. 

Full POT scaling details are available on the tab `v48/0928` of the PeLEE sample [google-sheet](https://docs.google.com/spreadsheets/d/1vdcm3FoYIF1XiS6qx4qTCbaTH79vu-Sb5j8dnqctaTM/edit?usp=sharing). The POT values for each sample are also reported below:

Scaling for nue / numu samples:

![nuepot](https://www.nevis.columbia.edu/~dcaratelli/showandtell/pot_fullMC.png)

### Code & file location:

Parent directory: `/uboone/data/users/davidc/searchingfornues/v08_00_00_48/0928/SBNFit/`
1eNp / 1e0p slimmer: `slimmer1eNp.C`. Numu slimmer: `slimmerNumu.C`
SBNFit NTuples go into sub-folders `/1eNp_fullMC/`, `/1e0p_fullMC/`, and `/numu/`.

NTuple files are, for 1eNp/1e0p: [`mc.root`,`nue.root`,`dirt.root`,`ncpi0.root`,`ccpi0.root`,`ncnopi.root`,`nccpi.root`,`ccnopi.root`,`ccnpi.root`,`ext.root`] and for numu: [`mc.root`,`nue.root`,`dirt.root`,`ext.root`,`data.root`]

Numu NTuples for the Run123 dataset are in the subfolder `/numuR123/`. Filenames are [`mc.root`,`dirt.root`,`ext.root`,`data.root`], with POT 6.79E20 and scaling factors of: `ext: 0.451`, `mc: 0.182`, `dirt: 1.313`.

### NTuple format:

NTuple format:
* `reco_e` : reconstructed neutrino energy in GeV
* `elecenergy` / `muonenergy` : energy of lepton in GeV.
* `elecangle` / `muonangle` : angle of lepton. For muons this is the cosine, for electrons the radians.
* `weightSplineTimesTune` : spline times tune weight.
* `weightSplineTimesTuneTimesPi0` : spline times tune times pi0-scaling weight. Use this one!

### Detector systematics:

Detector systematics are stored in two files in each selection's sub-directory:
`detsys_diag_XXX_XXX_XXX.txt` which stores diagonal errors
`detsys_cov_XXX_XXX_XXX.txt` which stores the full covariance for each channel's bins.
(where `XXX_XXX_XXX` marks the selection query, i.e. `None_NP_NPBDT`)

Binning:
* 1eNp: `[0.15,0.25,0.35,0.45,0.55,0.65,0.75,0.85,0.95,1.05,1.15,1.25,1.35,1.45,1.55,1.75,2.05,2.55]`
* 1e0p: `[0.15,0.35,0.55,0.75,0.95,1.15,1.55,2.55]`
* numu: `[0.15,0.25,0.35,0.45,0.55,0.65,0.75,0.85,0.95,1.05,1.15,1.25,1.35,1.45,1.55]`

File Paths:
* 1eNp: `/uboone/data/users/davidc/searchingfornues/v08_00_00_48/0928/SBNFit/1eNp/detsys_diag_None_NP_NPBDT.txt`
* 1e0p: `/uboone/data/users/davidc/searchingfornues/v08_00_00_48/0928/SBNFit/1e0p/detsys_diag_None_ZP_ZPBDT.txt`
* numu: `/uboone/data/users/davidc/searchingfornues/v08_00_00_48/0928/SBNFit/numu/detsys_diag_None_None_NUMUCRT.txt`