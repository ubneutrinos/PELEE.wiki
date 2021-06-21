Four scripts are prepared, two for the 1e0p and two for the 1eNp selection. They each check consistency in selected events between a currently available SIDEBAND file and a BLIND NTuple file. The scripts check three conditions: (1) the number of passing events is the same. (2) each event passing from the SIDEBAND file is also found in the BLIND file. (3) each event passing from the BLIND file is also found in the SIDEBAND file. This ensures one-to-one matching in selected events. The scripts ending in `signalopen` check that the same events pass the 1e0p/1eNp BDT cuts (applied before recovery algorithms) in the E > 0.65 energy range (preserving blindness). The scripts ending in `farsideband` check that the same events pass the far-sideband requirement (low-BDT OR high-energy) for the 1e0/1eNp selections.

To run the scripts, follow the example below:

```
root -l
.L  tester_1e0p_unblinding_farsideband.cc
tester_1e0p_unblinding("/path/to/SIDEBAND.root","/path/to/BLIND.root")
```

where the first argument is the path to the already accessible PeLEE sideband NTuple file and the second is the path to the analogous but blind PeLEE NTuple file.

Example output is below:

```
Start loop with 34519 of SIDEBAND file.
Entry num  0
Entry num  10000
Entry num  20000
Entry num  30000
Start loop with 34518 of BLIND file.
Entry num  0
Entry num  10000
Entry num  20000
Entry num  30000
Test (1): same number of events passing?
FAIL -> did not find the sane number of far-sideband events. SIDEBAND file: 104, and BLIND file: 103
Test (2): does every BLIND event have a match in the SIDEBAND file?
PASS -> all events that pass the far-sideband cuts match one-to-one!
Test (3): does every SIDEBAND event have a match in the BLIND file?
FAIL -> run15018 not fund in BLIND file.
FAIL -> not all events that pass the far-sideband cuts match one-to-one.
SUMMARY: TEST FAILED...
``` 

All four scripts are below and can be found in the folder `https://github.com/ubneutrinos/PELEE/tree/newmcfilteredsamples/fileslimmer`.

1. `tester_1eNp_unblinding_farsideband.cc`
2. `tester_1eNp_unblinding_signalopen.cc`
3. `tester_1e0p_unblinding_farsideband.cc`
4. `tester_1e0p_unblinding_signalopen.cc`

The following tests were performed on all four scripts as validation using the Run3 1e19 open-data:

1. Run with the same exact file for the SIDEBAND and BLIND inputs to check that the test PASSES.
2. Remove from the file an event which passes the selection and save it as a copy. Use this file as the SIDEBAND test-file to check that the test FAILS when an event found in the BLIND file cannot be found in the SIDEBAND file.
3. The inverse of the previous test, to verify that the test FAILS when an event is found in the SIDEBAND file but not in the BLIND file.

Checks to be performed:

### Run1 1e0p NTuple checks:

```
root -l
.L  tester_1e0p_unblinding_farsideband.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN1_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN1_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
.q
root -l
.L  tester_1e0p_unblinding_signalopen.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN1_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN1_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
```

### Run1 1eNp NTuple checks:

```
root -l
.L  tester_1eNp_unblinding_farsideband.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN1_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN1_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
.q
root -l
.L  tester_1eNp_unblinding_signalopen.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN1_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN1_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run1_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
```

### Run2 1e0p NTuple checks:

```
root -l
.L  tester_1e0p_unblinding_farsideband.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN2_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN2_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
.q
root -l
.L  tester_1e0p_unblinding_signalopen.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN2_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN2_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
```

### Run2 1eNp NTuple checks:

```
root -l
.L  tester_1eNp_unblinding_farsideband.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN2_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN2_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
.q
root -l
.L  tester_1eNp_unblinding_signalopen.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN2_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN2_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run2_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
```

### Run3 1e0p NTuple checks:

```
root -l
.L  tester_1e0p_unblinding_farsideband.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN3_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN2_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
.q
root -l
.L  tester_1e0p_unblinding_signalopen.cc
tester_1e0p_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1e0p_near_sideband_skimmed.root","/path/to/RUN3_BLIND.root")
tester_1e0p_unblinding("/path/to/RUN3_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1e0p_near_sideband_skimmed.root")
```

### Run3 1eNp NTuple checks:

```
root -l
.L  tester_1eNp_unblinding_farsideband.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN3_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN3_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
.q
root -l
.L  tester_1eNp_unblinding_signalopen.cc
tester_1eNp_unblinding("/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1enp_near_sideband_skimmed.root","/path/to/RUN3_BLIND.root")
tester_1eNp_unblinding("/path/to/RUN3_BLIND.root","/uboone/data/users/cerati/searchingfornues/pelee_sideband_near/run3_neutrinoselection_filt_1enp_near_sideband_skimmed.root")
```