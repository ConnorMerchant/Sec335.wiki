# Intro

##


##


# Requirements


#Set up


## Kali

## Vyos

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