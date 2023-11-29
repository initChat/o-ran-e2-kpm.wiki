# config gNB and UE for different parameters
## cfg_gnb_zmq.yaml
**1. mcs_table = only qam64 work, qam256 need further adjustment, and qpsk is not in the list**
```
pdsch:
   # mcs_table: qam64    # @1mm - checked work
   # mcs_table: qam256   # srsGNB ERROR: Invalid configuration DU cell detected.
                         # > 256QAM MCS table cannot be used for PDSCH with fallback DCI format in SearchSpace#2
   # mcs_table: qpsk     # --mcs_table: qpsk not in {qam64,qam256}
```
2. common_scs
```
cell_cfg:
   # common_scs: 15     # default
   # common_scs: 30     # Common SCS 30kHz is not equal to SSB SCS 15kHz. Different SCS for common and SSB is not supported.
```
3. srate and bandwidth
```
ru_sdr: 
   srate: 11.52        # default
   # srate: 23.04      # for BW=20 MHz (2 x 11.52)
cell_cfg:
   channel_bandwidth_MHz: 10
   # channel_bandwidth_MHz: 20  # not working the UE cannot connect them
```
## cfg_ue_czmq.yaml
1. srate - not working