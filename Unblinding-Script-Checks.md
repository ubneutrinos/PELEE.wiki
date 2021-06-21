Four scripts are prepared, two for the 1e0p and two for the 1eNp selection. They each check consistency in selected events between a currently available SIDEBAND file and a BLIND NTuple file. The scripts check three conditions: (1) the number of passing events is the same. (2) each event passing from the SIDEBAND file is also found in the BLIND file. (3) each event passing from the BLIND file is also found in the SIDEBAND file. This ensures one-to-one matching in selected events. The scripts ending in `signalopen` check that the same events pass the 1e0p/1eNp BDT cuts (applied before recovery algorithms) in the E > 0.65 energy range (preserving blindness). The scripts ending in `farsideband` check that the same events pass the far-sideband requirement (low-BDT OR high-energy) for the 1e0/1eNp selections.

ToDo: Giuseppe point to gpvm location of PeLEE (near+far) run-by-run sideband files.

1. `tester_1eNp_unblinding_farsideband.cc`
2. `tester_1eNp_unblinding_signalopen.cc`
3. `tester_1e0p_unblinding_farsideband.cc`
4. `tester_1e0p_unblinding_signalopen.cc`