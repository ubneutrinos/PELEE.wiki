The notebook Time-Plotter can plot pass-rates for a given selection as a function of time.

You need to define in `localSettings.py` the paths to on/off beam NTuple files:

```
OFFBEAM_PATH = '/home/david/data/searchingfornues/v08_00_00_33/cc0pinp/0304/data_extbnb_mcc9.1_v08_00_00_25_rec2_C1_C2_D1_D2_E1_E2_G1_G2.root'
ONBEAM_FAR_PATH = '/home/david/data/searchingfornues/v08_00_00_42/cc0pinp/0420/neutrinoselection_filt_1enp_far_sideband_skimmed_ALL.root'
ONBEAM_NUMU_PATH = '/home/david/data/searchingfornues/v08_00_00_41/neutrinoselection_filt_C1_D2_E1_F_G1.root'
```

And to text-files which contain POT information for each run:

```
OFFBEAM_POT = 'run_subrun_pot_off.txt'
ONBEAM_FAR_POT  = 'run_subrun_pot_on_farsideband.txt'
ONBEAM_NUMU_POT = 'run_subrun_pot_on_numu.txt'
```

You can find such files on the GPVMs at:

on-beam numu/pi0 POT file: `/uboone/data/users/davidc/searchingfornues/v08_00_00_41/cc0pinp/run_subrun_pot_on_numu.txt` with NTuple: `/uboone/data/users/davidc/searchingfornues/v08_00_00_41/cc0pinp/neutrinoselection_filt_C1_D2_E1_F_G1.root`

off-beam POT file: '/uboone/data/users/davidc/searchingfornues/v08_00_00_33/cc0pinp/0304/run_subrun_pot_off.txt' with NTuple: `/uboone/data/users/davidc/searchingfornues/v08_00_00_33/cc0pinp/0304/data_extbnb_mcc9.1_v08_00_00_25_rec2_C1_C2_D1_D2_E1_E2_G1_G2.root`

on-beam nue far-sideband POT file: `/uboone/data/users/davidc/searchingfornues/v08_00_00_42/cc0pinp/0420/run_subrun_pot_on_farsideband.txt`