# Welcome to the O-RAN-E2 wiki!
**Description**: this page consists of installation, basic running the project, and test the use case nearRT-RIC w/ kpm xapp <br />
**Tutorial**: nearRT-RIC and xApp_kpm: https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html <br />

#### Table of Contents

<!-- toc -->

- [Installation](#installation)
    + [1. Install FlexRIC and dependencies](#1-install-flexric-and-dependencies)
    + [Install Swig](#install-swig)
    + [Installl dependencies](#installl-dependencies)
    + [Install FlexRIC](#install-flexric)
    + [change gcc and g++ version to 10](#change-gcc-and-g-version-to-10)
    + [Install ccache (for fast re-compilation)](#install-ccache-for-fast-re-compilation)
    + [2. USRP](#2-usrp)
    + [2.1 UHD driver](#21-uhd-driver)
      - [install UHD](#install-uhd)
      - [Download the UHD FPGA images](#download-the-uhd-fpga-images)
      - [Install gnu radio (already done)](#install-gnu-radio-already-done)
      - [Configure USB](#configure-usb)
      - [Connect the USRP](#connect-the-usrp)
      - [Thread priority scheduling](#thread-priority-scheduling)
    + [2. ZeroMQ](#2-zeromq)
    + [3. srsRAN_Project](#3-srsran_project)
    + [4. srsRAN_4G](#4-srsran_4g)
    + [5. Config gNB and UE](#5-config-gnb-and-ue)
      - [5.1 for nearRT-RIC and xApp](#51-for-nearrt-ric-and-xapp)
      - [5.2 for USRP 210](#52-for-usrp-210)
- [Running the network](#running-the-network)
    + [1. open5GS core](#1-open5gs-core)
    + [2. NearRT-RIC](#2-nearrt-ric)
    + [3. gNB](#3-gnb)
    + [4. srsUE](#4-srsue)
    + [Test IP Traffic with Ping. The ping test will run alongside with the next test (xApp). Wihtout ping running, RSRP metrics receive from xapp_kpm_moni will result as RSRP = 0.](#test-ip-traffic-with-ping-the-ping-test-will-run-alongside-with-the-next-test-xapp-wihtout-ping-running-rsrp-metrics-receive-from-xapp_kpm_moni-will-result-as-rsrp--0)
    + [xApp](#xapp)

<!-- tocstop -->

# Installation
### 1. Install FlexRIC and dependencies
### Install Swig

follow this link: https://swig.org/svn.html
```
$ git clone https://github.com/swig/swig.git
$ cd swig
$ ./autogen.sh
$ ./configure --prefix=/usr/
$ make
$ make install (if not work use sudo make install)
```
if you cannot **_make_** 
- maybe your folder contain 'spacebar' in the name
- or need to install autoconf, automake, aclocal

### Installl dependencies
`$ sudo apt install libsctp-dev python3.8 cmake-curses-gui libpcre2-dev python3-dev`

### Install FlexRIC 
clone the branch 'e2ap-v2', and download the patch from the [main link](https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html)

```
$ git clone https://gitlab.eurecom.fr/mosaic5g/flexric.git
$ cd flexric
$ git checkout e2ap-v2
$ git apply -v ./flexric.patch
$ mkdir build
$ cd build
$ cmake ../
$ make
$ make install
```
note
- if your `flexric.patch` still shown in `git status`, don't worry, just apply it
- successful result look ([like this](https://github.com/pchat-imm/O-RAN-E2/assets/40858099/7b289958-38c7-45b2-aab5-ffe028d56d16))
- if your **_make_** not successful ([like this](https://github.com/pchat-imm/O-RAN-E2/assets/40858099/477cca85-d84f-4758-9b31-1ca518f84e7f))

### change gcc and g++ version to 10
follow this link: https://linuxconfig.org/how-to-switch-between-multiple-gcc-and-g-compiler-versions-on-ubuntu-22-04-lts-jammy-jellyfish

Install GCC and G++ compiler
```
$ sudo apt update
$ sudo apt install build-essential
$ sudo apt -y install gcc-10 g++-10
```
Update alternative, then compile the version 10, and check if the version selected correctly
```
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 10
$ sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 10
$ sudo update-alternatives --config gcc
$ sudo update-alternatives --config g++
$ gcc --version
$ g++ --version
```

### Install ccache (for fast re-compilation)
before make any code with gcc, g++ <br />
installation following this link: https://askubuntu.com/questions/470545/how-do-i-set-up-ccache
```
# Install package
sudo apt install -y ccache

# Update symlinks
sudo /usr/sbin/update-ccache-symlinks

# Prepend ccache into the PATH
echo 'export PATH="/usr/lib/ccache:$PATH"' | tee -a ~/.bashrc

# Source bashrc to test the new PATH
source ~/.bashrc && echo $PATH
```
path will looks like this 
```
/usr/lib/ccache/:/usr/lib/ccache/:/home/chatchamon/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/snap/bin
```
and the gcc and g++ will run faster when you 'configure/compile' again, make sure ti deletre 'Cmake/ourput' files
```
/usr/lib/ccache//gcc
/usr/lib/ccache//g++
```

### 2. USRP
### 2.1 UHD driver
following this page: https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux

#### install UHD 
- update the system and install dependencies
```
>> sudo apt-get update

>> sudo apt-get -y install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool fort77 g++ gir1.2-gtk-3.0 git gobject-introspection gpsd gpsd-clients inetutils-tools libasound2-dev libboost-all-dev libcomedi-dev libcppunit-dev libfftw3-bin libfftw3-dev libfftw3-doc libfontconfig1-dev libgmp-dev libgps-dev libgsl-dev liblog4cpp5-dev libncurses5 libncurses5-dev libpulse-dev libqt5opengl5-dev libqwt-qt5-dev libsdl1.2-dev libtool libudev-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev libxi-dev libxrender-dev libzmq3-dev libzmq5 ncurses-bin python3-cheetah python3-click python3-click-plugins python3-click-threading python3-dev python3-docutils python3-gi python3-gi-cairo python3-gps python3-lxml python3-mako python3-numpy python3-opengl python3-pyqt5 python3-requests python3-scipy python3-setuptools python3-six python3-sphinx python3-yaml python3-zmq python3-ruamel.yaml swig wget
```
- build and install UHD from source code
```
git clone https://github.com/EttusResearch/uhd
cd uhd
```
- select LTS version of UHD either 3.15 or 4.0 as recomended (https://docs.srsran.com/projects/project/en/latest/user_manuals/source/installation.html)
```
# check full tag version
git tag -l

# select version
git checkout v4.0.0.0
```
- then create build folder within the repo
```
cd host
mkdir build
cd build
cmake ..
```
the cmake should return, if not please check the website
```
--   Boost include directories: /usr/include
--   Boost library directories: /usr/lib/x86_64-linux-gnu
```
then `make` it
```
make

# optional
make test
```
- after that, install UHD with default install prefix under the /usr/local/lib
```
sudo make install
```
- update the system's shared library cache
```
sudo ldconfig
``` 
export environment variable defined with other folder, add this line to the end of `sudo nano $HOME/.bashrc`
```
export LD_LIBRARY_PATH=/usr/local/lib
```
close the terminal, then open and run the command without connecting any devices to see if it has uhd installed
```
uhd_find_devices
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
No UHD Devices Found
```
#### Download the UHD FPGA images 
```
sudo uhd_images_downloader  
```

<details>
  <summary>Result</summary>

```
>> sudo uhd_images_downloader  
[INFO] Using base URL: https://files.ettus.com/binaries/cache/
[INFO] Images destination: /usr/local/share/uhd/images
[INFO] No inventory file found at /usr/local/share/uhd/images/inventory.json. Creating an empty one.
21486 kB / 21486 kB (100%) x3xx_x310_fpga_default-gbe53058.zip
20061 kB / 20061 kB (100%) x3xx_x300_fpga_default-gbe53058.zip
01152 kB / 01152 kB (100%) e3xx_e310_sg1_fpga_default-gbe53058.zip
01138 kB / 01138 kB (100%) e3xx_e310_sg3_fpga_default-gbe53058.zip
10194 kB / 10194 kB (100%) e3xx_e320_fpga_default-g413ebee.zip
20816 kB / 20816 kB (100%) n3xx_n310_fpga_default-gbe53058.zip
14296 kB / 14296 kB (100%) n3xx_n300_fpga_default-gbe53058.zip
27135 kB / 27135 kB (100%) n3xx_n320_fpga_default-gbe53058.zip
00488 kB / 00488 kB (100%) b2xx_b200_fpga_default-gf2ec5c9.zip
00482 kB / 00482 kB (100%) b2xx_b200mini_fpga_default-gf2ec5c9.zip
00867 kB / 00867 kB (100%) b2xx_b210_fpga_default-gf2ec5c9.zip
00521 kB / 00521 kB (100%) b2xx_b205mini_fpga_default-gf2ec5c9.zip
00167 kB / 00167 kB (100%) b2xx_common_fw_default-g437381b.zip
00007 kB / 00007 kB (100%) usrp2_usrp2_fw_default-g6bea23d.zip
00450 kB / 00450 kB (100%) usrp2_usrp2_fpga_default-g6bea23d.zip
02415 kB / 02415 kB (100%) usrp2_n200_fpga_default-g6bea23d.zip
00009 kB / 00009 kB (100%) usrp2_n200_fw_default-g6bea23d.zip
02757 kB / 02757 kB (100%) usrp2_n210_fpga_default-g6bea23d.zip
00009 kB / 00009 kB (100%) usrp2_n210_fw_default-g6bea23d.zip
02123 kB / 02123 kB (100%) n230_n230_fpga_default-ge57dfe0.zip
00319 kB / 00319 kB (100%) usrp1_usrp1_fpga_default-g6bea23d.zip
00522 kB / 00522 kB (100%) usrp1_b100_fpga_default-g6bea23d.zip
00006 kB / 00006 kB (100%) usrp1_b100_fw_default-g6bea23d.zip
00017 kB / 00017 kB (100%) octoclock_octoclock_fw_default-g14000041.zip
04839 kB / 04839 kB (100%) usb_common_windrv_default-g14000041.zip
[INFO] Images download complete.
```
</details>

#### Install gnu radio (already done)

#### Configure USB
- update udev rule so non-root users can access the device. his step for b200,b210,b200mini. Make sure no device connect when running commands
```
cd /uhd/host/utils
sudo cp uhd-usrp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```
#### Connect the USRP
- with USB interface, `lsusb` command should show `Ettus Research LLC USRP B210` with VID:PID of `2500:0021`
```
>> lsusb
Bus 003 Device 015: ID 2500:0020 Ettus Research LLC USRP B210
```
- check other command to see if uhd is working including: `uhd_find_devices`, `uhd_usrp_probe`, and example in `/usr/local/lib/uhd/example` <br />
<details>
  <summary>uhd_find_devices </summary>

```
>> uhd_find_devices 
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
[INFO] [B200] Loading firmware image: /usr/local/share/uhd/images/usrp_b200_fw.hex...
--------------------------------------------------
-- UHD Device 0
--------------------------------------------------
Device Address:
    serial: 326C096
    name: MyB210
    product: B210
    type: b200

```
</details>

<details>
  <summary>uhd_usrp_probe </summary>

```
>> uhd_usrp_probe 
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
[INFO] [B200] Detected Device: B210
[INFO] [B200] Loading FPGA image: /usr/local/share/uhd/images/usrp_b210_fpga.bin...
[INFO] [B200] Operating over USB 3.
[INFO] [B200] Detecting internal GPSDO.... 
[INFO] [GPS] No GPSDO found
[INFO] [B200] Initialize CODEC control...
[INFO] [B200] Initialize Radio control...
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Setting master clock rate selection to 'automatic'.
[INFO] [B200] Asking for clock rate 16.000000 MHz... 
[INFO] [B200] Actually got clock rate 16.000000 MHz.
  _____________________________________________________
 /
|       Device: B-Series Device
|     _____________________________________________________
|    /
|   |       Mboard: B210
|   |   serial: 326C096
|   |   name: MyB210
|   |   product: 2
|   |   revision: 4
|   |   FW Version: 8.0
|   |   FPGA Version: 16.0
|   |   
|   |   Time sources:  none, internal, external, gpsdo
|   |   Clock sources: internal, external, gpsdo
|   |   Sensors: ref_locked
|   |     _____________________________________________________
|   |    /
|   |   |       RX DSP: 0
|   |   |   
|   |   |   Freq range: -8.000 to 8.000 MHz
|   |     _____________________________________________________
|   |    /
|   |   |       RX DSP: 1
|   |   |   
|   |   |   Freq range: -8.000 to 8.000 MHz
|   |     _____________________________________________________
|   |    /
|   |   |       RX Dboard: A
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       RX Frontend: A
|   |   |   |   Name: FE-RX2
|   |   |   |   Antennas: TX/RX, RX2
|   |   |   |   Sensors: temp, rssi, lo_locked
|   |   |   |   Freq range: 50.000 to 6000.000 MHz
|   |   |   |   Gain range PGA: 0.0 to 76.0 step 1.0 dB
|   |   |   |   Bandwidth range: 200000.0 to 56000000.0 step 0.0 Hz
|   |   |   |   Connection Type: IQ
|   |   |   |   Uses LO offset: No
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       RX Frontend: B
|   |   |   |   Name: FE-RX1
|   |   |   |   Antennas: TX/RX, RX2
|   |   |   |   Sensors: temp, rssi, lo_locked
|   |   |   |   Freq range: 50.000 to 6000.000 MHz
|   |   |   |   Gain range PGA: 0.0 to 76.0 step 1.0 dB
|   |   |   |   Bandwidth range: 200000.0 to 56000000.0 step 0.0 Hz
|   |   |   |   Connection Type: IQ
|   |   |   |   Uses LO offset: No
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       RX Codec: A
|   |   |   |   Name: B210 RX dual ADC
|   |   |   |   Gain Elements: None
|   |     _____________________________________________________
|   |    /
|   |   |       TX DSP: 0
|   |   |   
|   |   |   Freq range: -8.000 to 8.000 MHz
|   |     _____________________________________________________
|   |    /
|   |   |       TX DSP: 1
|   |   |   
|   |   |   Freq range: -8.000 to 8.000 MHz
|   |     _____________________________________________________
|   |    /
|   |   |       TX Dboard: A
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       TX Frontend: A
|   |   |   |   Name: FE-TX2
|   |   |   |   Antennas: TX/RX
|   |   |   |   Sensors: temp, lo_locked
|   |   |   |   Freq range: 50.000 to 6000.000 MHz
|   |   |   |   Gain range PGA: 0.0 to 89.8 step 0.2 dB
|   |   |   |   Bandwidth range: 200000.0 to 56000000.0 step 0.0 Hz
|   |   |   |   Connection Type: IQ
|   |   |   |   Uses LO offset: No
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       TX Frontend: B
|   |   |   |   Name: FE-TX1
|   |   |   |   Antennas: TX/RX
|   |   |   |   Sensors: temp, lo_locked
|   |   |   |   Freq range: 50.000 to 6000.000 MHz
|   |   |   |   Gain range PGA: 0.0 to 89.8 step 0.2 dB
|   |   |   |   Bandwidth range: 200000.0 to 56000000.0 step 0.0 Hz
|   |   |   |   Connection Type: IQ
|   |   |   |   Uses LO offset: No
|   |   |     _____________________________________________________
|   |   |    /
|   |   |   |       TX Codec: A
|   |   |   |   Name: B210 TX dual DAC
|   |   |   |   Gain Elements: None

```
</details>

<details>
  <summary> benchmark_rate in  uhd example</summary>
  
```
sudo ./benchmark_rate --rx_rate 10e6 --tx_rate 10e6

[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
[00:00:00.000118] Creating the usrp device with: ...
[INFO] [B200] Detected Device: B210
[INFO] [B200] Operating over USB 3.
[INFO] [B200] Initialize CODEC control...
[INFO] [B200] Initialize Radio control...
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Setting master clock rate selection to 'automatic'.
[INFO] [B200] Asking for clock rate 16.000000 MHz... 
[INFO] [B200] Actually got clock rate 16.000000 MHz.
Using Device: Single USRP:
  Device: B-Series Device
  Mboard 0: B210
  RX Channel: 0
    RX DSP: 0
    RX Dboard: A
    RX Subdev: FE-RX2
  RX Channel: 1
    RX DSP: 1
    RX Dboard: A
    RX Subdev: FE-RX1
  TX Channel: 0
    TX DSP: 0
    TX Dboard: A
    TX Subdev: FE-TX2
  TX Channel: 1
    TX DSP: 1
    TX Dboard: A
    TX Subdev: FE-TX1

[00:00:02.295728978] Setting device timestamp to 0...
[INFO] [B200] Asking for clock rate 40.000000 MHz... 
[INFO] [B200] Actually got clock rate 40.000000 MHz.
[00:00:02.692968427] Testing receive rate 10.000000 Msps on 1 channels
Setting TX spp to 2040
[00:00:02.715658392] Testing transmit rate 10.000000 Msps on 1 channels
[00:00:12.972366349] Benchmark complete.


Benchmark rate summary:
  Num received samples:     102746818
  Num dropped samples:      0
  Num overruns detected:    0
  Num transmitted samples:  102585480
  Num sequence errors (Tx): 0
  Num sequence errors (Rx): 0
  Num underruns detected:   0
  Num late commands:        0
  Num timeouts (Tx):        0
  Num timeouts (Rx):        0


Done!
```
</details>>


#### Thread priority scheduling
[ ] add info here (from: https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux)



### 2. ZeroMQ
not install from source (https://github.com/zeromq/libzmq/issues/4390) <br />
but install from package: `$ sudo apt-get install libzmq3-dev`

```
git clone https://github.com/zeromq/czmq.git
cd czmq
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```



### 3. srsRAN_Project
from this link: https://github.com/srsran/srsRAN_Project/issues/158

install dependencies as we cannot install zeromq from source, then install srsRAN_Project, and finish make result look like ([finish](https://github.com/pchat-imm/O-RAN-E2/assets/40858099/3bc09335-e3eb-4ba6-ab21-46268ef55f8a))
```
$ sudo apt install cmake make pkg-config libfftw3-dev libmbedtls-dev libsctp-dev libyaml-cpp-dev libgtest-dev


$ git clone https://github.com/srsran/srsRAN_Project.git
$ cd srsRAN_Project
$ mkdir build
$ cd build
$ cmake ../ -DENABLE_EXPORT=ON -DENABLE_ZEROMQ=ON -DAUTO_DETECT_ISA=OFF
$ make -j`nproc`
```

also during cmake it show zeromq disable by default 
```
-- Checking for module 'ZeroMQ'
--   No package 'ZeroMQ' found
-- Found libZEROMQ: /usr/include, /usr/lib/x86_64-linux-gnu/libzmq.so
```

### 4. srsRAN_4G
install dependencies from this link: https://docs.srsran.com/projects/4g/en/latest/general/source/1_installation.html 
```
sudo apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
```
make the czmq again
```
git clone https://github.com/zeromq/czmq.git
cd czmq
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```

then install srsRAN_4G through zeroMQ, from this link: https://docs.srsran.com/projects/4g/en/latest/app_notes/source/zeromq/source/index.html
```
git clone https://github.com/srsRAN/srsRAN_4G.git
cd srsRAN_4G
mkdir build
cd build
cmake ../
make
```
during cmake, it should show that zeromq should disable by default 
```
-- Checking for module 'ZeroMQ'
--   No package 'ZeroMQ' found
-- Found libZEROMQ: /usr/include, /usr/lib/x86_64-linux-gnu/libzmq.so
```

in case zeromq link like below, you need to make the czmq again, before delete and install srsRAN_4G again to link zeromq with them
```
FINDING ZEROMQ.
-- Found Boost: /usr/lib/x86_64-linux-gnu/cmake/Boost-1.74.0/BoostConfig.cmake (found suitable version "1.74.0", minimum required is "1.35") found components: program_options
```

### 5. Config gNB and UE
#### 5.1 for nearRT-RIC and xApp
download gnb and ue config files from https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html \
the gNB change is Enable E2 agents in all DUs and enable E2SM_KPM service module:
```
e2:
  enable_du_e2: true                # Enable DU E2 agent (one for each DU instance)
  e2sm_kpm_enabled: true            # Enable KPM service module
```
and Enable E2AP packet captures and set the name of the output pcap file:
```
pcap:
  e2ap_enable: true                 # Set to true to enable E2AP PCAPs.
  e2ap_filename: /tmp/gnb_e2ap.pcap # Path where the E2AP PCAP is stored.
```
#### 5.2 for USRP 210
```
amf:
  addr: 10.53.1.2                                                 # The address or hostname of the AMF.
  bind_addr: 10.53.1.1                                            # A local IP that the gNB binds to for>

ru_sdr:
  device_driver: uhd                                              # The RF driver name.
  device_args: type=b200                                          # Optionally pass arguments to the selected RF driver.
  sync: internal                                                  # (@!mm - changed from `external` to `internal`) external as GPSD0
  srate: 23.04                                                    # RF sample rate might need to be adjusted according to selected bandwidth.
  tx_gain: 75                                                     # Transmit gain of the RF might need to adjusted to the given situation.
  rx_gain: 75                                                     # Receive gain of the RF might need to adjusted to the given situation.

cell_cfg:
  dl_arfcn: 368500                                                # ARFCN of the downlink carrier (center frequency).
  band: 3                                                         # The NR band.
  channel_bandwidth_MHz: 20                                       # Bandwith in MHz. Number of PRBs will be automatically derived.
  common_scs: 15                                                  # Subcarrier spacing in kHz used for data.
  plmn: "00101"                                                   # PLMN broadcasted by the gNB.
  tac: 7                                                          # Tracking area code (needs to match the core configuration). 
  pdcch:
    dedicated:
      ss2_type: common                                            # Set search space to common to match capabilities
      dci_format_0_1_and_1_1: false                               # Use fallback DCI to match srsUE capabilities
    common:
      ss0_index: 0                                                # Set search space zero index to match srsUE capabilities
      coreset0_index: 12                                          # Set search CORESET Zero index to match srsUE capabilities
  prach:
    prach_config_index: 1        
```



# Running the network
in the following order
1. open5GS
2. NearRT-RIC
3. gNB
4. UE
5. start IP traffic (e.g. ping)
6. xApp
from the list, we will open 6 terminal window for each of them

### 1. open5GS core
from srsRAN_Project/docker
```
cd ./srsRAN_Project/docker
sudo docker-compose up --build 5gc
```
in case it cannot run try
```
sudo docker compose up --build 5gc
```

from this issue: https://github.com/srsran/srsRAN_Project/issues/198, we need to comment line 79 `COPY subscriver_db.cs[v] .` in the srsRAN_Project/docker/open5gs/Dockerfile. and the issue will be solved

in case of issue, following this simple troubleshooting [https://open5gs.org/open5gs/docs/troubleshoot/01-simple-issues/](https://open5gs.org/open5gs/docs/troubleshoot/01-simple-issues/).
- replace `<command>` with `stop`, then do it again with `restart`
```
>> sudo -i
$ systemctl <command> open5gs-mmed.service
$ systemctl <command> open5gs-sgwcd.service
$ systemctl <command> open5gs-smfd.service
$ systemctl <command> open5gs-amfd.service
$ systemctl <command> open5gs-sgwud.service
$ systemctl <command> open5gs-upfd.service
$ systemctl <command> open5gs-hssd.service
$ systemctl <command> open5gs-pcrfd.service
$ systemctl <command> open5gs-nrfd.service
$ systemctl <command> open5gs-scpd.service
$ systemctl <command> open5gs-ausfd.service
$ systemctl <command> open5gs-udmd.service
$ systemctl <command> open5gs-pcfd.service
$ systemctl <command> open5gs-nssfd.service
$ systemctl <command> open5gs-bsfd.service
$ systemctl <command> open5gs-udrd.service
>> exit
```
However, if the issue state the replicate of docker, just delete the docker, and sudo docker compose again
```
[+] Running 0/0
 ⠋ Container 148131f3b311_open5gs_5gc  Recreate                                           0.0s 
Error response from daemon: Conflict. The container name "/148131f3b311_open5gs_5gc" is already in use by container "148131f3b31128cd348f0b0ad5cc07052820374a638021a23fb9baf02a6a5dac". You have to remove (or rename) that container to be able to reuse that name.

>> sudo docker ps -a
CONTAINER ID   IMAGE          COMMAND                  CREATED       STATUS                      PORTS     NAMES
148131f3b311   107986675870   "./open5gs_entrypoin…"   3 weeks ago   Exited (139) 24 hours ago             148131f3b311_open5gs_5gc

>> sudo docker rm 148131f3b311_open5gs_5gc
148131f3b311_open5gs_5gc
chatchamon@worker01:~/o-ran-e2-kpm/czmq/srsRAN_Project/docker$ sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```

### 2. NearRT-RIC
Start example NearRT-RIC provided in FlexRIC framework:
```
./flexric/build/examples/ric/nearRT-RIC
```
```
oem@oem-ThinkPad-L14-Gen-2:~/work/flexric/build/examples/ric$ ./nearRT-RIC
Setting the config -c file to /usr/local/etc/flexric/flexric.conf
Setting path -p for the shared libraries to /usr/local/lib/flexric/
[NEAR-RIC]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36421
[NEAR-RIC]: Initializing 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 147 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
[iApp]: Initializing ... 
[iApp]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36422
fd created with 6 
```

### 3. gNB
start with CPU performance mode
- The CPU governor of the PC should be set to performance mode to allow for maximum compute power and throughput. Config for Ubuntu
```
echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```
- then config in the srsran script
```
>> cd o-ran-e2-kpm/czmq/srsRAN_Project
>> sudo ./scripts/srsran_performance 

Would you like to set the CPU governor to performance: [Y/n]: y
Scaling governor set to performance
Would you like to disable KMS polling: [Y/n]: y
Disabled DRM KMS polling
Would you like to tweak the network buffer sizes: [Y/n]: y
net.core.wmem_max = 33554432
net.core.rmem_max = 33554432
net.core.wmem_default = 33554432
net.core.rmem_default = 33554432
Tweaked network buffer sizes
```
Then continue with config files and run the gNB
- download config file (gNB.conf): https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html <br />
- put the file in folder `./srsRAN_Project/build/apps/gnb`
- run command `sudo ./gnb -c gnb_zmq.yaml`
```
oem@oem-ThinkPad-L14-Gen-2:~/work/srsRAN_Project/build/apps/gnb$ sudo ./gnb -c gnb_zmq.yaml
Lower PHY in executor blocking mode.

--== srsRAN gNB (commit 1afd7240f) ==--

Connecting to AMF on 10.53.1.2:38412
srsLog error - Unable to create log file "/tmp/gnb.log": Permission denied
Available radio types: zmq.
Connecting to NearRT-RIC on 127.0.0.1:36421
Cell pci=1, bw=10 MHz, dl_arfcn=368500 (n3), dl_freq=1842.5 MHz, dl_ssb_arfcn=368410, ul_freq=1747.5 MHz

==== gNodeB started ===
```
The Connecting to AMF on `10.53.1.2:38412` message indicates that gNB initiated a connection to the core. While, the Connecting to NearRT-RIC on `127.0.0.1:36421` message indicates that gNB initiated a connection to the NearRT-RIC.

If the connection attempt is successful, the following (or similar) will be displayed on the NearRT-RIC console:
```
Received message with id = 411, port = 24260 
[E2AP] Received SETUP-REQUEST from PLMN   1. 1 Node ID 411 RAN type ngran_gNB
[NEAR-RIC]: Accepting RAN function ID 147 with def = `0ORAN-E2SM-KPM 
[NEAR-RIC]: Accepting interfaceType 0
```

and on open5gs screen show
```
open5gs_5gc | 09/15 06:24:40.598: [amf] INFO: gNB-N2 accepted[10.53.1.1]:52906 in ng-path module (../src/amf/ngap-sctp.c:113)
open5gs_5gc | 09/15 06:24:40.598: [amf] INFO: gNB-N2 accepted[10.53.1.1] in master_sm module (../src/amf/amf-sm.c:706)
open5gs_5gc | 09/15 06:24:40.598: [amf] INFO: [Added] Number of gNBs is now 1 (../src/amf/context.c:1034)
open5gs_5gc | 09/15 06:24:40.598: [amf] INFO: gNB-N2[10.53.1.1] max_num_of_ostreams : 30 (../src/amf/amf-sm.c:745)
```
- in case socket is in used like below, kill it with 
```
sudo netstat -plten
sudo kill -9 <port number>
```

### 4. srsUE
- download config file (ue.conf): https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html <br />
- put the file in folder `./srsRAN_4G/build/srsue/src`

before run the command 
- add ue1 `sudo ip netns add ue1`
- check ue `sudo ip netns list`
or else it will show `Failed to setup/configure GW interface`

then
- run command `sudo ./srsue ./ue_zmq.conf`
```
oem@oem-ThinkPad-L14-Gen-2:~/work/srsRAN_4G/build/srsue/src$ sudo ./srsue ./ue_zmq.conf 
[sudo] password for oem: 
Active RF plugins: libsrsran_rf_zmq.so
Inactive RF plugins: 
Reading configuration file ./ue_zmq.conf...

Built in Release mode using commit fa56836b1 on branch master.

Opening 1 channels in RF device=zmq with args=tx_port=tcp://127.0.0.1:2001,rx_port=tcp://127.0.0.1:2000,base_srate=11.52e6
Supported RF device list: zmq file
CHx base_srate=11.52e6
Current sample rate is 1.92 MHz with a base rate of 11.52 MHz (x6 decimation)
CH0 rx_port=tcp://127.0.0.1:2000
CH0 tx_port=tcp://127.0.0.1:2001
Current sample rate is 11.52 MHz with a base rate of 11.52 MHz (x1 decimation)
Current sample rate is 11.52 MHz with a base rate of 11.52 MHz (x1 decimation)
Waiting PHY to initialize ... done!
Attaching UE...
Random Access Transmission: prach_occasion=0, preamble_index=0, ra-rnti=0x39, tti=1614
Random Access Complete.     c-rnti=0x4601, ta=0
RRC Connected
PDU Session Establishment successful. IP: 10.45.1.2
RRC NR reconfiguration successful.
```
It is clear that the connection has been made successfully once the UE has been assigned an IP, this is seen in `PDU Session Establishment successful. IP: 10.45.1.2`. The NR connection is then confirmed with the `RRC NR reconfiguration successful`. message.

if PDU session not create like `Failed to setup/configure GW interface` could be from incomplete make/make install. So need to repeat the installation

### Test IP Traffic with Ping. The ping test will run alongside with the next test (xApp). Wihtout ping running, RSRP metrics receive from xapp_kpm_moni will result as RSRP = 0.
we add ue1 from link: https://docs.srsran.com/projects/project/en/latest/tutorials/source/srsUE/source/index.html#srsue-appnote at section 
- add ue1 `sudo ip netns add ue1`
- check ue `sudo ip netns list`

then we test ping. 
- open another terminal to `./srsRAN_4G/build/srsue/src`
- test ping `sudo ip netns exec ue1 ping -i 0.1 10.45.1.1`
```
oem@oem-ThinkPad-L14-Gen-2:~/work/srsRAN_4G/build/srsue/src$ sudo ip netns exec ue1 ping -i 0.1 10.45.1.1
[sudo] password for oem: 
PING 10.45.1.1 (10.45.1.1) 56(84) bytes of data.
64 bytes from 10.45.1.1: icmp_seq=1 ttl=64 time=30.8 ms
64 bytes from 10.45.1.1: icmp_seq=2 ttl=64 time=55.6 ms
64 bytes from 10.45.1.1: icmp_seq=3 ttl=64 time=38.6 ms
64 bytes from 10.45.1.1: icmp_seq=4 ttl=64 time=21.7 ms
64 bytes from 10.45.1.1: icmp_seq=5 ttl=64 time=45.3 ms
```
and on UE screen show
```
sudo ip netns exec ue1 ping -i 0.1 10.45.1.1
```
### xApp
- go to `./flexric/build/example/xApp/c/monitor`
- command `./xapp_kpm_moni`
```
oem@oem-ThinkPad-L14-Gen-2:~/work/flexric/build/examples/xApp/c/monitor$ ./xapp_kpm_moni
Setting the config -c file to /usr/local/etc/flexric/flexric.conf
Setting path -p for the shared libraries to /usr/local/lib/flexric/
[xAapp]: Initializing ... 
[xApp]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36422
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libpdcp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libmac_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libtc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libgtp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libslice_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librlc_sm.so 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 147 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
Filename = /tmp/xapp_db_1694764595397918 
 [xApp]: E42 SETUP-REQUEST sent
adding event fd = 8 ev-> 4 
[xApp]: E42 SETUP-RESPONSE received
[xApp]: xApp ID = 7 
Registered E2 Nodes = 1 
Pending event size before remove = 1 
Connected E2 nodes = 1
Registered node 0 ran func id = 147 
 Generated of req_id = 1 
[xApp]: RIC SUBSCRIPTION REQUEST sent
adding event fd = 8 ev-> 5 
[xApp]: SUBSCRIPTION RESPONSE received
Pending event size before remove = 1 
[xApp]: Successfully SUBSCRIBED to ran function = 147 
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Received RIC Indication:
---Metric: RSRP: Value: 0
Remove handle number = 1 
E42 RIC_SUBSCRIPTION_DELETE_REQUEST  sdr->ric_id.ran_func_id 147  sdr->ric_id.ric_req_id 1 
[xApp]: E42 SUBSCRIPTION-DELETE sent 
adding event fd = 8 ev-> 7 
Received RIC Indication:
---Metric: RSRP: Value: 0
[xApp]: E42 SUBSCRIPTION DELETE RESPONSE received
Pending event size before remove = 1 
[xApp]: Successfully received SUBSCRIPTION-DELETE-RESPONSE 
Closing the agent socket: Socket operation on non-socket 
[xApp]: Sucessfully stopped 
Test xApp run SUCCESSFULLY
```

The result above has no ping running. With ping running RSRP = 65. Note that the result won't be change because we run in ZeroMQ.

from: https://docs.srsran.com/projects/project/en/latest/tutorials/source/flexric/source/index.html
```
[xApp]: RIC SUBSCRIPTION REQUEST sent
adding event fd = 8 ev-> 5
[xApp]: SUBSCRIPTION RESPONSE received
Pending event size before remove = 1
[xApp]: Successfully SUBSCRIBED to ran function = 147
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Received RIC Indication:
---Metric: RSRP: Value: 65
Remove handle number = 1
E42 RIC_SUBSCRIPTION_DELETE_REQUEST  sdr->ric_id.ran_func_id 147  sdr->ric_id.ric_req_id 1
[xApp]: E42 SUBSCRIPTION-DELETE sent
adding event fd = 8 ev-> 7
Received RIC Indication:
---Metric: RSRP: Value: 65
[xApp]: E42 SUBSCRIPTION DELETE RESPONSE received
Pending event size before remove = 1
[xApp]: Successfully received SUBSCRIPTION-DELETE-RESPONSE
Closing the agent socket: Socket operation on non-socket
[xApp]: Sucessfully stopped
```

for recent update (as tested on 29/11/2023) they change from RSRP metrics to DRB.RlcSduTransmittedVolumeDL - Data Radio Bearer RLC SDU (package type in RLC layer)
```
chatchamon@chatchamon-ThinkPad-L14-Gen-2:~/o-ran-e2-kpm/flexric/build/examples/xApp/c/monitor$ ./xapp_kpm_moni 
Setting the config -c file to /usr/local/etc/flexric/flexric.conf
Setting path -p for the shared libraries to /usr/local/lib/flexric/
[xAapp]: Initializing ... 
[xApp]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36422
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libpdcp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libmac_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libtc_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libgtp_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libslice_sm.so 
[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/librlc_sm.so 
[NEAR-RIC]: Loading SM ID = 144 with def = PDCP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 142 with def = MAC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 147 with def = ORAN-E2SM-KPM 
[NEAR-RIC]: Loading SM ID = 146 with def = TC_STATS_V0 
[NEAR-RIC]: Loading SM ID = 148 with def = GTP_STATS_V0 
[NEAR-RIC]: Loading SM ID = 145 with def = SLICE_STATS_V0 
[NEAR-RIC]: Loading SM ID = 143 with def = RLC_STATS_V0 
Filename = /tmp/xapp_db_1701248761004926 
 [xApp]: E42 SETUP-REQUEST sent
adding event fd = 8 ev-> 4 
[xApp]: E42 SETUP-RESPONSE received
[xApp]: xApp ID = 7 
Registered E2 Nodes = 1 
Pending event size before remove = 1 
Connected E2 nodes = 1
Registered node 0 ran func id = 147 
 Generated of req_id = 1 
[xApp]: RIC SUBSCRIPTION REQUEST sent
adding event fd = 8 ev-> 5 
[xApp]: SUBSCRIPTION RESPONSE received
Pending event size before remove = 1 
[xApp]: Successfully SUBSCRIBED to ran function = 147 
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 7
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 7
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
Remove handle number = 1 
E42 RIC_SUBSCRIPTION_DELETE_REQUEST  sdr->ric_id.ran_func_id 147  sdr->ric_id.ric_req_id 1 
[xApp]: E42 SUBSCRIPTION-DELETE sent 
adding event fd = 8 ev-> 7 
Received RIC Indication: 
---Metric: DRB.RlcSduTransmittedVolumeDL: Value: 6
[xApp]: E42 SUBSCRIPTION DELETE RESPONSE received
Pending event size before remove = 1 
[xApp]: Successfully received SUBSCRIPTION-DELETE-RESPONSE 
Closing the agent socket: Socket operation on non-socket 
[xApp]: Sucessfully stopped 
Test xApp run SUCCESSFULLY
```
