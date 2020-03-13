Welcome to the PELEE wiki!


Currently operating off branch `separateccpi0sample`.

### GENIE-TUNE

Cuts applied in notebook to remove events with bad weights. 

```
for i,df in enumerate(df_v):
    
    df.loc[ df['weightTune'] <= 0, 'weightTune' ] = 1.
    df.loc[ df['weightTune'] == np.inf, 'weightTune' ] = 1.
    df.loc[ df['weightTune'] > 100, 'weightTune' ] = 1.
    df.loc[ np.isnan(df['weightTune']) == True, 'weightTune' ] = 1.
    df.loc[ df['weightSplineTimesTune'] <= 0, 'weightSplineTimesTune' ] = 1.
    df.loc[ df['weightSplineTimesTune'] == np.inf, 'weightSplineTimesTune' ] = 1.
    df.loc[ df['weightSplineTimesTune'] > 100, 'weightSplineTimesTune' ] = 1.
    df.loc[ np.isnan(df['weightSplineTimesTune']) == True, 'weightSplineTimesTune' ] = 1.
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


### slimmer for selections.

This can be done by passing the slimmer macro a text file with run/subrun/event information. in the PELEE notebooks, this is done for all NTuples via:

```
# create output files based on selection
fname_v = [NUE,NU,PI0,NUE,EXT,BNB,DRT]

for i,name in enumerate(fname_v):
    if (i == 0):
        continue # skip LEE event. This one will be done within SBNFit
        
    df = dfbdt_v[i]

    fout = open(ls.ntuple_path+name+'.txt','w')
    dfsel = df.query(QUERY)
    print ('file %s has %i selected entries'%(name,dfsel.shape[0]))
    for i,row in dfsel.iterrows():
        run = row['run'].values[0]
        sub = row['sub'].values[0]
        evt = row['evt'].values[0]
        fout.write('%i %i %i \n'%(run,sub,evt))
    fout.close()
```

In the slimmer macro, this information is loaded and used as shown below:

```
  // load input text file with event/subrun/run                                                                                                                                                             
  ifstream infile;
  infile.open(textpath);

  int runf,subf,evtf;

  std::map<int,std::vector<int>> run_event_map;

  // for text-file based selection                                                                                                                                                                          
  // is this event in the text file of selected events?                                                                                                                                                     
  infile.clear();
  infile.seekg(0,ios::beg);
  bool foundevent = false;
  int nlines = 0;

  while (1) {
    if (!infile.good()) break;
    nlines += 1;
    infile >> runf >> subf >> evtf;
    if (run_event_map.find(runf) == run_event_map.end()) {
      std::vector<int> evt_v = {evtf};
      run_event_map[runf] = evt_v;
    }
    else {
      run_event_map[runf].push_back( evtf );
    }
  }

```

The events are then found in the map as the event loop through the NTuple is performed:

```
        // find in run/event map                                                                                                                                                                            
        if (run_event_map.find(run) == run_event_map.end())
          continue;

```

### slimmer_nue

### slimmer_numu

### slimmer_1e0p