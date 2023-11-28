## cfg_gnb_zmq.yaml
**1. mcs_table = only qam64 work, qam256 need further adjustment, and qpsk is not in the list**
```
pdsch:
   # mcs_table: qam64    # @1mm - checked work
   # mcs_table: qam256   # srsGNB ERROR: Invalid configuration DU cell detected.
                         # > 256QAM MCS table cannot be used for PDSCH with fallback DCI format in SearchSpace#2
   # mcs_table: qpsk     # --mcs_table: qpsk not in {qam64,qam256}
```