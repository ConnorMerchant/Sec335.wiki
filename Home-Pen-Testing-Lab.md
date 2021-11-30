# Intro

This lab was done to create a testing environment for our home lab. 

#Set up
Download the necessary ISOs for each type of VM and for each OS make a base VM power it down and clone it. We also need to create two new virtual networks in VMware that are host only and set to the range of ``` 10.0.5.0/24 and 10.0.4.0/24``` we also need to set VMnet8 to ``` 192.168.229.0/24```.

## Kali

Create a new Kali BaseVM and then once it is ready snap shot it and make a linked clone from the base image.

## Vyos


Finish installing Vyos and installing it onto the disk and getting Vyos.

```
install image
```
Follow the presets for this

Now you need to remove the MAC address from the interfaces so you can use this as a base. This is done with the following command make sure to commit it and save.

```
del interface ethernet eth0 hw-id
```
Once thats done power the machine down and take a base snapshot of it. 

Create a new VM linked clone from the base and set the network adapters to desired networks. Then power on the Machine and configure the interfaces and services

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
Create a cli CentOS base VM set the interfaces to desire network. We did a custom install and set it up to also be able to run as a server. While creating the Base it is a good idea to add a deployer user and make sure it can run commands. Get rid of the MAC address and make the machine ready to clone.

edit /etc/ssysconfig/network-scripts/ifcfg-etho and remove the uuid line and hwaddr line

install VMware tools on Centos Base

Now power it down and make a linked clone of it called cupcake. 
# VPN
We are also going to set up a VPN for Kali and VYOS

## Kali

```
sudo apt install wireguard
cd /etc/wireguard
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
```
Once the Vyos wireguard has been completed we also neet to add a wg0.conf file onto kali in /etc/wireguard

```
[Interface]
PrivateKey = privkey here
Address = 10.0.99.100/24
[Peer]
PublicKey = pubkeyhere
Endpoint = 192.168.229.10:51820
AllowedIPs = 10.0.99.1/32, 10.0.5.0/24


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

# Timeline/Reflection 

This whole lab took me approximately 3 hours including downloading the ISO files. This lab was all things I had done before and the biggest thing holding me back was waiting on the machines to download things and install things. The only issue I ran into was VMware trying to auto install the CentOS operating system and that was a bit of a pain but all I needed to do was set it to not run any operating system at first.