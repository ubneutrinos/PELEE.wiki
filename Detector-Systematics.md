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
