# Intro

This lab was done to create a testing environment for our home lab. 

#Set up
Download the necessary ISOs for each type of VM and for each OS make a base VM power it down and clone it. We also need to create two new virtual networks in VMware that are host only and set to the range of ``` 10.0.5.0/24 and 10.0.4.0/24``` we also need to set VMnet8 to ``` 192.168.229.0/24```

## Kali



## Vyos


Finish installing Vyos and installing it onto the disk and getting Vyos running

```
install image
```

Setting up interfaces for the FW as well as dns and nexthop 
```
configure
set interfaces ethernet eth0 address '192.168.229.10/24'
set interfaces ethernet eth0 description 'Nat on VMware Host'
set interfaces ethernet eth1 address '10.0.5.2/24'
set interfaces ethernet eth1 description 'VMNET5-RANGE'
set protocols static route 0.0.0.0/0 next-hop 192.168.229.2
set service ssh listen-address '192.168.229.10'
set system name-server '192.168.229.2'
set service ssh listen-address 192.168.229.10
commit
save
```

Configuring DHCP
```
configure
set service dhcp-server global-parameters 'local-address 10.0.5.2;'
set service dhcp-server shared-network-name DHCPPOOL authoritative
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 default-router '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 dns-server '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 domain-name 'range.local'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 lease '86400'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 start '10.0.5.50'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 stop '10.0.5.100'
commit
save
```
## CentOS

# VPN

## Kali

```
sudo apt install wireguard
cd /etc/wireguard
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
```

## Vyos

```
generate wireguard default-keypair
configure
set interfaces wireguard wg0 private-key default
```

```
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer namegoeshere allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer namegoeshere pubkey keygoeshere
set interfaces wireguard wg0 port '51820'
commit
save
exit
exit
show interfaces wireguard wg0 public-key
```