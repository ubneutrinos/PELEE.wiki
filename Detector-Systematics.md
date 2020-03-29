### Plotting Detector Systematics

```
err_v = np.zeros(NBIN)
detsys = {"mc":err_v,"nue":err_v}
print (detsys)
```
To plot:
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