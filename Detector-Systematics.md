### Plotting Detector Systematics

The `Plotter.ipynb` notebook allows to include detector systematics in the following way: given a variable to be plotted, and a well defined binning, a dictionary can be passed to the `plot_variable` function which, for each sample (`mc`,`nue`,`ncpi0`,...), lists the fractional uncertainty for events of that sample. This dictionary can include uncertainties for only a subset of samples included in the plotter, and can be created as follows: 
```
err_v = np.zeros(NBIN)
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
    #bins=asymm_bins,
    bins=BINS,
    range=RANGE,
)[0:3]
```