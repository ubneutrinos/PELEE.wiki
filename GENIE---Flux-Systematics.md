These systematics are drawn in the plotter through the function `sys_err` implemented by Roberto, which has been updated to account new file / sample formats.

https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/plotter.py#L1334-L1400

This function accesses the `weightsGenie` and `weightsFlux` variables in the NTuple, which store a vector of weights (one per universe) for each event. The weights are the product of the weights associted with each knob's variation. For GENIE systematics, these weights come from the `genie_all` EventWeight variation, which itself samples universes from about 30 individual GENIE knobs in a correlated way.

The systematic uncertainties are added to the plot thorugh the function call:

```
 cov = self.sys_err("weightsFlux", variable, query, plot_options["range"], plot_options["bins"], "weightSplineTimesTune") + \
       self.sys_err("weightsGenie", variable, query, plot_options["range"], plot_options["bins"], "weightSpline")
```
(see https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/plotter.py#L889)

Currently GENIE knobs that are not included in the `genie_all` variation are not included due to their different implemnetation (+/1 sigma or "alternative model" implementations, rather then multi-verse approach).

MC samples available for processing these variations are available at:

`/uboone/data/users/davidc/searchingfornues/v08_00_00_33/cc0pinp/0131`

These are only a subset of all samples, with remaining (mostly data) samples found in the `0109` folder. The POT normalization for these samples can be found on the google spreadsheet under the `v33/0131` tab:

https://docs.google.com/spreadsheets/d/1vdcm3FoYIF1XiS6qx4qTCbaTH79vu-Sb5j8dnqctaTM/edit?usp=sharing

Example comparison w/o and w/ systematics:


<img src="https://www.nevis.columbia.edu/~dcaratelli/showandtell/stat.png" width="348">
<img src="https://www.nevis.columbia.edu/~dcaratelli/showandtell/fluxsyst.png" width="348">