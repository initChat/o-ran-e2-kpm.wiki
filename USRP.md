**Description**: run srsRAN_Project for 5G using USRP B210 <br />
**Tutorial**: 
- basic installation: https://docs.srsran.com/projects/project/en/latest/user_manuals/source/installation.html <br />
- foundaiton of config gNB and open5gs: https://docs.srsran.com/projects/project/en/latest/tutorials/source/cotsUE/source/index.html
- open5gs enable system: https://open5gs.org/open5gs/docs/guide/01-quickstart/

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
      - [(!important) Adding a route for the UE to be able to connect to internet from open5gs](#important-adding-a-route-for-the-ue-to-be-able-to-connect-to-internet-from-open5gs)
    + [2. USRP](#2-usrp)
    + [2.1 UHD driver](#21-uhd-driver)
      - [install UHD](#install-uhd)
      - [Download the UHD FPGA images](#download-the-uhd-fpga-images)
      - [Install gnu radio (already done)](#install-gnu-radio-already-done)
      - [Configure USB](#configure-usb)
      - [Connect the USRP](#connect-the-usrp)
    + [3. srsRAN_Project](#3-srsran_project)
      - [PHY testvectors](#phy-testvectors)
    + [4. SIM card configuration](#4-sim-card-configuration)
- [Configuration](#configuration)
    + [1. ISIM and SUCI configuration](#1-isim-and-suci-configuration)
    + [2. Add subscriber](#2-add-subscriber)
    + [2.1 Add via WebUI Open5GS](#21-add-via-webui-open5gs)
    + [2.2 Add to MongodB database](#22-add-to-mongodb-database)
    + [3. Config Open5GS](#3-config-open5gs)
    + [4. Config gNB](#4-config-gnb)
- [Run system](#run-system)
    + [1. Start new network](#1-start-new-network)
    + [2. Connect laptop to the new network](#2-connect-laptop-to-the-new-network)
    + [3. Start open5GS](#3-start-open5gs)
    + [4. Start gNB](#4-start-gnb)
    + [5. Start and connect UE to the System](#5-start-and-connect-ue-to-the-system)
- [Result](#result)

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
in case `meson test -v` are not succesful \
from: https://open5gs.org/open5gs/docs/troubleshoot/02-now-in-github-issues/ \
make sure MongoDB server daemon is running.
- `find` if it follow any subscriber, then `drop`, and check with `find` which should show an empty list
```
>> mongosh
Current Mongosh Log ID: 6620bc6f0803e8e0fbc934dc
Connecting to:    mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.2.4
Using MongoDB:    6.0.14
Using Mongosh:    2.2.4

For mongosh info see: https://docs.mongodb.com/mongodb-shell/


To help improve our products, anonymous usage data is collected and sent to MongoDB periodically (https://www.mongodb.com/legal/privacy-policy).
You can opt-out by running the disableTelemetry() command.

------
   The server generated these startup warnings when booting
   2024-04-18T11:47:47.325+07:00: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine. See http://dochub.mongodb.org/core/prodnotes-filesystem
   2024-04-18T11:47:47.731+07:00: Access control is not enabled for the database. Read and write access to data and configuration is unrestricted
   2024-04-18T11:47:47.731+07:00: vm.max_map_count is too low
------

test> use open5gs
switched to db open5gs
open5gs> db.subscribers.find()
[
  {
    _id: ObjectId('6620858b38c7291c205c190b'),
    ambr: { downlink: { value: 1, unit: 3 }, uplink: { value: 1, unit: 3 } },
    schema_version: 1,
    msisdn: [],
    imeisv: [],
    mme_host: [],
    mme_realm: [],
    purge_flag: [],
    access_restriction_data: 32,
    subscriber_status: 0,
    operator_determined_barring: 0,
    network_access_mode: 0,
    subscribed_rau_tau_timer: 12,
    imsi: '999700000062713',
    security: {
      k: '96E5235D7BD18E48BEF1B85521383C4E',
      amf: '8000',
      op: null,
      opc: 'B1C0A05123C419D615B71EC0F8CE13AB'
    },
    slice: [
      {
        _id: ObjectId('6620858b38c7291c205c190c'),
        sst: 1,
        default_indicator: true,
        session: [
          {
            qos: {
              arp: {
                priority_level: 8,
                pre_emption_capability: 1,
                pre_emption_vulnerability: 1
              },
              index: 9
            },
            ambr: {
              downlink: { value: 1, unit: 3 },
              uplink: { value: 1, unit: 3 }
            },
            _id: ObjectId('6620858b38c7291c205c190d'),
            name: 'srsapn',
            type: 3,
            pcc_rule: []
          }
        ]
      }
    ],
    __v: 0
  }
]
open5gs> db.subscribers.drop()
true
open5gs> db.subscibers.find()

```
kill all processes, and `pkill` any `open5gs-*` that is showing, until nothing is on the screen
```
ps -ef | grep open5gs
sudo pkill -9 open5gs-*
```
and try `meson test -v` again. (can compared result with [testlog.txt](https://github.com/pchat-imm/o-ran-e2-kpm/files/15020709/testlog.txt))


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
#### (! important) Adding a route for the UE to be able to connect to internet from open5gs
following: https://open5gs.org/open5gs/docs/guide/02-building-open5gs-from-sources/ \
enable IP forwarding and add NAT rule (**important! or UE cannot connect internet**)
```
### Enable IPv4/IPv6 Forwarding
$ sudo sysctl -w net.ipv4.ip_forward=1
$ sudo sysctl -w net.ipv6.conf.all.forwarding=1

### Add NAT Rule
$ sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 ! -o ogstun -j MASQUERADE
$ sudo ip6tables -t nat -A POSTROUTING -s 2001:db8:cafe::/48 ! -o ogstun -j MASQUERADE
```
configure firewall, as some defualt Ubuntu enable firewall rules to block traffic
```
$ sudo ufw status
Status: active
$ sudo ufw disable
Firewall stopped and disabled on system startup
$ sudo ufw status
Status: inactive
```
optionally, may consider the setting below for security purpose (**important ! or else UE will lose connection quickly as too much traffic coming to the open5GS**)
```
### Prevent UE's from connecting to the host on which UPF is running
$ sudo iptables -I INPUT -s 10.45.0.0/16 -j DROP
$ sudo ip6tables -I INPUT -s 2001:db8:cafe::/48 -j DROP
```

### 2. USRP
### 2.1 UHD driver
following this page: https://kb.ettus.com/Building_and_Installing_the_USRP_Open-Source_Toolchain_(UHD_and_GNU_Radio)_on_Linux

#### install UHD 
update the system with `sudo apt update` and install dependencies
```
sudo apt-get -y install autoconf automake build-essential ccache cmake cpufrequtils doxygen ethtool fort77 g++ gir1.2-gtk-3.0 git gobject-introspection gpsd gpsd-clients inetutils-tools libasound2-dev libboost-all-dev libcomedi-dev libcppunit-dev libfftw3-bin libfftw3-dev libfftw3-doc libfontconfig1-dev libgmp-dev libgps-dev libgsl-dev liblog4cpp5-dev libncurses5 libncurses5-dev libpulse-dev libqt5opengl5-dev libqwt-qt5-dev libsdl1.2-dev libtool libudev-dev libusb-1.0-0 libusb-1.0-0-dev libusb-dev libxi-dev libxrender-dev libzmq3-dev libzmq5 ncurses-bin python3-cheetah python3-click python3-click-plugins python3-click-threading python3-dev python3-docutils python3-gi python3-gi-cairo python3-gps python3-lxml python3-mako python3-numpy python3-opengl python3-pyqt5 python3-requests python3-scipy python3-setuptools python3-six python3-sphinx python3-yaml python3-zmq python3-ruamel.yaml swig wget
```
build and install UHD from source code
```
git clone https://github.com/EttusResearch/uhd
cd uhd
```
select LTS version of UHD either 3.15 or 4.0 as recomended (https://docs.srsran.com/projects/project/en/latest/user_manuals/source/installation.html)
```
# check full tag version
git tag -l

# select version
git checkout v4.0.0.0
```
then create build folder within the repo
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
update the system's shared library cache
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

### 4. SIM card configuration
Download pySim :
```
git clone https://github.com/osmocom/pysim
cd pysim
sudo apt-get install --no-install-recommends \
    pcscd libpcsclite-dev \
    python3 \
    python3-setuptools \
    python3-pyscard \
    python3-pip
pip3 install -r requirements.txt
```
enter the pysim directory
```
cd pysim
```
check the current ISIM config
```
./pySim-read.py -p0
```
for adding subscriber via mongoDB, need to install `open5gs-dbctl`
```
curl https://raw.githubusercontent.com/open5gs/open5gs/main/misc/db/open5gs-dbctl > ./open5gs-dbctl
chmod +x ./open5gs-dbctl
./open5gs-dbctl help
```

# Configuration
### 1. ISIM and SUCI configuration
to roaming, we need to config `MCC, MNC, IMSI` to have `plmn_id:00101` or `plmn_id:90170`\
reconfig the isim
```
cd pysim

## check current sim config
./pySim-read.py -p0

## config new
./pySim-prog.py -p0 -s <ICCID> --mcc=<MCC> --mnc=<MNC> -a <ADM-KEY> --imsi=<IMSI> -k <KI> --opc=<OPC>
```
 this is what we changed, be careful, **after 3 wrong `ADM-KEY` attempts, the SIM will be blocked and cannot be rewritten again.**
```
./pySim-prog.py -p0 -s 8988211000000627136 --mcc=001 --mnc=01 -a 73947583 --imsi=001010000062713 -k 96E5235D7BD18E48BEF1B85521383C4E --opc=B1C0A05123C419D615B71EC0F8CE13AB

./pySim-prog.py -p0 -s 8988211000000627144 --mcc=901 --mnc=70 -a 76782966 --imsi=901700000062714 -k DF8CBC862DB172C13CF09C37D7077009 --opc=0357A1719313FE31EA8112131810C98F
```
result of config
```
./pySim-prog.py -p0 -s 8988211000000627144 --mcc=901 --mnc=70 -a 76782966 --imsi=901700000062714 -k DF8CBC862DB172C13CF09C37D7077009 --opc=0357A1719313FE31EA8112131810C98F
Warning: Ignoring XDG_SESSION_TYPE=wayland on Gnome. Use QT_QPA_PLATFORM=wayland to run on Wayland anyway.
Using reader PCSC[Alcor Micro AU9540 00 00]
Ready for Programming: Insert card now (or CTRL-C to cancel)
Autodetected card type: sysmoISIM-SJA2
Generated card parameters :
 > Name     : Magic
 > SMSP     : e1ffffffffffffffffffffffff0581005155f5ffffffffffff000000
 > ICCID    : 8988211000000627144
 > MCC/MNC  : 901/70
 > IMSI     : 901700000062714
 > Ki       : DF8CBC862DB172C13CF09C37D7077009
 > OPC      : 0357A1719313FE31EA8112131810C98F
 > ACC      : None
 > ADM1(hex): 3736373832393636
 > OPMODE   : None
Programming ...
Warning: Programming of the ICCID is not implemented for this type of card.
Programming successful: Remove card from reader
```
add script in `pysim/script/srsran.script` to deactivate service 124 and 125
- the script enter `pyshell`
- `verify_ADM`, if correct, returns nothing. If incorrect, **after 3 wrong attempts the SIM will be blocked and cannot be rewritten again.**
- then deactivate **UST service 124 and 125**
```
# script to be used with pySim-shell.py which is part of the Osmocom pysim package,
# found at https://osmocom.org/projects/pysim/wiki
set echo true

# this script will deactivate all 5G related services and files.  This can be used
# in case you do not wish to use any 5G services, or you do not wish to configure
# the 5G specific files on the USIM card.  The card will then behave like a 3G USIM
# without any 5G capability, using the default fall-back mechanisms specified by 3GPP.

# TODO: add your card-specific ADM pin at the end of the verify_adm line below
verify_adm 76782966
# Key Provisioning
select MF
select ADF.USIM 
select DF.5GS 
select EF.SUCI_Calc_Info 
update_binary_decoded '{ "prot_scheme_id_list": [ {"priority": 0, "identifier": 2, "key_index": 1}, {"priority": 1, "identifier": 1, "key_index": 2}, {"priority": 2, "identifier": 0, "key_index": 0}], "hnet_pubkey_list": [ {"hnet_pubkey_identifier": 27, "hnet_pubkey": "0272DA71976234CE833A6907425867B82E074D44EF907DFB4B3E21C1C2256EBCD1"}, {"hnet_pubkey_identifier": 30, "hnet_pubkey": "5A8D38864820197C3394B92613B20B91633CBD897119273BF8E4A6F4EEC0A650"}]}'


# Routing Indicator
select MF
select ADF.USIM 
select DF.5GS 
select EF.Routing_Indicator
update_binary 0071ffff

# Service Table
select MF
select ADF.USIM 
select EF.UST 
ust_service_deactivate 124
ust_service_deactivate 125
```
- run the above script to deactivate service 124 and 125
```
./pySim-shell.py -p0 --script ./scripts/srsran.script
```
- check that the services are no longer activate
```
./pySim-read.py -p0
```
### 2. Add subscriber
### 2.1 Add via WebUI Open5GS
```
## go to webui
cd webui

## run command
npm run dev
```
go to `localhost:9999` or `127.0.0.1:9999` to add subscriber
```
username: admin
password: 1423
```
information required include
```
## subscriber configuration
IMSI:    901700000062714
K:       DF8CBC862DB172C13CF09C37D7077009
AMF:     8000
OPc:     0357A1719313FE31EA8112131810C98F

## session configuration
DNN/APN: internet
Type:    IPv4
```
<ins>the key of this configuration is</ins>
1. IMSI after set PLMN to `90170...` or `00101...`
2. K and OPc need to be correct
3. APN need to match with UE config, or else UE cannot access internet
4. Type must be `IPv4` only.

### 2.2 Add to MongodB database 
using open5gs-dbtcl
```
./open5gs-dbctl add 901700000062714 DF8CBC862DB172C13CF09C37D7077009 0357A1719313FE31EA8112131810C98F
```
if you already add on `localhost:9999` which is open5gs/webui, result will show
```
MongoServerError: E11000 duplicate key error collection: open5gs.subscribers index: imsi_1 dup key: { imsi: "001010000062713" }s
```

### 3. Config Open5GS
The Open5GS 5G SA Core contains the following functions:
```
    NRF - NF Repository Function
    SCP - Service Communication Proxy
    SEPP - Security Edge Protection Proxy
    AMF - Access and Mobility Management Function
    SMF - Session Management Function
    UPF - User Plane Function
    AUSF - Authentication Server Function
    UDM - Unified Data Management
    UDR - Unified Data Repository
    PCF - Policy and Charging Function
    NSSF - Network Slice Selection Function
    BSF - Binding Support Function
```
The configuration is in `sample.yaml`. And the code `./build/test/apps/5gc` will run based on this config \
<ins>The main modification:</ins> 
1. plmn_id to match what we set in the SIM
```
test:
  serving:
    - plmn_id:
        mcc: 901
        mnc: 70
```
2. no sepp service
3. [optional] mme is for config 4G
4. in `amf` section \
4.1. make sure `ngap address` is matched with `amf address` in <ins>gnb_config</ins> \
4.2. make sure `PLMN` value is consistent across sections `guami`, `tai`, and `plamn_support` \
4.3 set `tac: 7` in `tai` 
5. in `upf` section, make sure `gtpu address` is matched with `amf address` in <ins>gnb_config</ins>
```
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
      - address: 127.0.0.2
  metrics:
    server:
      - address: 127.0.0.5
        port: 9090
  guami:
    - plmn_id:
        mcc: 901
        mnc: 70
      amf_id:
        region: 2
        set: 1
  tai:
    - plmn_id:
        mcc: 901
        mnc: 70
      tac: 7
  plmn_support:
    - plmn_id:
        mcc: 901
        mnc: 70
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

upf:
  pfcp:
    server:
      - address: 127.0.0.7
  gtpu:
    server:
      - address: 127.0.0.2 
  session:
    - subnet: 10.45.0.0/16
      gateway: 10.45.0.1
    - subnet: 2001:db8:cafe::/48
      gateway: 2001:db8:cafe::1
  metrics:
    server:
      - address: 127.0.0.7
        port: 9090
```

### 4. Config gNB
The configuration is in `/srsRAN_Project/build/apps/gnb`.
1. make sure `amf adress` is match with `open5gs/amf/npgap address` and `open5gs/upf/gtpu address`
2. `amf bind_addr` is in the same network with `amf_address`
3. include `cu_cp/ inactivity time` to make UE has enough time to properly config to connect to the network
4. `ru_sdr` dont include `clock` and `sync` as we don't have external clock
5. in `cell_cfg` \
5.1 set `dl_arfcn: 627340` <br /> 
5.2 set `band: 78` <br />
5.3 make sure `plmn` match with SIM config <br /> 
5.4 `tac: 7` 
```
amf:
  addr: 127.0.0.2                                               # The address or hostname of the AMF.
  bind_addr: 127.0.0.1                                            # A local IP that the gNB binds to for traffic from the AMF.

cu_cp:
  inactivity_timer: 7200                                        # allow UE to have enough time to properly config to connect to the internet

ru_sdr:
  device_driver: uhd                                            # The RF driver name.
  device_args: type=b200,num_recv_frames=64,num_send_frames=64  # Optionally pass arguments to the selected RF driver.
  # clock: internal                                             # Specify the clock source used by the RF.
  # sync: internal                                              # Specify the sync source used by the RF.
  srate: 23.04                                                  # RF sample rate might need to be adjusted according to selected bandwidth.
  otw_format: sc12
  tx_gain: 89                                                  # Transmit gain of the RF might need to adjusted to the given situation.
  rx_gain: 60                                                   # Receive gain of the RF might need to adjusted to the given situation.

cell_cfg:
  dl_arfcn: 627340                                                # ARFCN of the downlink carrier (center frequency).
  band: 78                                                        # The NR band.
  channel_bandwidth_MHz: 20                                       # Bandwith in MHz. Number of PRBs will be automatically derived.
  common_scs: 30                                                  # Subcarrier spacing in kHz used for data.
  plmn: "90170"                                                   # PLMN broadcasted by the gNB.
  tac: 7                                                          # Tracking area code (needs to match the core configuration).
  pci: 1                                                          # Physical cell ID.

log:
  filename: /tmp/gnb.log                                          # Path of the log file.
  all_level: debug                                             # Logging level applied to all layers.

pcap:
  mac_enable: true                                               # Set to true to enable MAC-layer PCAPs.
  mac_filename: /tmp/gnb_mac.pcap                                 # Path where the MAC PCAP is stored.
  ngap_enable: true                                              # Set to true to enable NGAP PCAPs.
  ngap_filename: /tmp/gnb_ngap.pcap                               # Path where the NGAP PCAP is stored.
```

# Run system
**diagram of connected equipments** \
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/e0d094d6-7617-4dc1-82a7-a9bffb90a727" width="60%" height="auto">

**flowchart to start system** \
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/cae30856-22ab-4880-99a2-41fffe8b8ea9" width="70%" height="auto">

### 1. Start new network
use operator SIM card with the CPE

### 2. Connect laptop to the new network
### 3. Start open5GS
- open webui
```
cd open5gs/webui
npm run dev
```
go to `localhost:9999` or `127.0.0.1:9999`, with `username: admin, password: 1423`
- enable TUN device (not persistence after boot)
```
cd open5gs

sudo ./misc/netconf.sh 
Cannot find device "ogstun2"
Cannot find device "ogstun2"
Cannot find device "ogstun3"
Cannot find device "ogstun3"
```
check ifconfig of `ogstun`
```
ifconfig ogstun
ogstun: flags=4241<UP,POINTOPOINT,NOARP,MULTICAST>  mtu 1500
        inet 10.45.0.1  netmask 255.255.0.0  destination 10.45.0.1
        inet6 2001:db8:cafe::1  prefixlen 48  scopeid 0x0<global>
        unspec 00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00  txqueuelen 500  (UNSPEC)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
- enable IP forwarding and NAT rule
```
### Enable IPv4/IPv6 Forwarding
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1

### Add NAT Rule
sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 ! -o ogstun -j MASQUERADE
sudo ip6tables -t nat -A POSTROUTING -s 2001:db8:cafe::/48 ! -o ogstun -j MASQUERADE
```
check IP table and NAT
```
>> sudo iptables -L -t nat
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         
DOCKER     all  --  anywhere             anywhere             ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
DOCKER     all  --  anywhere            !localhost/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  172.17.0.0/16        anywhere            
MASQUERADE  all  --  10.53.1.0/24         anywhere            
MASQUERADE  all  --  172.19.1.0/24        anywhere            
MASQUERADE  all  --  10.45.0.0/16         anywhere            

Chain DOCKER (2 references)
target     prot opt source               destination         
RETURN     all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            
```
- configure firewall and disable it, as some defualt Ubuntu enable firewall rules to block traffic
```
>> sudo ufw status
Status: inactive
>> sudo ufw disable
Firewall stopped and disabled on system startup
>> sudo ufw status
Status: inactive
```
- (obsolete) add security **running this command help improve stability of network as it reject incoming package. However, you won't be able to receive anything including ping and iperf**
```
### Prevent UE's from connecting to the host on which UPF is running
## sudo iptables -I INPUT -s 10.45.0.0/16 -j DROP
## sudo ip6tables -I INPUT -s 2001:db8:cafe::/48 -j DROP
```
- check IP table and NAT rule, and ifconfig again
```
sudo iptables -L -t nat
sudo iptables -L 
ifconfig ogstun
```
- start Open5GS Service `5gc` which run on configuration in `sample.yml`
```
sudo ./build/tests/app/5gc
```
check all open5gs services are running
```
ps aux | grep open5gs
sudo netstat -tupln | grep open5gs
```
### 4. Start gNB
check uhd device is connected
```
>> uhd_find_devices 
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
--------------------------------------------------
-- UHD Device 0
--------------------------------------------------
Device Address:
    serial: 326C096
    name: MyB210
    product: B210
    type: b200
```
- run performance script
```
cd srsRAN_Project
./script/srsran_performance
```
- start gNB with config file
```
cd build/apps/gnb/
sudo ./gnb -c gnb_fllay.yml 
```
if existed gNB is persisted, kill it
```
sudo netstat -tupln | grep gnb
sudo kill -9 <pid>
```
add metric_receieve.py to listen the gnb trace on UDP socket, and save the file to analyzer later
```
python3 metric_receiver.py > gnb_trace_150524.txt
```
if this warning shows, could be on issue with USB - fix it! (USB not connect to either end properly, wrong port, wrong cable)
```
[WARNING] [MULTI_USRP] The total sum of rates (23.040000 MSps on 1 channels) exceeds the maximum capacity of the connection.
This can cause underruns (U).
```

### 5. Start and connect UE to the System
for ZLTX CPE, go to `192.168.0.1` with `admin/admin`
- [ ] set network mode to `SA/NSA`
- [ ] config `APN` to match APN in subscriber_list -> then check APN information
- [ ] enable `roaming`
- [ ] toggle `NAT` rule again, so that the UE can connect to internet
other things to try
- [ ] disable VoLTE and/or VoNR

NAT rule \
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/5fa394f7-aa12-47fe-8811-7d91a0af7aca" width="50%" height="auto">


# Result
<ins> tested scenario </ins>

**UE is CPE**
1. speedtest (gNB trace, and UE speedtest)
2. IPerf to specified server
3. youtube watching

**UE is RPI + Quectel** 

4. increase RSRP of the transmitted signal from the SDR to the UE
5. ping from UE to the Core network (UE = RPI + Quectel)
6. access web server from UE (UE = RPI + Quectel)

### sum result
**table 1 - summary speed (DL,UL) and latency of all cases** 
| ue | case |  mode | DL (Mbps) | UL (Mbps) | Latency (ms) | note |
| ---| ---- | ----- | --------- | --------- | ------------ | ---- |
| CPE | 1 | ue in low data mode | 5.12 | 0.474 | 58 |  
| CPE | 2 | normal mode | 41.1 | 3.26 | 53 | 
| CPE | 3 | youtube stream | - | - | - | 1hr 10 mins, rnti so vary |
| RPI+Quectel | 5 | ping to core network |  |  | 36.34 | |
| RPI+Quectel | 6 | access web | 5.74 | 0.47 | 25 | |

**table 2 - gnb_trace results of all cases**

read more on: https://github.com/pchat-imm/oran-trace-metrics

|case| cqi    | ri  | mcs   | brate | ok     | nok  | %          | dl_bs  | pusch| mcs    | brate| ok   | nok  | %          | bsr    | ta | phr    |
| -- | ------ | --- | ----- | ----- | ------ | ---- | -----------| ------ | ---- | ------ | ---- | ---- | ---- | ---------- | ------ | -- | ------ |
|    |        |     |       | Mbps  | #pkg   | #pkg | % pkg drop | Mbytes | dB   |        | Mbps | #pkg | #pkg | % pkg drop | kbytes | us | dB     |
|base| [1,15] |     |[1,28] |       |        |      | [0,100]    |        |      | [1,28] |      |      |      | [0,100]    |        |    |[-23,40]|
| 1  | 15     | 1   | 25    |  30.5 | 1141.9 | 11.4 | 0.6        | 2.2    | 20.6 | 24.6   | 0.88 | 83.8 | 86.6 | 49.3       | 1.39   | 0  | 31     |
| 2  | 14.5   | 1   | 25.6  | 29.72 | 1078.5 | 7.8  | 0.3        | 2.59   | 21.6 | 25.8   | 1.43 | 76.6 | 83.4 | 49.25      | 5.3    | 0  | 32.75  |
| 3  | 15     | 1   | 27.82 |  40   | 52     | 0    | 0          | 0      | 25   | 27.64  | 1.04 | 59.09| 7.45 | 9.36       | 1.8    | 0  | 34.45  |
| 4  |        |     |       |       |        |      |            |        |      |        |      |      |      |            |        |    |        |
| 5  | 15     | 1   | 27.09 | 3.85  |  4.18  | 0    | 0          | 0      | 18.18| 25.27  | 9.85 | 2.27 | 0.95 | 20         | 0      |n/a | 27.95  |
| 6  | 15     | 1   | 27.56 | 5.08  | 224.68 | 2.44 | 0.48       | 0      | 26.96| 27.96  | 162.12|31.52| 0.8  | 2.84       | 0      |n/a | 28.24  |



### UE is CPE
#### 1. speedtest with UE in low data mode
- gNB trace 
```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4616 |  15   1   28   631k  155    0   0%      0 |  24.5   27   2.2M  100   22  18%      0   0us   27
   1 4616 |  15   1   28   2.0M  183    1   0%   245k |  25.1   26   1.5M   89   20  18%      0   0us   38
   1 4616 |  15   1   28    29M  924    1   0%      0 |  23.0   26   1.1M   53   49  48%      0   0us   27
   1 4616 |  15   1   27    37M 1159    5   0%   964k |  20.5   25   1.2M   73  104  58%  1.04k   0us   27
   1 4616 |  15   1   28    39M 1214    1   0%   1.7M |  19.7   24   1.4M   81   70  46%    276   0us   38
   1 4616 |  15   1   28    41M 1268    3   0%  1.45M |  20.3   24   1.4M   98  108  52%  2.01k   0us   27
   1 4616 |  15   1   26    34M 1138   36   3%  2.05M |  19.8   25   2.9M  142  111  43%  1.45k   0us   38
   1 4616 |  15   1   21    30M 1367   33   2%  3.89M |  19.8   23   1.0M   99  116  53%    535   0us   27
   1 4616 |  15   1   20    28M 1390   10   0%  4.15M |  20.8   24   872k   58   86  59%    384   0us   30
   1 4616 |  15   1   22    32M 1393    7   0%  3.98M |  20.8   25   884k   60   91  60%  2.81k   0us   30
   1 4616 |  15   1   22    33M 1383   17   1%  3.49M |  21.4   24   1.0M   85  111  56%  5.45k   0us   28
```
- captured speedtest on a mobile phone that connec to the UE (CPE) & real-time spectrum analyzer, at center frequency 3410 MHz

<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/eea38570-165f-4736-88ab-1d8f76ca1600"  align="left" width="30%" height="auto">
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/d53f4437-ef0b-4c78-8787-ecf17ca343ca" width="50%" height="auto">

#### 2. speedtest with normal UE (not low data mode)
- gNB trace
```
   1 4616 |  15   1   28   635k  120    1   0%      0 |  24.5   28   1.6M   69   27  28%      0   0us   38
   1 4616 |  15   1   28   143k  102    1   0%      0 |  25.5   28   2.0M   96   26  21%  2.01k   0us   38
   1 4616 |  15   1   27   300k  125    1   0%      0 |  24.9   27   1.9M   97   34  25%      0   0us   27
   1 4616 |  15   1   27   307k   87    0   0%      0 |  26.3   28   838k   51    9  15%      0   0us   38
   1 4616 |  15   1   28    18M  620    2   0%      0 |  24.6   27   828k   41   35  46%  14.7k   0us   38
   1 4616 |  15   1   28    43M 1335    0   0%  2.46M |  21.5   25   1.5M   85   71  45%  2.81k   0us   30
   1 4616 |  15   1   28    45M 1395    5   0%  4.38M |  20.9   24   1.2M   94  108  53%    535   0us   38

          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4616 |  15   1   28    46M 1398    2   0%  4.27M |  21.6   25   890k   50   79  61%      0   0us   38
   1 4616 |  15   1   27    45M 1387   10   0%  5.75M |  20.9   26   2.8M  114   96  45%    745   0us   30
   1 4616 |  15   1   27    44M 1391    9   0%  3.37M |  22.7   26   1.6M   88  142  61%  3.91k   0us   30
   1 4616 |  15   1   27    41M 1276    7   0%   870k |  20.9   25   2.7M  116  110  48%  1.45k   0us   38
   1 4616 |  15   1   28    41M 1262    3   0%  4.97M |  22.3   27   996k   48   98  67%      0   0us   28
Late: 0; Underflow: 10; Overflow: 0;
   1 4616 |  13   1   20    27M 1321   73   5%  5.23M |  16.4   25   1.6M   74  102  57%      0   0us   28
   1 4616 |  13   1   16    21M 1389   11   0%  4.27M |  21.0   24   1.1M   60   91  60%      0   0us   38
   1 4616 |  13   1   19    25M 1398    2   0%  1.69M |  21.2   25   968k   53  106  66%     10   0us   27
   1 4616 |  13   1   21    30M 1398    1   0%  1.86M |  19.9   25   2.5M  120  139  53%    384   0us   29
   1 4616 |  13   1   24    37M 1399    1   0%  4.16M |  22.7   25   1.1M   90  122  57%  1.04k   0us   29
Late: 0; Underflow: 1; Overflow: 0;
   1 4616 |  15   1   25    39M 1385   15   1%  4.06M |  22.8   26   800k   76  125  62%  1.45k   0us   38

          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4616 |  15   1   28    45M 1388   12   0%  3.56M |  21.2   25   1.1M   80  104  56%    102   0us   28
   1 4616 |  15   1   28    46M 1394    0   0%   836k |  21.5   25   539k   30   44  59%  77.3k   0us   27
   1 4616 |  15   1   28   7.4M  255    0   0%      0 |   n/a    0      0    0    0   0%  77.3k   0us   27
   1 4616 |  12   1    0      0    0    0   0%      0 |   n/a   28      0    0    1 100%   300k   0us   23
   1 461e | n/a   1    1   2.2k    4  113  96%     15 |  18.8   16    14k    2    0   0%   171k   0us   38
```
- captured speedtest on a mobile phone that connec to the UE (CPE)
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/01d08177-f29b-4edf-882c-54bda6ede55d" width="30%" height="auto">

#### 3. youtube watching (with auto resolution)
```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 461e |  15   1   28    14k   19    0   0%      0 |  27.1   28   340k   42    2   4%      0   0us   38
   1 461e |  15   1   28    26k   35    0   0%      0 |  26.3   28   841k   67    4   5%      0   0us   29
   1 461e |  15   1   27    50k   66    0   0%      0 |  25.5   28   1.6M   70    7   9%      0   0us   27
   1 461e |  15   1   28    49k   64    0   0%      0 |  25.0   28   1.4M   71   11  13%  7.59k   0us   38
   1 461e |  15   1   28    64k   82    0   0%      0 |  24.0   28   1.7M   73   21  22%      0   0us   27
   1 461e |  15   1   27    29k   36    0   0%      0 |  24.8   25   1.1M   49    4   7%  3.91k   0us   38
   1 461e |  15   1   28    59k   77    0   0%      0 |  24.9   27   1.5M   79   17  17%      0   0us   30
   1 461e |  15   1   28    49k   64    0   0%      0 |  25.5   28   764k   53    4   7%      0   0us   38
   1 461e |  15   1   28    37k   50    0   0%      0 |  25.8   28   676k   52    5   8%  7.59k   0us   38
   1 461e |  15   1   28    46k   59    0   0%      0 |  25.8   28   1.1M   64    6   8%      0   0us   38
   1 461e |  15   1   28    17k   20    0   0%      0 |  25.9   28   406k   30    1   3%    745   0us   38
```
<ins> note </ins>
- although one UE connect, it still can show vary of `rnti` (`4615 -> 4616 -> 461e`)
 

### UE is RPI + Quectel
#### 4. increase RSRP
date: 240524, location: home
- **4.1 increase UE received signal power (RSRP) by using more set of antenna**
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/87484cb6-ed6b-4435-8fcf-7cd615194dd2" align="left" width="30%" height="auto">

| metrics | 1 set of antenna | 2 sets of antenna |
|---|---|---|
| RSRP (AT+QCSQ) | -112 | -56 | 
| SINR (AT+QCSQ) | 38 | 38 | 
| RSRQ (AT+QCSQ) | -13 | -11 |
| Latency (ping) | 60 ms | 32.025 ms | 

note: AT+QCSQ (worst to best): RSRP [-140,-40], SINR [-20,40], RSRQ [-20,-3] 

- **4.2 change alignment of antenna at SDR**
suggestion: both antennae are horizontal, both antennae are upright
check result on (DL) cqi, mcs, (UL) pusch, mcs
```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 461e |  15   1   28    14k   19    0   0%      0 |  27.1   28   340k   42    2   4%      0   0us   38
```
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/0d51f571-97c3-443d-b62c-864f1b8687ca" width="30%" height="auto">




#### 5. ping from UE to the Core network (UE = RPI + Quectel)
- gnb trace
```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4602 |  15   1   27   2.1k    2    0   0%      0 |  24.7   28   8.7k    2    0   0%      0   0us   25
   1 4602 |  15   1   27   2.1k    2    0   0%      0 |  22.2   28   8.7k    2    0   0%      0   n/a   25
   1 4602 |  15   1   27   2.1k    2    0   0%      0 |  22.3   28   8.7k    2    0   0%      0   n/a   26
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  18.5   28   8.7k    2    2  50%      0   n/a   25
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  25.5   28   8.7k    2    0   0%      0   n/a   23
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  21.1   28   8.7k    2    0   0%      0   n/a   28
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  21.2   28   8.7k    2    0   0%      0   n/a   28
   1 4602 |  15   1   27   4.5k    4    0   0%      0 |  16.0   27    17k    4    5  55%      0   0us   30
   1 4602 |  15   1   27   8.0k    9    0   0%      0 |  16.0   25    13k    3    3  50%      0   n/a   30
   1 4602 |  15   1   27   4.5k    5    0   0%      0 |  15.3   23    13k    3    2  40%      0   n/a   30
   1 4602 |  15   1   27   8.3k   10    0   0%      0 |  18.2   26    13k    3    2  40%      0   0us   29

          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4602 |  15   1   27   5.9k    7    0   0%      0 |  17.3   26   8.7k    2    1  33%      0   0us   28
   1 4602 |  15   1   27   5.6k    6    0   0%      0 |  15.2   23    13k    3    2  40%      0   n/a   29
   1 4602 |  15   1   27   4.5k    5    0   0%      0 |  15.6   20   8.4k    2    0   0%      0   n/a   29
   1 4602 |  15   1   27   2.1k    2    0   0%      0 |  15.5   19   8.7k    2    0   0%      0   n/a   28
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  19.2   25   8.6k    2    0   0%      0   n/a   29
   1 4602 |  15   1   27   3.1k    3    0   0%      0 |  16.7   26   8.8k    2    1  33%      0   n/a   29
   1 4602 |  15   1   27   4.5k    5    0   0%      0 |  17.0   23   8.2k    2    1  33%      0   0us   28
   1 4602 |  15   1   27   3.4k    4    0   0%      0 |  16.5   24   8.6k    2    1  33%      0   n/a   29
   1 4602 |  15   1   27   3.8k    5    0   0%      0 |  16.9   23   9.0k    2    0   0%      0   0us   29
   1 4602 |  15   1   28   2.2k    3    0   0%      0 |  17.4   23   9.0k    2    0   0%      0   n/a   29
   1 4602 |  15   1   28   2.5k    3    0   0%      0 |  19.8   27   8.8k    2    1  33%      0   n/a   29
```
- ping from UE side to core network (10.45.0.2 -> 10.45.0.1)
```
--- 10.45.0.1 ping statistics ---
15 packets transmitted, 15 received, 0% packet loss, time 14025 ms
rtt min/avg/max/mdev = 22.646/36.342/49.141/9.003 ms 
```


### 6. access web server from UE (UE = RPI + Quectel)
- captured screen indicates that the RPI can access google (web browser) without connecting to the existing Wi-Fi/LAN network
<img src="https://github.com/pchat-imm/o-ran-e2-kpm/assets/40858099/53328440-734d-4e54-8ed5-af5f9c1d99e1" align="left" width="45%" height="auto">


<ins>gnb trace</ins>
- `bsr (buffer status report (bytes))` - sometimes has buffer, but they can clear it and not cause problems. the `dl_bs (downlink buffer status)` is very good as well
- `pusch` is very high by changing the direction of antenna alignment of the SDR
- `%` of package drop is very low

<br /><br /><br />

```
          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4604 |  15   1   28   3.3M  134    0   0%      0 |  27.9   28   126k   25    1   3%      0   0us   28
   1 4604 |  15   1   28   857k   57    0   0%      0 |  28.0   28    95k   19    0   0%      0   0us   28
   1 4604 |  15   1   28   324k   43    0   0%      0 |  25.8   28   169k   24    4  14%      0   0us   26
   1 4604 |  15   1   27   1.7M  134    2   1%      0 |  28.2   28   172k   39    0   0%      0   n/a   28
   1 4604 |  15   1   28    14M  551    0   0%      0 |  27.4   28   217k   47    0   0%      0   0us   28
   1 4604 |  15   1   28   6.7M  285    0   0%      0 |  28.7   28   187k   38    0   0%      0   n/a   28
   1 4604 |  15   1   28   3.2M  149    0   0%      0 |  28.0   28    99k   23    0   0%      0   n/a   28
   1 4604 |  15   1   28   8.3M  372    0   0%      0 |  28.2   28   229k   47    1   2%      0   n/a   28
   1 4604 |  15   1   28   5.3M  272    0   0%  2.07k |  28.1   28   242k   51    0   0%      0   0us   28
   1 4604 |  15   1   28   8.8M  327    1   0%      0 |  28.8   28   131k   31    0   0%      0   0us   29
   1 4604 |  15   1   28   8.1M  300    0   0%      0 |  28.7   28    80k   22    0   0%    276   0us   29

          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4604 |  15   1   28   5.7M  234    1   0%      0 |  28.4   28   160k   33    0   0%      0   0us   28
   1 4604 |  15   1   28   5.4M  248    0   0%      0 |  29.0   28   133k   35    0   0%      0   n/a   28
   1 4604 |  15   1   28   6.8M  308    0   0%      0 |  29.0   28   165k   41    0   0%     10   n/a   28
   1 4604 |  15   1   28   6.3M  275    0   0%      0 |  27.5   28   144k   34    0   0%      0   0us   28
   1 4604 |  15   1   28   6.3M  297    0   0%      0 |  28.4   28   170k   39    0   0%      0   n/a   28
   1 4604 |  15   1   28   5.6M  250    0   0%      0 |  28.6   28   119k   29    0   0%      0   n/a   28
   1 4604 |  15   1   28   7.1M  296    0   0%      0 |  28.0   28   199k   40    0   0%     38   n/a   38
Late: 0; Underflow: 2; Overflow: 0;
   1 4604 |  15   1   27   6.6M  296   11   3%  7.43k |  26.0   28   295k   44    4   8%      0   n/a   28
   1 4604 |  15   1   27   7.1M  309    0   0%      0 |  28.2   28   144k   33    0   0%    142   n/a   28
   1 4604 |  15   1   27   6.3M  284    0   0%      0 |  27.5   28   156k   37    0   0%      0   0us   28
   1 4604 |  15   1   28   1.9M   90    0   0%      0 |  26.8   28    52k   12    0   0%      0   0us   28
Late: 0; Underflow: 1; Overflow: 0;

          |--------------------DL---------------------|-------------------UL------------------------------
 pci rnti | cqi  ri  mcs  brate   ok  nok  (%)  dl_bs | pusch  mcs  brate   ok  nok  (%)    bsr    ta  phr
   1 4604 |  15   1   28    74k   15    0   0%      0 |  29.4   28    42k    8    0   0%  7.59k   n/a   28
   1 4604 |  15   1   27   393k   55    1   1%      0 |  27.0   28   257k   24    1   4%      0   n/a   24
   1 4604 |  15   1   22   809k   36  245  87%      0 |  11.5   27   270k   13    9  40%      0   0us   28
```


other result
<details>
  <summary>open5gs - gNB can connect, UE can connect</summary>

```
05/07 16:10:05.790: [sbi] INFO: [983e9aae-0c51-41ef-98bc-a79de420fb28] Subscription created until 2024-05-08T16:10:05.789874+07:00 [duration:86400,validity:86399.999767,patch:43199.999883] (../lib/sbi/nnrf-handler.c:813)
05/07 16:11:03.889: [amf] INFO: gNB-N2 accepted[127.0.0.1]:52926 in ng-path module (../src/amf/ngap-sctp.c:113)
05/07 16:11:03.889: [amf] INFO: gNB-N2 accepted[127.0.0.1] in master_sm module (../src/amf/amf-sm.c:757)
05/07 16:11:03.893: [amf] INFO: [Added] Number of gNBs is now 1 (../src/amf/context.c:1236)
05/07 16:11:03.893: [amf] INFO: gNB-N2[127.0.0.1] max_num_of_ostreams : 30 (../src/amf/amf-sm.c:796)
05/07 16:11:50.139: [amf] INFO: InitialUEMessage (../src/amf/ngap-handler.c:401)
05/07 16:11:50.139: [amf] INFO: [Added] Number of gNB-UEs is now 1 (../src/amf/context.c:2656)
05/07 16:11:50.139: [amf] INFO:     RAN_UE_NGAP_ID[0] AMF_UE_NGAP_ID[1] TAC[7] CellID[0x66c000] (../src/amf/ngap-handler.c:562)
05/07 16:11:50.139: [amf] INFO: [suci-0-901-70-0-0-0-0000062714] Unknown UE by SUCI (../src/amf/context.c:1840)
05/07 16:11:50.139: [amf] INFO: [Added] Number of AMF-UEs is now 1 (../src/amf/context.c:1621)
05/07 16:11:50.139: [gmm] INFO: Registration request (../src/amf/gmm-sm.c:1224)
05/07 16:11:50.139: [gmm] INFO: [suci-0-901-70-0-0-0-0000062714]    SUCI (../src/amf/gmm-handler.c:172)
05/07 16:11:50.380: [gmm] INFO: [imsi-901700000062714] Registration complete (../src/amf/gmm-sm.c:2323)
05/07 16:11:50.380: [amf] INFO: [imsi-901700000062714] Configuration update command (../src/amf/nas-path.c:591)
05/07 16:11:50.380: [gmm] INFO:     UTC [2024-05-07T09:11:50] Timezone[0]/DST[0] (../src/amf/gmm-build.c:558)
05/07 16:11:50.381: [gmm] INFO:     LOCAL [2024-05-07T16:11:50] Timezone[25200]/DST[0] (../src/amf/gmm-build.c:563)
05/07 16:11:52.459: [amf] INFO: [Added] Number of AMF-Sessions is now 1 (../src/amf/context.c:2677)
05/07 16:11:52.459: [gmm] INFO: UE SUPI[imsi-901700000062714] DNN[internet] S_NSSAI[SST:1 SD:0xffffff] smContextRef [NULL] (../src/amf/gmm-handler.c:1285)
05/07 16:11:52.459: [gmm] INFO: No SMF Instance (../src/amf/gmm-handler.c:1322)
05/07 16:11:52.461: [sbi] WARNING: [SMF] (NRF-discover) NF has already been added [980b7fde-0c51-41ef-9e3b-7f443a0c8f6f:1] (../lib/sbi/nnrf-handler.c:1163)
05/07 16:11:52.461: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.4:80] (../lib/sbi/context.c:2210)
05/07 16:11:52.461: [sbi] WARNING: NF EndPoint(addr) updated [127.0.0.4:7777] (../lib/sbi/context.c:1946)
05/07 16:11:52.461: [sbi] INFO: [SMF] (NF-discover) NF Profile updated [980b7fde-0c51-41ef-9e3b-7f443a0c8f6f:1] (../lib/sbi/nnrf-handler.c:1201)
05/07 16:11:52.461: [smf] INFO: [Added] Number of SMF-UEs is now 1 (../src/smf/context.c:1019)
05/07 16:11:52.461: [smf] INFO: [Added] Number of SMF-Sessions is now 1 (../src/smf/context.c:3090)
05/07 16:11:52.463: [sbi] INFO: [SMF] (SCP-discover) NF registered [980b7fde-0c51-41ef-9e3b-7f443a0c8f6f:1] (../lib/sbi/path.c:211)
05/07 16:11:52.486: [smf] INFO: UE SUPI[imsi-901700000062714] DNN[internet] IPv4[10.45.0.2] IPv6[] (../src/smf/npcf-handler.c:542)
05/07 16:11:52.486: [upf] INFO: [Added] Number of UPF-Sessions is now 1 (../src/upf/context.c:208)
05/07 16:11:52.486: [gtp] INFO: gtp_connect() [127.0.0.4]:2152 (../lib/gtp/path.c:60)
05/07 16:11:52.486: [upf] INFO: UE F-SEID[UP:0x359 CP:0x524] APN[internet] PDN-Type[1] IPv4[10.45.0.2] IPv6[] (../src/upf/context.c:485)
05/07 16:11:52.486: [upf] INFO: UE F-SEID[UP:0x359 CP:0x524] APN[internet] PDN-Type[1] IPv4[10.45.0.2] IPv6[] (../src/upf/context.c:485)
05/07 16:11:52.486: [gtp] INFO: gtp_connect() [127.0.0.2]:2152 (../lib/gtp/path.c:60)
05/07 16:11:52.486: [smf] WARNING: Unknown PCO ID:(0x17) (../src/smf/context.c:3033)
05/07 16:11:52.486: [smf] WARNING: Unknown PCO ID:(0x23) (../src/smf/context.c:3033)
05/07 16:11:52.486: [smf] WARNING: Unknown PCO ID:(0x24) (../src/smf/context.c:3033)
05/07 16:11:52.560: [gtp] INFO: gtp_connect() [127.0.0.1]:2152 (../lib/gtp/path.c:60)
05/07 16:11:52.561: [amf] INFO: [imsi-901700000062714:1:11][0:0:NULL] /nsmf-pdusession/v1/sm-contexts/{smContextRef}/modify (../src/amf/nsmf-handler.c:867)
05/07 16:15:42.291: [gmm] INFO: [imsi-901700000062714] Deregistration request (../src/amf/gmm-sm.c:1537)
05/07 16:15:42.291: [gmm] INFO: [suci-0-901-70-0-0-0-0000062714]    SUCI (../src/amf/gmm-handler.c:798)
05/07 16:15:42.293: [upf] INFO: [Removed] Number of UPF-sessions is now 0 (../src/upf/context.c:252)
05/07 16:15:42.294: [smf] INFO: Removed Session: UE IMSI:[imsi-901700000062714] DNN:[internet:1] IPv4:[10.45.0.2] IPv6:[] (../src/smf/context.c:1677)
05/07 16:15:42.294: [smf] INFO: [Removed] Number of SMF-Sessions is now 0 (../src/smf/context.c:3098)
05/07 16:15:42.294: [smf] INFO: [Removed] Number of SMF-UEs is now 0 (../src/smf/context.c:1080)
05/07 16:15:42.294: [amf] INFO: [imsi-901700000062714:1] Release SM context [204] (../src/amf/amf-sm.c:508)
05/07 16:15:42.294: [amf] INFO: [imsi-901700000062714:1] Release SM Context [state:1] (../src/amf/nsmf-handler.c:1082)
05/07 16:15:42.294: [amf] INFO: [Removed] Number of AMF-Sessions is now 0 (../src/amf/context.c:2684)
05/07 16:15:42.434: [amf] INFO: UE Context Release [Action:2] (../src/amf/ngap-handler.c:1696)
05/07 16:15:42.434: [amf] INFO:     RAN_UE_NGAP_ID[0] AMF_UE_NGAP_ID[1] (../src/amf/ngap-handler.c:1697)
05/07 16:15:42.434: [amf] INFO:     SUCI[suci-0-901-70-0-0-0-0000062714] (../src/amf/ngap-handler.c:1701)
05/07 16:15:42.434: [amf] INFO: [Removed] Number of gNB-UEs is now 0 (../src/amf/context.c:2663)
05/07 16:15:44.231: [amf] INFO: InitialUEMessage (../src/amf/ngap-handler.c:401)
05/07 16:15:44.231: [amf] INFO: [Added] Number of gNB-UEs is now 1 (../src/amf/context.c:2656)
05/07 16:15:44.231: [amf] INFO:     RAN_UE_NGAP_ID[1] AMF_UE_NGAP_ID[2] TAC[7] CellID[0x66c000] (../src/amf/ngap-handler.c:562)
05/07 16:15:44.231: [amf] INFO: [suci-0-901-70-0-0-0-0000062714] Known UE by 5G-S_TMSI[AMF_ID:0x20040,M_TMSI:0xc000041b] (../src/amf/context.c:1854)
05/07 16:15:44.231: [gmm] INFO: Registration request (../src/amf/gmm-sm.c:1224)
05/07 16:15:44.231: [gmm] INFO: [suci-0-901-70-0-0-0-0000062714]    5G-S_GUTI[AMF_ID:0x20040,M_TMSI:0xc000041b] (../src/amf/gmm-handler.c:185)
05/07 16:15:44.392: [gmm] INFO: [imsi-901700000062714] Registration complete (../src/amf/gmm-sm.c:2323)
05/07 16:15:44.392: [amf] INFO: [imsi-901700000062714] Configuration update command (../src/amf/nas-path.c:591)
05/07 16:15:44.392: [gmm] INFO:     UTC [2024-05-07T09:15:44] Timezone[0]/DST[0] (../src/amf/gmm-build.c:558)
05/07 16:15:44.392: [gmm] INFO:     LOCAL [2024-05-07T16:15:44] Timezone[25200]/DST[0] (../src/amf/gmm-build.c:563)
05/07 16:15:46.131: [amf] INFO: [Added] Number of AMF-Sessions is now 1 (../src/amf/context.c:2677)
05/07 16:15:46.131: [gmm] INFO: UE SUPI[imsi-901700000062714] DNN[internet] S_NSSAI[SST:1 SD:0xffffff] smContextRef [NULL] (../src/amf/gmm-handler.c:1285)
05/07 16:15:46.131: [gmm] INFO: SMF Instance [980b7fde-0c51-41ef-9e3b-7f443a0c8f6f] (../src/amf/gmm-handler.c:1324)
05/07 16:15:46.132: [smf] INFO: [Added] Number of SMF-UEs is now 1 (../src/smf/context.c:1019)
05/07 16:15:46.132: [smf] INFO: [Added] Number of SMF-Sessions is now 1 (../src/smf/context.c:3090)
05/07 16:15:46.135: [smf] INFO: UE SUPI[imsi-901700000062714] DNN[internet] IPv4[10.45.0.2] IPv6[] (../src/smf/npcf-handler.c:542)
05/07 16:15:46.135: [upf] INFO: [Added] Number of UPF-Sessions is now 1 (../src/upf/context.c:208)
05/07 16:15:46.135: [upf] INFO: UE F-SEID[UP:0x9e4 CP:0x177] APN[internet] PDN-Type[1] IPv4[10.45.0.2] IPv6[] (../src/upf/context.c:485)
05/07 16:15:46.135: [upf] INFO: UE F-SEID[UP:0x9e4 CP:0x177] APN[internet] PDN-Type[1] IPv4[10.45.0.2] IPv6[] (../src/upf/context.c:485)
05/07 16:15:46.135: [smf] WARNING: Unknown PCO ID:(0x17) (../src/smf/context.c:3033)
05/07 16:15:46.135: [smf] WARNING: Unknown PCO ID:(0x23) (../src/smf/context.c:3033)
05/07 16:15:46.135: [smf] WARNING: Unknown PCO ID:(0x24) (../src/smf/context.c:3033)
05/07 16:15:46.193: [amf] INFO: [imsi-901700000062714:1:11][0:0:NULL] /nsmf-pdusession/v1/sm-contexts/{smContextRef}/modify (../src/amf/nsmf-handler.c:867)
05/07 16:17:46.018: [upf] ERROR: [DROP] Source IP-4 Spoofing APN:internet SrcIf:0 DstIf:1 TEID:0xb8db (../src/upf/gtp-path.c:520)
05/07 16:17:46.018: [upf] ERROR:        SRC:C0A80099, UE:0A2D0002 (../src/upf/gtp-path.c:522)
0000: 45000028 00004000 3f0617a9 c0a80099   E..(..@.?.......
0010: ace0b605 c38b01bb 407e27dc 00000000   ........@~'.....
0020: 50040000 5e180000                     P...^...
```
</details>

<details>
  <summary>gNB setup before trace</summary>

```
The PRACH detector will not meet the performance requirements with the configuration {Format B4, ZCZ 0, SCS 30kHz, Rx ports 1}.
Lower PHY in quad executor mode.

--== srsRAN gNB (commit 2f90c8b60) ==--

Connecting to AMF on 127.0.0.2:38412
Available radio types: uhd.
[INFO] [UHD] linux; GNU C++ version 10.5.0; Boost_107400; UHD_4.0.0.HEAD-0-g90ce6062
[INFO] [LOGGING] Fastpath logging disabled at runtime.
Making USRP object with args 'type=b200,num_recv_frames=64,num_send_frames=64'
[DEBUG] [B200] the firmware image: /usr/local/share/uhd/images/usrp_b200_fw.hex
[INFO] [B200] Detected Device: B210
[INFO] [B200] Operating over USB 3.
[INFO] [B200] Initialize CODEC control...
[INFO] [B200] Initialize Radio control...
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[DEBUG] [AD936X] baseband bandwidth too large for current sample rate. Setting bandwidth to: 5e+07
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[INFO] [B200] Performing register loopback test... 
[INFO] [B200] Register loopback test passed
[DEBUG] [AD936X] Performing CODEC loopback test... 
[DEBUG] [AD936X] CODEC loopback test passed.
[DEBUG] [AD936X] Performing CODEC loopback test... 
[DEBUG] [AD936X] CODEC loopback test passed.
[INFO] [B200] Setting master clock rate selection to 'automatic'.
[INFO] [B200] Asking for clock rate 16.000000 MHz... 
[INFO] [B200] Actually got clock rate 16.000000 MHz.
[DEBUG] [CORES] Performing timer loopback test... 
[DEBUG] [CORES] Timer loopback test passed.
[DEBUG] [CORES] Performing timer loopback test... 
[DEBUG] [CORES] Timer loopback test passed.
[INFO] [MULTI_USRP] Setting master clock rate selection to 'manual'.
[INFO] [B200] Asking for clock rate 23.040000 MHz... 
[INFO] [B200] Actually got clock rate 23.040000 MHz.
[DEBUG] [CORES] Performing timer loopback test... 
[DEBUG] [CORES] Timer loopback test passed.
[DEBUG] [CORES] Performing timer loopback test... 
[DEBUG] [CORES] Timer loopback test passed.
[DEBUG] [CONVERT] get_converter: For converter ID: conversion ID
  Input format:  fc32
  Num inputs:    1
  Output format: sc12_item32_le
  Num outputs:   1
 Using prio: 0
[DEBUG] [CONVERT] get_converter: For converter ID: conversion ID
  Input format:  sc12_item32_le
  Num inputs:    1
  Output format: fc32
  Num outputs:   1
 Using prio: 0
Cell pci=1, bw=20 MHz, dl_arfcn=627340 (n78), dl_freq=3410.1 MHz, dl_ssb_arfcn=626976, ul_freq=3410.1 MHz

==== gNodeB started ===
Type <t> to view trace
```
-