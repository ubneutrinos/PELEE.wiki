### Assessing systematics

Notebook name:

`EvaluateDetSys.ipynb` [[link](https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/EvaluateDetSys.ipynb)]

Files for evaluating systematics:

numus/ccpi0/ncpi0s:

`/uboone/data/users/davidc/searchingfornues/v08_00_00_44/0724/noweights/`

For nues, ask David.

The current notebook allows to choose:
* what samples to load.
* what variables to load in the dataframes.
* what selections to apply and what variables / bin-ranges to assess sytematics for.

To load NTuples for the relevant samples, you will need to modify the PATH variable:

`PATH = '/Users/davidc-local/data/searchingfornues/v08_00_00_44/0724/noweights/'`

Note that currently only nue / numu samples are listed. If you want to add additional samples you will need to add the paths for those files in the notebook.

Which samples are loaded is determined by the block below. You may choose to omit several samples, in part based on memory usage. For example, when assessing systematics for nue samples, I group these in three batches (first 5: wire-mod, dE/dx+SCE, and LY variations), otherwise I run out of memory loading the NTuples.

```
DETVAR_N_V = ["X", "YZ", 'aYZ', "aXZ","dEdX","SCE","LYD","LYR","LYA"]
DETVAR_S_V = [mcX,mcYZ,mcAYZ,mcAXZ,mcdEdX,mcSCE,mcLYD,mcLYR,mcLYA]
```

What variables are loaded in the DFs can also depend on the sample used / intended selection. Currently a choice between loading numu and nue variables is available. Variables are loaded with the same functions used in the `load_data_run123.py` script in order to guarantee consistency with the main plotting script. NOTE: recovery variables are not loaded for nue selections, because the recovery variables were not stored in currently available detector-variation samples.

```
if (loadnues):
    load_data_run123.process_uproot(CV,CVDF)
    loadnuevars(CVDF)
if (loadnumus):
    load_data_run123.process_uproot_numu(CV,CVDF)
```

Selecting a selction and the variables to plot: this is done in the block of code below. It is important that the selection query to be used is available in the `unblinding_far_sideband.py` script as this is needed in order to then draw systematics on plots with the `Plotter-Unified.ipynb` notebook. The selection query needs also to be defined in the file `detsysselections.py`. This is somewhat tricky since the query cannot be copy-pasted from `unblinding_far_sideband` due to the need to append `_CV` and `_VAR` to the query depending on whether the sample is from the CV or Det-Var file.


```
if (loadnues):

    sdb_key = 'None'
    pre_key = 'NP'
    sel_key = 'NPBDT'

    QUERY_CV  = detsysselections.BDTCQ("CV")
    QUERY_VAR = detsysselections.BDTCQ("VAR")

if (loadnumus):    
    
    sdb_key = 'None'
    pre_key = 'NUMU'
    sel_key = 'NUMU'

    QUERY_CV  = detsysselections.NUMUSEL("CV")
    QUERY_VAR = detsysselections.NUMUSEL("VAR")
    
sideband = unblinding_far_sideband.sideband_categories[sdb_key]
preselection = unblinding_far_sideband.preselection_categories[pre_key]
sel =  unblinding_far_sideband.selection_categories[sel_key]

SAVEPATH = ls.main_path+'/detsys/'+'{}_{}_{}/'.format(sideband['dir'], preselection['dir'], sel['dir'])

if not os.path.exists(SAVEPATH):
    os.makedirs(SAVEPATH)
```


Choosing what variables to assess systematics for: this is specified in the block below. Note that variables and bin ranges are also loaded directly from the `unblinding_far_sideband.py` script since these are the variables that we often plot for sideband validations. The variable list, and, importantly, binning, can however be modified. In order for the systematics to be properly loaded in the plotter notebook what is important is that (1) the selection query specified above is valid and (2) that systematics have been assessed for the appropriate variable.

```
if (loadnues):
    plot_variables  = unblinding_far_sideband.kinematic_variables
    plot_variables += unblinding_far_sideband.energy_variables
    plot_variables += unblinding_far_sideband.bdt_common_variables_1eNp
    plot_variables += unblinding_far_sideband.bdt_1enp_variables
if (loadnumus):
    plot_variables  = unblinding_far_sideband.numusel_variables
```

The outcome of this systematics evaluation will be three files at a path as the one specified below:

`/data/searchingfornues/v08_00_00_43/0702/detsys/None_NUMU_NUMU/muon_theta_X.*`

This path specifies the selection (`None_NUMU_NUMU`), the variable `muon_theta` (as defined in `load_data_run123.py`) and the detector variation (`X`). The files saved are a `.pdf` showing the impact of the variation on the selection and the correlation matrix, a `.txt` file with 1D diagonal errors, and a `_cov.txt` file with the full covariance matrix.

### Plotting

Once systematics are assessed and the appropriate `.txt` files are available, the input can be provided to the `Plotter-Unified.ipnb` notebook. This is done by specifying two optional inputs for the `plot_variable()` function:

```
detsys=DETSYS,
DETSYSPATH=DETSYSPATH,
```

The first input specifies what samples systematics need to be assessed for. For example, one can specify `DETSYS = {"mc":True}` or `DETSYS = {"mc":True}` depending on whether the systematics should be associated to selected events coming from the generic BNB numu or intrinsic nue samples. Note that this specification is (a) done by sample and not process and (b) currently does not allow for flexibility in choosing different systematics / sample, since they are all taken from the same PATH (this is a feature that can be added). Provided the selection is pure enough, the impact of this approximation should be minor since each plot will be dominated by events from a single sample.

The second input specifies the path where systematics are stored. This can be produced in a similar fashion as done in the notebook used to assess the systematics:

`DETSYSPATH = ls.ntuple_path+'/detsys/{}_{}_{}/'.format(sideband['dir'], preselection['dir'], sel['dir'])`

It is important to note that the binning between the evaluated systematics and the plot being drawn do not need to match. The plotter scripts will automatically handle differences in binning by finding the systematics magnitude appropriate for each bin being plotted. If any bins are out of range with respect to the range used to assess systematics, currently the detector systematic for that bin will be set to 0. Systematics from each of the detector variations are added in quadrature.