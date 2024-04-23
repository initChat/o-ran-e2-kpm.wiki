**Description**: basic installation and run on USRP <br />
**Tutorial**: 
- basic installation: https://docs.srsran.com/projects/project/en/latest/user_manuals/source/installation.html <br />

#### Table of Contents

<!-- toc -->

- [Installation](#installation)
    + [change gcc and g++ version to 10](#change-gcc-and-g-version-to-10)
    + [Install ccache (for fast re-compilation)](#install-ccache-for-fast-re-compilation)
    + [1. Open5GS (from source)](#1-open5gs-from-source)
      - [Getting MongoDB](#getting-mongodb)
      - [Set up TUN device (not persist after reboot)](#set-up-tun-device-not-persist-after-reboot)
      - [Building Open5GS](#building-open5gs)
      - [Building the WebUI of Open5GS](#building-the-webui-of-open5gs)
      - [Re-install with updated source code](#re-install-with-updated-source-code)
    + [2. USRP](#2-usrp)
    + [2.1 UHD driver](#21-uhd-driver)
      - [install UHD](#install-uhd)
      - [Download the UHD FPGA images](#download-the-uhd-fpga-images)
      - [Install gnu radio (already done)](#install-gnu-radio-already-done)
      - [Configure USB](#configure-usb)
      - [Connect the USRP](#connect-the-usrp)
      - [Thread priority scheduling](#thread-priority-scheduling)
    + [3. srsRAN_Project](#3-srsran_project)
      - [PHY testvectors](#phy-testvectors)
- [Configuration](#configuration)
  * [1. Open5GS config file](#1-open5gs-config-file)
  * [add subscriber on Open5GS WebUI](#add-subscriber-on-open5gs-webui)
  * [2. gNB](#2-gnb)
- [Running the network](#running-the-network)
    + [0. run performance mode](#0-run-performance-mode)
    + [1. run open5gs](#1-run-open5gs)
      - [Kill old process](#kill-old-process)
      - [Set up TUN device (not persist after reboot)](#set-up-tun-device-not-persist-after-reboot-1)
      - [run open5gs](#run-open5gs)
      - [result](#result)
    + [(optional) Open5GS WebUI](#optional-open5gs-webui)
    + [2. Run gnb](#2-run-gnb)

<!-- tocstop -->

# Installation
### change gcc and g++ version to 10
follow this link: https://linuxconfig.org/how-to-switch-between-multiple-gcc-and-g-compiler-versions-on-ubuntu-22-04-lts-jammy-jellyfish

Install GCC and G++ compiler
```
sudo apt update
sudo apt install build-essential
sudo apt -y install gcc-10 g++-10
```
Update alternative, then compile the version 10, and check if the version selected correctly
```
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 10
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 10
sudo update-alternatives --config gcc
sudo update-alternatives --config g++
```
and check gcc and g++ version
```
gcc --version
gcc (Ubuntu 10.5.0-1ubuntu1~22.04) 10.5.0

g++ --version
g++ (Ubuntu 10.5.0-1ubuntu1~22.04) 10.5.0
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
and test successful of ccache
```
>> which g++ gcc
/usr/lib/ccache/gcc
/usr/lib/ccache/g++
```

### 1. Open5GS (from source)
following
- https://open5gs.org/open5gs/docs/guide/01-quickstart/
- https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/
- https://open5gs.org/open5gs/docs/platform/01-debian-ubuntu/

#### Getting MongoDB
```
>> sudo apt update
>> sudo apt install gnupg
>> curl -fsSL https://pgp.mongodb.com/server-6.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-6.0.gpg --dearmor
```
create source list of mongoDB
```
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-6.0.gpg] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/6.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-6.0.list
```
install mongoDB package
```
sudo apt update
sudo apt install mongodb-org

# to start mongodb service
sudo systemctl start mongodb

# ensure it automatically start when on system boot
sudo systemctl enable mongodb
```

#### Set up TUN device (not persist after reboot)
create TUN device with the interface name `ogstun`
```
sudo ip tuntap add name ogstun mode tun
sudo ip addr add 10.45.0.1/16 dev ogstun
sudo ip addr add 2001:db8:cafe::1/48 dev ogstun
sudo ip link set ogstun up
```

#### Building Open5GS
install dependencies
```
sudo apt install python3-pip python3-setuptools python3-wheel ninja-build build-essential flex bison git cmake libsctp-dev libgnutls28-dev libgcrypt-dev libssl-dev libidn11-dev libmongoc-dev libbson-dev libyaml-dev libnghttp2-dev libmicrohttpd-dev libcurl4-gnutls-dev libnghttp2-dev libtins-dev libtalloc-dev meson
```
git clone
```
git clone https://github.com/open5gs/open5gs
```
compile with meson
```
cd open5gs
meson build --prefix=`pwd`/install
ninja -C build
```
check if the compilation is correct
```
./build/tests/attach/attach ## EPC Only
./build/tests/registration/registration ## 5G Core Only
```
run all test programs
```
cd build
meson test -v
```
can see result of `ninja -C build test` with wireshark, select interface to `s1ap || gtpv2 || pfcp || diameter || gtp || ngap || http2.data.data || http2.headers.`. See sample results of wireshark on https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/

perform installation process
```
cd build
ninja install
cd ../
```

#### Building the WebUI of Open5GS
```
# Download and import the Nodesource GPG key
sudo apt update
>> sudo apt install -y ca-certificates curl gnupg
>> sudo mkdir -p /etc/apt/keyrings
>> curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg

# Create deb repository
>> NODE_MAJOR=20
>> echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list

# Run Update and Install
>> sudo apt update
>> sudo apt install nodejs -y
```
install dependencies of run WebUI
```
cd webui
npm ci
```
run WebUI as an npm script
```
npm run dev
```
Server listening
**@1mm - haven't done this yet!!!**

for adding the route for the UE to have WAN connectivity following: https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/
**@1mm - already did, add info!!!**

#### Re-install with updated source code
```
cd open5gs
git pull ## Update the Open5GS source
```
```
meson subprojects update ## Update all subprojects
Updating libtins...
  -> Not used.
Updating usrsctp...
  -> Not used.
Updating freeDiameter...
  -> 20196a2 (HEAD -> r1.5.0, origin/r1.5.0) fix extensions/rt_default/meson.build [Sukchan Lee]
Updating prometheus-client-c...
  -> a58ba25 (HEAD -> open5gs, origin/open5gs) Merge pull request #2 from osmith42/open5gs [Sukchan Lee]
```
to compile with meson
```
ninja -C build
```
check whether the compilation is correct
```
cd build
meson test -v
```
if test turn `ok:4, failed: 9`, see the **troubleshooting section** <br />
then install open5GS without making any configuration file changes
```
ninja install
```
install open5GS and initialize configuration files
```
rm -Rf ../install
ninja install
```








### 2. USRP
### 2.1 UHD driver
following this page: https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux

#### install UHD 
- update the system with `sudo apt update` and install dependencies
```
sudo apt-get -y install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool fort77 g++ gir1.2-gtk-3.0 git gobject-introspection gpsd gpsd-clients inetutils-tools libasound2-dev libboost-all-dev libcomedi-dev libcppunit-dev libfftw3-bin libfftw3-dev libfftw3-doc libfontconfig1-dev libgmp-dev libgps-dev libgsl-dev liblog4cpp5-dev libncurses5 libncurses5-dev libpulse-dev libqt5opengl5-dev libqwt-qt5-dev libsdl1.2-dev libtool libudev-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev libxi-dev libxrender-dev libzmq3-dev libzmq5 ncurses-bin python3-cheetah python3-click python3-click-plugins python3-click-threading python3-dev python3-docutils python3-gi python3-gi-cairo python3-gps python3-lxml python3-mako python3-numpy python3-opengl python3-pyqt5 python3-requests python3-scipy python3-setuptools python3-six python3-sphinx python3-yaml python3-zmq python3-ruamel.yaml swig wget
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
cd /usr/local/lib/uhd/examples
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
</details>

#### Thread priority scheduling
[ ] add info here (from: https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux)

### 3. srsRAN_Project
from this link: https://docs.srsran.com/projects/project/en/latest/user_manuals/source/installation.html

install dependencies
```
sudo apt-get install cmake make gcc g++ pkg-config libfftw3-dev libmbedtls-dev libsctp-dev libyaml-cpp-dev libgtest-dev
```
install srsRAN_Project
```
git clone https://github.com/srsRAN/srsRAN_Project.git

cd srsRAN_Project
mkdir build
cd build
cmake ../
make -j $(nproc)
make test -j $(nproc)
sudo make install
```

#### PHY testvectors
- download PHYTester from: https://github.com/srsran/srsRAN_Project/releases
- copy and paste the file into srsRAN_Project folder, and extract file there
- enable PHY Testvector in `CMakeLists.txt`
```
option(USE_PHY_TESTVECTORS   "Enable testvector PHY tests"              ON)
```
- then rebuild the srsRAN_Project


# Configuration
## 1. Open5GS config file 
as we will run `open5gs/build/configs/sample.yaml`, we will config here.
- change `*open5gs* (amf) -> ngap: ip address` to match `*gnb* (amf): addr`, which in this case is **`127.0.1.100`**
- add `tac: 7` 
we will use `plmn_id: 00101` as it will allow roaming, and make the UE be able to connect to internet (the default `99970` will result in ip addres `192.168.x.x` which is a private ip address)
- change `plmn_id -> mcc: 001, mnc: 01` at `(test) and (amf) -> guami, tai, plmn_support`

**open5gs - sample.yaml** 
```
test:
  serving:
    - plmn_id:
        mcc: 001
        mnc: 01

amf:
  sbi:
    server:
      - address: 127.0.0.5
        port: 7777
    client:
      scp:
        - uri: http://127.0.0.200:7777
  ngap:
    server:
      # - address: 127.0.0.5
      - address: 127.0.1.100    
  metrics:
    server:
      - address: 127.0.0.5
        port: 9090
  guami:
    - plmn_id:
        mcc: 001
        mnc: 01
      amf_id:
        region: 2
        set: 1
  tai:
    - plmn_id:
        mcc: 001
        mnc: 01
      tac: 7
  plmn_support:
    - plmn_id:
        mcc: 001
        mnc: 01
      s_nssai:
        - sst: 1
  security:
    integrity_order : [ NIA2, NIA1, NIA0 ]
    ciphering_order : [ NEA0, NEA1, NEA2 ]
  network_name:
    full: Open5GS
  amf_name: open5gs-amf0
  time:
    t3512:
      value: 540     # 9 mintues * 60 = 540 seconds
```
## add subscriber on Open5GS WebUI
open and run open5gs webui
```
cd open5gs/webui
npm run dev
```
enter website `localhost:9999`
```
Username: admin
Password: 1423
```
- need IMSI, Subscriber Key (K), Operator Key (OPc)
- APN: srsapn, Type: IPV4 (IPv4 only! not IPv4v6)

<details>
  <summary> example of config </summary>
![Screenshot from 2024-04-18 10-46-23](https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/4579c23d-4378-4e4d-8d33-58dba52935dd)
</details>

## 2. gNB 
we will config `srsRAN_Project/build/apps/gnb` 
- match the `amf: addr` with open5GS, and make `amf: bind_addr` to match the subnet of amf addr
- `cell cfg` in `plmn`
```
amf:
  addr: 127.0.1.100                                                 # The address or hostname of the AMF.
  bind_addr: 127.0.0.1                                            # A local IP that the gNB binds to for>

ru_sdr:
  device_driver: uhd                                              # The RF driver name.
  device_args: type=b200,num_recv_frames=64,num_send_frames=64    # Optionally pass arguments to the selected RF driver.
  # clock:                # Specify the clock source used by the RF
  # sync:               # Specify the sync source used by the RF
  srate: 23.04                                                    # RF sample rate might need to be adjusted according to selected bandwidth.
  otw_format: sc12  
  tx_gain: 80                                                     # Transmit gain of the RF might need to adjusted to the given situation.
  rx_gain: 40                                                     # Receive gain of the RF might need to adjusted to the given situation.

cell_cfg:
  dl_arfcn: 627340                                                # ARFCN of the downlink carrier (center frequency).
  band: 78                                                        # The NR band.
  channel_bandwidth_MHz: 20                                       # Bandwith in MHz. Number of PRBs will be automatically derived.
  common_scs: 30                                                  # Subcarrier spacing in kHz used for data.
  plmn: "00101"                                                   # PLMN broadcasted by the gNB.
  tac: 7                                                          # Tracking area code (needs to match the core configuration).
  pci: 1                                                          # Physical cell ID.

log:
  filename: /tmp/gnb.log                                          # Path of the log file.
  all_level: warning                                                 # Logging level applied to all layers. 

pcap:
  mac_enable: false                                               # Set to true to enable MAC-layer PCAPs.
  mac_filename: /tmp/gnb_mac.pcap                                 # Path where the MAC PCAP is stored.
  ngap_enable: false                                              # Set to true to enable NGAP PCAPs.
  ngap_filename: /tmp/gnb_ngap.pcap                               # Path where the NGAP PCAP is stored.
```


# Running the network
in the following order
0. run performance mode
1. open5GS
2. gNB

### 0. run performance mode
from: https://docs.srsran.com/projects/project/en/latest/user_manuals/source/running.html
- The CPU governor of the PC should be set to performance mode to allow for maximum compute power and throughput. Config for Ubuntu
```
echo "performance" | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
```
- then config in the srsran script
```
>> cd o-ran-e2-kpm/srsRAN_Project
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
### 1. run open5gs
#### Kill old process
in case the device is busy
```
sudo pkill -9 open5gs*
```
#### Set up TUN device (not persist after reboot)
create TUN device with the interface name `ogstun`
```
sudo ip tuntap add name ogstun mode tun
sudo ip addr add 10.45.0.1/16 dev ogstun
sudo ip addr add 2001:db8:cafe::1/48 dev ogstun
sudo ip link set ogstun up
```
result should show as
```
>> ifconfig
br-4d4aa4c50059: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.19.1.1  netmask 255.255.255.0  broadcast 172.19.1.255
        ether 02:42:2f:28:51:6f  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

br-98a60bc60f67: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 10.53.1.1  netmask 255.255.255.0  broadcast 10.53.1.255
        ether 02:42:98:f6:11:c4  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:b9:d7:bd:60  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp0s31f6: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 38:f3:ab:48:87:a1  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 16  memory 0xae500000-ae520000  

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 289068  bytes 82786308 (82.7 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 289068  bytes 82786308 (82.7 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

ogstun: flags=4241<UP,POINTOPOINT,NOARP,MULTICAST>  mtu 1500
        inet 10.45.0.1  netmask 255.255.0.0  destination 10.45.0.1
        inet6 2001:db8:cafe::1  prefixlen 48  scopeid 0x0<global>
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 500  (UNSPEC)
        RX packets 892  bytes 25416 (25.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 982  bytes 33768 (33.7 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp9s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.221.42.126  netmask 255.255.248.0  broadcast 10.221.47.255
        inet6 fe80::41fe:86f6:3153:12c1  prefixlen 64  scopeid 0x20<link>
        ether c0:3c:59:6e:c0:b7  txqueuelen 1000  (Ethernet)
        RX packets 59048  bytes 42362156 (42.3 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 37758  bytes 11428278 (11.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

>> route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         10.221.40.1     0.0.0.0         UG    600    0        0 wlp9s0
10.45.0.0       10.53.1.2       255.255.0.0     UG    0      0        0 br-98a60bc60f67
10.45.0.0       0.0.0.0         255.255.0.0     U     0      0        0 ogstun
10.53.1.0       0.0.0.0         255.255.255.0   U     0      0        0 br-98a60bc60f67
10.221.40.0     0.0.0.0         255.255.248.0   U     600    0        0 wlp9s0
169.254.0.0     0.0.0.0         255.255.0.0     U     1000   0        0 ogstun
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
172.19.1.0      0.0.0.0         255.255.255.0   U     0      0        0 br-4d4aa4c50059
```
#### run open5gs
```
cd open5gs
./build/tests/app/5gc
```
#### result
you can see it run every service except seppd
<details>  
  <summary> successful open5gs </summary>

```
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:36.918: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:36.924: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:36.926: [sbi] INFO: nghttp2_server() [http://127.0.0.10]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:36.926: [app] INFO: NRF initialize...done (../src/nrf/app.c:31)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:36.974: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:36.977: [sbi] INFO: nghttp2_server() [http://127.0.0.200]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:36.977: [app] INFO: SCP initialize...done (../src/scp/app.c:31)
04/23 10:24:36.978: [nrf] INFO: [032002c2-0121-41ef-8d3c-99795c2f27e3] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:36.978: [sbi] INFO: [032002c2-0121-41ef-8d3c-99795c2f27e3] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:36.979: [nrf] INFO: [032095de-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979054+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [03209912-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979129+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [03209a0c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979154+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [03209b6a-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979187+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [03209ff2-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979304+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [sbi] INFO: [032095de-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979054+07:00 [duration:86400,validity:86399.999750,patch:43199.999875] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [nrf] INFO: [0320a0d8-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979326+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [0320a27c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979368+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [0320a3da-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979403+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [nrf] INFO: [0320a4fc-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979432+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:36.979: [sbi] INFO: [03209912-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979129+07:00 [duration:86400,validity:86399.999570,patch:43199.999785] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [03209a0c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979154+07:00 [duration:86400,validity:86399.999551,patch:43199.999775] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [03209b6a-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979187+07:00 [duration:86400,validity:86399.999571,patch:43199.999785] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [03209ff2-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979304+07:00 [duration:86400,validity:86399.999662,patch:43199.999831] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [0320a0d8-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979326+07:00 [duration:86400,validity:86399.999635,patch:43199.999817] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [0320a27c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979368+07:00 [duration:86400,validity:86399.999631,patch:43199.999815] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [0320a3da-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979403+07:00 [duration:86400,validity:86399.999621,patch:43199.999810] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:36.979: [sbi] INFO: [0320a4fc-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:36.979432+07:00 [duration:86400,validity:86399.999525,patch:43199.999762] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.029: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.051: [metrics] INFO: metrics_server() [http://127.0.0.7]:9090 (../lib/metrics/prometheus/context.c:299)
04/23 10:24:37.051: [pfcp] INFO: pfcp_server() [127.0.0.7]:8805 (../lib/pfcp/path.c:30)
04/23 10:24:37.051: [gtp] INFO: gtp_server() [127.0.0.7]:2152 (../lib/gtp/path.c:30)
04/23 10:24:37.051: [app] INFO: UPF initialize...done (../src/upf/app.c:31)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.083: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.107: [metrics] INFO: metrics_server() [http://127.0.0.4]:9090 (../lib/metrics/prometheus/context.c:299)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.131: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.134: [metrics] INFO: metrics_server() [http://127.0.0.5]:9090 (../lib/metrics/prometheus/context.c:299)
04/23 10:24:37.134: [sbi] INFO: NF Service [namf-comm] (../lib/sbi/context.c:1841)
04/23 10:24:37.136: [sbi] INFO: nghttp2_server() [http://127.0.0.5]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.139: [gtp] INFO: gtp_server() [127.0.0.4]:2123 (../lib/gtp/path.c:30)
04/23 10:24:37.139: [gtp] INFO: gtp_server() [127.0.0.4]:2152 (../lib/gtp/path.c:30)
04/23 10:24:37.139: [pfcp] INFO: pfcp_server() [127.0.0.4]:8805 (../lib/pfcp/path.c:30)
04/23 10:24:37.139: [pfcp] INFO: ogs_pfcp_connect() [127.0.0.7]:8805 (../lib/pfcp/path.c:61)
04/23 10:24:37.139: [pfcp] INFO: ogs_pfcp_connect() [127.0.0.4]:8805 (../lib/pfcp/path.c:61)
04/23 10:24:37.139: [upf] INFO: PFCP associated [127.0.0.4]:8805 (../src/upf/pfcp-sm.c:184)
04/23 10:24:37.139: [sbi] INFO: NF Service [nsmf-pdusession] (../lib/sbi/context.c:1841)
04/23 10:24:37.140: [sbi] INFO: nghttp2_server() [http://127.0.0.4]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.140: [app] INFO: SMF initialize...done (../src/smf/app.c:31)
04/23 10:24:37.140: [smf] INFO: PFCP associated [127.0.0.7]:8805 (../src/smf/pfcp-sm.c:203)
04/23 10:24:37.140: [amf] INFO: ngap_server() [127.0.1.100]:38412 (../src/amf/ngap-sctp.c:61)
04/23 10:24:37.140: [nrf] INFO: [03339990-0121-41ef-8519-61a98e953d5c] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.140: [sctp] INFO: AMF initialize...done (../src/amf/app.c:33)
04/23 10:24:37.141: [sbi] INFO: (NRF-notify) NF registered [03339990-0121-41ef-8519-61a98e953d5c:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.141: [sbi] INFO: [SMF] (NRF-notify) NF Profile updated [03339990-0121-41ef-8519-61a98e953d5c:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.141: [sbi] INFO: [03339990-0121-41ef-8519-61a98e953d5c] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.141: [nrf] INFO: [03381858-0121-41ef-a12d-3729b7099375] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.141: [sbi] INFO: (NRF-notify) NF registered [03381858-0121-41ef-a12d-3729b7099375:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.141: [sbi] INFO: [AMF] (NRF-notify) NF Profile updated [03381858-0121-41ef-a12d-3729b7099375:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.141: [nrf] INFO: [03396f32-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141898+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.141: [nrf] INFO: [03397220-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141972+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.141: [nrf] INFO: [03397324-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141996+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [sbi] INFO: [03381858-0121-41ef-a12d-3729b7099375] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.142: [nrf] INFO: [03397626-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142074+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [0339770c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142096+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [sbi] INFO: [03396f32-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141898+07:00 [duration:86400,validity:86399.999658,patch:43199.999829] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.142: [nrf] INFO: [0339865c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142489+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [03398882-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142544+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [0339895e-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142565+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [sbi] INFO: [03397220-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141972+07:00 [duration:86400,validity:86399.999353,patch:43199.999676] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.142: [nrf] INFO: [03398c4c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142641+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [03398d28-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142662+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [033990ca-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142755+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [nrf] INFO: [03399426-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142841+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.142: [sbi] INFO: [03397324-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.141996+07:00 [duration:86400,validity:86399.999090,patch:43199.999545] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.142: [sbi] INFO: [0339865c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142489+07:00 [duration:86400,validity:86399.999519,patch:43199.999759] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [03397626-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142074+07:00 [duration:86400,validity:86399.998920,patch:43199.999460] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [03398882-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142544+07:00 [duration:86400,validity:86399.999331,patch:43199.999665] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [0339770c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142096+07:00 [duration:86400,validity:86399.998785,patch:43199.999392] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [0339895e-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142565+07:00 [duration:86400,validity:86399.999204,patch:43199.999602] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [03398c4c-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142641+07:00 [duration:86400,validity:86399.999235,patch:43199.999617] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [03398d28-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142662+07:00 [duration:86400,validity:86399.999157,patch:43199.999578] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [033990ca-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142755+07:00 [duration:86400,validity:86399.999239,patch:43199.999619] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.143: [sbi] INFO: [03399426-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.142841+07:00 [duration:86400,validity:86399.999267,patch:43199.999633] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.176: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.177: [sbi] INFO: NF Service [nausf-auth] (../lib/sbi/context.c:1841)
04/23 10:24:37.177: [sbi] INFO: nghttp2_server() [http://127.0.0.11]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.177: [app] INFO: AUSF initialize...done (../src/ausf/app.c:31)
04/23 10:24:37.178: [nrf] INFO: [033ed3e6-0121-41ef-8e15-7727a445a9c2] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.178: [sbi] INFO: (NRF-notify) NF registered [033ed3e6-0121-41ef-8e15-7727a445a9c2:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.178: [sbi] INFO: [AUSF] (NRF-notify) NF Profile updated [033ed3e6-0121-41ef-8e15-7727a445a9c2:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.178: [sbi] INFO: [033ed3e6-0121-41ef-8e15-7727a445a9c2] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.178: [sbi] INFO: (NRF-notify) NF registered [033ed3e6-0121-41ef-8e15-7727a445a9c2:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.178: [sbi] INFO: [AUSF] (NRF-notify) NF Profile updated [033ed3e6-0121-41ef-8e15-7727a445a9c2:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.178: [nrf] INFO: [033f1068-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.178795+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.178: [nrf] INFO: [033f14c8-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.178904+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.179: [sbi] INFO: [033f1068-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.178795+07:00 [duration:86400,validity:86399.999699,patch:43199.999849] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.179: [sbi] INFO: [033f14c8-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.178904+07:00 [duration:86400,validity:86399.999792,patch:43199.999896] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.226: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.228: [sbi] INFO: NF Service [nudm-ueau] (../lib/sbi/context.c:1841)
04/23 10:24:37.228: [sbi] INFO: NF Service [nudm-uecm] (../lib/sbi/context.c:1841)
04/23 10:24:37.228: [sbi] INFO: NF Service [nudm-sdm] (../lib/sbi/context.c:1841)
04/23 10:24:37.228: [sbi] INFO: nghttp2_server() [http://127.0.0.12]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.228: [app] INFO: UDM initialize...done (../src/udm/app.c:31)
04/23 10:24:37.228: [nrf] INFO: [03467f7e-0121-41ef-8c30-6f105c14bd93] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.229: [sbi] INFO: (NRF-notify) NF registered [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] INFO: (NRF-notify) NF registered [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] INFO: (NRF-notify) NF registered [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] WARNING: [UDM] (NRF-notify) NF has already been added [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1032)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.12:80] (../lib/sbi/context.c:2210)
04/23 10:24:37.229: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.12:7777] (../lib/sbi/context.c:1946)
04/23 10:24:37.229: [sbi] INFO: [03467f7e-0121-41ef-8c30-6f105c14bd93] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.229: [sbi] INFO: (NRF-notify) NF registered [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] WARNING: [UDM] (NRF-notify) NF has already been added [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1032)
04/23 10:24:37.229: [sbi] INFO: [UDM] (NRF-notify) NF Profile updated [03467f7e-0121-41ef-8c30-6f105c14bd93:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.229: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.12:80] (../lib/sbi/context.c:2210)
04/23 10:24:37.229: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.12:7777] (../lib/sbi/context.c:1946)
04/23 10:24:37.230: [nrf] INFO: [0346e234-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.230040+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.230: [nrf] INFO: [0346e662-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.230145+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.230: [sbi] INFO: [0346e234-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.230040+07:00 [duration:86400,validity:86399.999767,patch:43199.999883] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.230: [sbi] INFO: [0346e662-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.230145+07:00 [duration:86400,validity:86399.999805,patch:43199.999902] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.280: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.281: [metrics] INFO: metrics_server() [http://127.0.0.13]:9090 (../lib/metrics/prometheus/context.c:299)
04/23 10:24:37.283: [dbi] INFO: MongoDB URI: 'mongodb://localhost/open5gs' (../lib/dbi/ogs-mongoc.c:130)
04/23 10:24:37.283: [sbi] INFO: NF Service [npcf-am-policy-control] (../lib/sbi/context.c:1841)
04/23 10:24:37.283: [sbi] INFO: NF Service [npcf-smpolicycontrol] (../lib/sbi/context.c:1841)
04/23 10:24:37.283: [sbi] INFO: NF Service [npcf-policyauthorization] (../lib/sbi/context.c:1841)
04/23 10:24:37.283: [sbi] INFO: nghttp2_server() [http://127.0.0.13]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.283: [app] INFO: PCF initialize...done (../src/pcf/app.c:31)
04/23 10:24:37.284: [nrf] INFO: [034ec5e4-0121-41ef-8935-1d512b741043] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.284: [sbi] INFO: (NRF-notify) NF registered [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.284: [sbi] INFO: [PCF] (NRF-notify) NF Profile updated [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.284: [sbi] INFO: [034ec5e4-0121-41ef-8935-1d512b741043] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.285: [sbi] INFO: (NRF-notify) NF registered [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.285: [sbi] INFO: [PCF] (NRF-notify) NF Profile updated [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.285: [sbi] INFO: (NRF-notify) NF registered [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.285: [sbi] INFO: [PCF] (NRF-notify) NF Profile updated [034ec5e4-0121-41ef-8935-1d512b741043:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.285: [nrf] INFO: [034f5306-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285364+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.285: [nrf] INFO: [034f5af4-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285562+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.285: [nrf] INFO: [034f5d10-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285612+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.285: [sbi] INFO: [034f5306-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285364+07:00 [duration:86400,validity:86399.999621,patch:43199.999810] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.285: [sbi] INFO: [034f5af4-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285562+07:00 [duration:86400,validity:86399.999769,patch:43199.999884] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:37.285: [sbi] INFO: [034f5d10-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.285612+07:00 [duration:86400,validity:86399.999706,patch:43199.999853] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.327: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.328: [sbi] INFO: NF Service [nnssf-nsselection] (../lib/sbi/context.c:1841)
04/23 10:24:37.328: [sbi] INFO: nghttp2_server() [http://127.0.0.14]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.328: [app] INFO: NSSF initialize...done (../src/nssf/app.c:31)
04/23 10:24:37.329: [nrf] INFO: [0355e2f2-0121-41ef-8741-7f1cb48d82ea] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.329: [sbi] INFO: (NRF-notify) NF registered [0355e2f2-0121-41ef-8741-7f1cb48d82ea:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.329: [sbi] INFO: [NSSF] (NRF-notify) NF Profile updated [0355e2f2-0121-41ef-8741-7f1cb48d82ea:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.329: [sbi] INFO: (NRF-notify) NF registered [0355e2f2-0121-41ef-8741-7f1cb48d82ea:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.329: [sbi] INFO: [NSSF] (NRF-notify) NF Profile updated [0355e2f2-0121-41ef-8741-7f1cb48d82ea:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.329: [sbi] INFO: [0355e2f2-0121-41ef-8741-7f1cb48d82ea] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.329: [nrf] INFO: [03561fe2-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.329925+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.330: [sbi] INFO: [03561fe2-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.329925+07:00 [duration:86400,validity:86399.999862,patch:43199.999931] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.377: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.378: [sbi] INFO: NF Service [nbsf-management] (../lib/sbi/context.c:1841)
04/23 10:24:37.378: [sbi] INFO: nghttp2_server() [http://127.0.0.15]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.378: [app] INFO: BSF initialize...done (../src/bsf/app.c:31)
04/23 10:24:37.379: [nrf] INFO: [035d8b2e-0121-41ef-9091-778896aace4f] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.379: [sbi] INFO: (NRF-notify) NF registered [035d8b2e-0121-41ef-9091-778896aace4f:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.379: [sbi] INFO: [BSF] (NRF-notify) NF Profile updated [035d8b2e-0121-41ef-9091-778896aace4f:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.379: [sbi] INFO: [035d8b2e-0121-41ef-9091-778896aace4f] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.379: [sbi] INFO: (NRF-notify) NF registered [035d8b2e-0121-41ef-9091-778896aace4f:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.380: [sbi] INFO: [BSF] (NRF-notify) NF Profile updated [035d8b2e-0121-41ef-9091-778896aace4f:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.380: [nrf] INFO: [035dcc74-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.380217+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.380: [sbi] INFO: [035dcc74-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.380217+07:00 [duration:86400,validity:86399.999798,patch:43199.999899] (../lib/sbi/nnrf-handler.c:813)
Open5GS daemon v2.7.0-144-gf960047

04/23 10:24:37.431: [app] INFO: Configuration: '/home/chatchamon/workarea/o-ran-e2-kpm/open5gs/build/configs/sample.yaml' (../lib/app/ogs-init.c:130)
04/23 10:24:37.433: [dbi] INFO: MongoDB URI: 'mongodb://localhost/open5gs' (../lib/dbi/ogs-mongoc.c:130)
04/23 10:24:37.433: [sbi] INFO: NF Service [nudr-dr] (../lib/sbi/context.c:1841)
04/23 10:24:37.433: [sbi] INFO: nghttp2_server() [http://127.0.0.20]:7777 (../lib/sbi/nghttp2-server.c:414)
04/23 10:24:37.433: [app] INFO: UDR initialize...done (../src/udr/app.c:31)
04/23 10:24:37.434: [nrf] INFO: [0365c884-0121-41ef-81b2-5babebbba0cd] NF registered [Heartbeat:10s] (../src/nrf/nf-sm.c:192)
04/23 10:24:37.434: [sbi] INFO: (NRF-notify) NF registered [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.434: [sbi] INFO: [UDR] (NRF-notify) NF Profile updated [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.434: [sbi] INFO: [0365c884-0121-41ef-81b2-5babebbba0cd] NF registered [Heartbeat:10s] (../lib/sbi/nf-sm.c:221)
04/23 10:24:37.434: [sbi] INFO: (NRF-notify) NF registered [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.434: [sbi] INFO: [UDR] (NRF-notify) NF Profile updated [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.434: [sbi] INFO: (NRF-notify) NF registered [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1029)
04/23 10:24:37.434: [sbi] INFO: [UDR] (NRF-notify) NF Profile updated [0365c884-0121-41ef-81b2-5babebbba0cd:1] (../lib/sbi/nnrf-handler.c:1043)
04/23 10:24:37.435: [nrf] INFO: [03662c70-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.435109+07:00 [validity_duration:86400] (../src/nrf/nnrf-handler.c:446)
04/23 10:24:37.435: [sbi] INFO: [03662c70-0121-41ef-91b0-adeec3e0c15c] Subscription created until 2024-04-24T10:24:37.435109+07:00 [duration:86400,validity:86399.999758,patch:43199.999879] (../lib/sbi/nnrf-handler.c:813)
04/23 10:24:38.688: [app] INFO: Signal-NUM[28] received (Window changed) (../src/main.c:63)
```
</details>


### (optional) Open5GS WebUI
```
cd open5gs/webui
npm run dev
```
enter the website `localhost:9999`


### 2. Run gnb
```
cd srsRAN_Project/build/app/gnb
sudo ./gnb -c <config>
```
result
```
sudo ./gnb -c gnb_rftest_b200_tdd_n78_20mhz.yml 

The PRACH detector will not meet the performance requirements with the configuration {Format B4, ZCZ 0, SCS 30kHz, Rx ports 1}.
Lower PHY in quad executor mode.

--== srsRAN gNB (commit 2f90c8b60) ==--

Connecting to AMF on 127.0.1.100:38412
Available radio types: uhd.
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
[INFO] [LOGGING] Fastpath logging disabled at runtime.
Making USRP object with args 'type=b200,num_recv_frames=64,num_send_frames=64'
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
[INFO] [MULTI_USRP] Setting master clock rate selection to 'manual'.
[INFO] [B200] Asking for clock rate 23.040000 MHz... 
[INFO] [B200] Actually got clock rate 23.040000 MHz.
Cell pci=1, bw=20 MHz, dl_arfcn=627340 (n78), dl_freq=3410.1 MHz, dl_ssb_arfcn=626976, ul_freq=3410.1 MHz

==== gNodeB started ===
Type <t> to view trace
```
sample result (break fast)
```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4603 |  13   1   11    192    1    0   0%      0 |  32.2   28   4.4k    1    0   0%      0   0us   29
   1 4603 |  12   1   20   2.7k    6    0   0%      0 |  31.7   28    26k    6    0   0%      0   0us   26
   1 4603 |  12   1   21   1.9k    4    0   0%      0 |  33.1   28    17k    4    0   0%      0   0us   29
   1 4603 |  11   1   21    976    2    0   0%      0 |  32.3   28   8.7k    2    0   0%      0   0us   29
   1 4603 |  10   1   20    432    1    0   0%      0 |  31.4   28   4.4k    1    0   0%      0   0us   29
   1 4603 |  13   1    0      0    0    0   0%      0 |   n/a    0      0    0    0   0%      0   0us   29
   1 4603 |  13   1    0      0    0    0   0%      0 |   n/a    0      0    0    0   0%      0   0us   29
   1 4603 |  11   1    0      0    0    0   0%      0 |   n/a    0      0    0    0   0%      0   0us   29
   1 4603 |  11   1   19    800    2    0   0%      0 |  31.1   28    11k    5    0   0%      0   0us   38
   1 4603 |  12   1   21   2.9k    6    0   0%      0 |  31.6   28    26k    6    0   0%      0   0us   29
   1 4603 |  10   1   20   1.8k    4    0   0%      0 |  31.3   28    17k    4    0   0%      0   0us   29
```