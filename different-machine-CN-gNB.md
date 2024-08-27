# set static ip address on the interface of a machine

- set `open5gs` machine ip address to `192.168.8.2` to match with configuration file
- `en01` is also ethernet interface as `eth`

from: ChatGPT
**1. check IP address**
```
ip addr show
ifconfig -a
```

**2. Identify Netplan Configuration File**
- Find the Netplan Configuration file
```
ls /etc/netplan/
```
- If cannot find for this interface, create new file 
```
sudo nano /etc/netplan/01-netcfg.yaml
```

**3. Edit Netplan Configuration File**
`nano` in the file to modify the config 
- set a static IP to `192.168.8.2` 
- with netmask `255.255.255.0` 
- with the default gateway of `192.168.8.1`
```
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    eno1:
      dhcp4: no
      addresses:
        - 192.168.8.2/24
      gateway4: 192.168.8.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```
- `dhcp4: no`: to disable DHCP and use a static IP
- `nameservers`: specifies DNS server. `8.8.8.8`, `8.8.4.4` is Google DNS's server

**4. Apply Netplan change**
apply the change
```
sudo netplan apply
```
**5. Verify the config**
```
ip addr show eno1
ifconfig eno1
```
