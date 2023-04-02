VPN: WireGuard

**Goal:** 

* Allow traveler-timothy on the WAN to manage mgmt02 on the MGMT segment
* Implement VPN to allow above
  * Traveler (WAN) --> Jump (DMZ)
  * Jump (DMZ) --> Mgmt02 (MGMT)
* Traveler will be the VPN client, Jump will be the VPN server. Wireguard configuration and public documentation may be more difficult to find for vyOS
* RDP requests from Traveler will be forwarded from Jump to Mgmt02

**To-Do:**

* Install Wireguard server on Jump
* Install Wireguard client on Traveler
* Configure firewalls
  * traveler (WAN) and jump (DMZ) need to communicate due to VPN
  * jump (DMZ) needs to communicate with mgmt02 (MGMT) which has the LAN separating them
* Discover how to RDP to mgmt02 from Jump

## 1. Install Wireguard Server on jump-timothy

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-22-04

### Installation

jump-timothy needs WAN access to download Wireguard. Edit edge01 to allow this:

```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "jump download from WAN"
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.4
commit
save
```

Back on jump-timothy, install Wireguard:

```
sudo apt update
sudo apt install wireguard
```

I need to generate a key pair for the server and potential VPN clients. First, I will create the private key and restrict its permissions.

```
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
```

Next, create the corresponding public key;

```
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
```

![image](https://user-images.githubusercontent.com/89802481/229323185-8ecf81be-8deb-4703-9fce-a5e8f3c778be.png)

* Public: A9gnTMrXeIWe1O6mlYGkW4JWY7/LcYeUsYa4ik2a22w=

* Private: YLiG2vp4tHQ5xquMoTz2Yugu/M8Vck2idaClxKpTD2I=

### Configuration

The Wireguard server will need a range of private IPv4 addresses to doll out to connecting VPN clients. To follow the tutorial, I'll be using the ``10.8.0.0/24`` range of IPs. The address for the WireGuard tunnel will be ``10.8.0.1``. Create a configuration file and add the specified lines to it:

```
sudo nano /etc/wireguard/wg0.conf
```

```
## Add to /etc/wireguard/wg0.conf:
[Interface]
PrivateKey = base64_encoded_private_key_goes_here
Address = 10.8.0.1/24
ListenPort = 51820
SaveConfig = true
```
