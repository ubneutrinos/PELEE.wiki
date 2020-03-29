### Plotting Detector Systematics

The `Plotter.ipynb` notebook allows to include detector systematics in the following way: given a variable to be plotted, and a well defined binning, a dictionary can be passed to the `plot_variable` function which, for each sample (`mc`,`nue`,`ncpi0`,...), lists the fractional uncertainty for events of that sample. This dictionary can include uncertainties for only a subset of samples included in the plotter, and can be created as follows: 
```
err_v = np.zeros(BINS)
detsys = {"mc":err_v,"nue":err_v}
```
To include the fractional systematics in the plot, simply pass the dictionary as an argument in the function as the variable `detsys`:
```
fig, ax1, ax2 = my_plotter.plot_variable(
    VARIABLE,   
    query=QUERY,
    kind="event_category",
    draw_sys=False,
    stacksort=3,
    track_cuts = track_cuts,
    #select_longest = True, #this is true by default in self._selection for '_v' vars
    detsys=detsys,
    title=XTIT,
    bins=BINS,
    range=RANGE,
)[0:3]
```

### Calculating Detector Systematics

This is done in the notebook `DetSystEvaluation.ipynb`. Detector systematic samples are found in the folder `/uboone/data/users/davidc/searchingfornues/v08_00_00_33/cc0pinp/`.

Choose the sample you want to compute systematics for from the cell:

```
NUE = False
PI0 = False
NUMU = False
CCmuCPiNoPi0 = False
CCmuNoPi = False
NCNoPi = False
NCcPiNoPi0 = True
```

And make sure the appropriate files for each sample are available in your `ls.ntuple_path`.

Choose the selection to be applied and for which systematics will be evaulated from the cell:

```
# Choose here which selection to apply

SELECTION = "1eNpBDT"
QUERY_CV = NpBoxCutQuery('CV',BDT=USEBDT)
QUERY_VAR = NpBoxCutQuery('VAR',BDT=USEBDT)

#SELECTION = "1eNpBox"
#QUERY_CV = NpBoxCutQuery('CV',BDT=USEBDT)
#QUERY_VAR = NpBoxCutQuery('VAR',BDT=USEBDT)

#SELECTION = "Slice"
#QUERY_CV = SliceQuery('CV')
#QUERY_VAR = SliceQuery('VAR')

#SELECTION = "Pi0Selection"
#QUERY_CV = Pi0Query('CV')
#QUERY_VAR = Pi0Query('VAR')
```

The notebook produces a text-file which contains estimated systematics for each variation, as well as the quadrature sum (excluding that obtained from the `Recombination` variation). The output text file is stored in the `ln.plots_path` path. An example output text-file is below:

```
reco energy [GeV],WireMod X,WireMod YZ,SCE,WireMod angle YZ,WireMod Angle XZ,Recomb,WireMod dEdx,sum,
0.15 - 0.25,0.0084,0.0063,0.0116,0.4313,0.0345,0.3731,0.5680,0.7142,
0.25 - 0.35,0.0571,0.1952,0.0006,0.1138,0.0153,0.0230,0.3103,0.3883,
0.35 - 0.45,0.0371,0.0306,0.0965,0.0403,0.0207,0.0962,0.0288,0.1204,
0.45 - 0.55,0.0091,0.0329,0.0414,0.0636,0.0469,0.0047,0.0127,0.0964,
0.55 - 0.65,0.1021,0.0080,0.1705,0.0023,0.1148,0.0552,0.0460,0.2342,
0.65 - 0.75,0.0286,0.0969,0.0481,0.1241,0.0048,0.1611,0.1141,0.2024,
0.75 - 0.85,0.1554,0.0743,0.0232,0.0435,0.0851,0.1224,0.0340,0.2013,
0.85 - 0.95,0.0190,0.0049,0.0133,0.0030,0.0217,0.0320,0.0567,0.0653,
0.95 - 1.05,0.0495,0.0449,0.0926,0.0057,0.0445,0.0602,0.0257,0.1254,
1.05 - 1.15,0.0282,0.0947,0.0965,0.0366,0.0708,0.0891,0.0862,0.1813,
1.15 - 1.25,0.0816,0.0018,0.1083,0.1160,0.0535,0.1219,0.0369,0.1899,
1.25 - 1.35,0.0769,0.0123,0.1957,0.2603,0.0272,0.2046,0.1089,0.3532,
1.35 - 1.45,0.1146,0.0085,0.0238,0.0000,0.0087,0.0132,0.0936,0.1504,
1.45 - 1.55,0.1389,0.1069,0.1433,0.0752,0.1016,0.1079,0.0752,0.2700,
```

### Producing Input for SBNFit, Plotter, and Tech-Note:

The subsequent cell produces a plot of the fractional uncertainties per bin, as in the example below:

![presel](https://www.nevis.columbia.edu/~dcaratelli/showandtell/PreselCuts.png)

A script in the repository: `scripts/getsyst.py`, which takes as input the text-file produced above and gives as output an array of the bin-by-bin quadrature systematic errors, which can then be fed into the `Plotter.ipynb` (see above). The script also produces a `.tex` file which stores the table of systematic uncertainties measured bin-by-bin which can be used to fill the TechNote.