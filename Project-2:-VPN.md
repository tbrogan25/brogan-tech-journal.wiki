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

* Public: c

* Private: YLiG2vp4tHQ5xquMoTz2Yugu/M8Vck2idaClxKpTD2I=

### Configuration

The Wireguard server will need a range of private IPv4 addresses to doll out to connecting VPN clients. To follow the tutorial, I'll be using the ``10.8.0.0/24`` range of IPs. The address for the WireGuard tunnel will be ``10.8.0.1``. Create a configuration file and add the specified lines to it:

```
sudo nano /etc/wireguard/wg0.conf
```

```
## Add to /etc/wireguard/wg0.conf:
[Interface]
PrivateKey = YLiG2vp4tHQ5xquMoTz2Yugu/M8Vck2idaClxKpTD2I=
Address = 10.8.0.1/24
ListenPort = 51820
SaveConfig = true
```

#### IP Forwarding

To route a Wireguard client's traffic through the Wireguard Server, I will need to configure IP forwarding. Edit the following file with the following lines:

```
sudo nano /etc/sysctl.conf
```

```
## Add to /etc/sysctl.conf:
net.ipv4.ip_forward=1
```

#### Wireguard Server Firewall

```
sudo nano /etc/wireguard/wg0.conf
```

```
PostUp = ufw route allow in on wg0 out on ens160
PostUp = iptables -t nat -I POSTROUTING -o ens160 -j MASQUERADE
PostUp = ip6tables -t nat -I POSTROUTING -o ens160 -j MASQUERADE
PreDown = ufw route delete allow in on wg0 out on ens160
PreDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
PreDown = ip6tables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
```

The above lines allow IPv4 traffic received on the virtual ``wg0`` interface to be forwarded to the physical ``ens160`` interface, as well as masqueraded to make the traffic's origin appear to be from the server's physical interface address.

Update edge01 rules to allow inbound connections to port 51820 (wireguard) on jump-timothy:

```
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description "Allow Wireguard traffic to jump-timothy"
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port 51820
set firewall name WAN-to-DMZ rule 30 protocol udp
commit
save
```

* Note that I may need to allow RDP traffic from the WAN to jump-timothy soon for Tanisha

#### Starting Wireguard Service

```
sudo systemctl enable wg-quick@wg0.service
sudo systemctl start wg-quick@wg0.service
sudo systemctl status wg-quick@wg0.service
```

![image](https://user-images.githubusercontent.com/89802481/229367433-288a4958-4ed7-4d32-a453-9b45ab7dd869.png)

## 2. Install Wireguard Client on traveler-timothy

Source: https://serversideup.net/how-to-configure-a-wireguard-windows-10-vpn-client/

### Installation

Download the Wireguard client installer for Windows 10 [here](https://www.wireguard.com/install/). Once it's installed, the GUI will automatically open. Select the drop-down arrow of 'Add Tunnel' then 'Add empty tunnel'.

![image](https://user-images.githubusercontent.com/89802481/229367635-573d5872-1496-4be8-9fce-f2ccb188bf48.png)

A new key pair will be created.

![image](https://user-images.githubusercontent.com/89802481/229367850-1c343a8a-3ef2-4ab4-8841-d63772e30866.png)

### Configuration

The client's Wireguard configuration file needs to be edited to establish a connection to jump-timothy. Edit the tunnel in the Wireguard GUI and add the following lines:

```
[Interface]
PrivateKey = 0Ab/BAQXGmDXsNCzERnqQrdOu5/fgMK3Vagw5KXZsEU=
Address = 10.8.0.2/24

[Peer]
PublicKey = A9gnTMrXeIWe1O6mlYGkW4JWY7/LcYeUsYa4ik2a22w=
AllowedIPs = 172.16.200.11/28
Endpoint = 10.0.17.129:51820
```

![image](https://user-images.githubusercontent.com/89802481/229370788-b2891378-6d5d-4f43-b0be-63b1e4a9f542.png)

The ``AllowedIPs`` field specifies what destination address is allowed to be routed through the VPN server, in this case mgmt02's IP.

The ``Endpoint`` field specifies the public address (not virtual VPN address) of the Wireguard server, jump-timothy. Note that the IP is that of the edge01's WAN adapter due to previous labs.

## 3. Wireguard Client and Server Communication

The Wireguard client's public key now needs to be added to jump-timothy. On jump:

``sudo wg set wg0 peer 7g5FzFBvZVWCipkbUvVHoUtZurUxfbZJ/eNk5pBf12g= allowed-ips 10.8.0.2``

Check the status of the tunnel with ``sudo wg``

![image](https://user-images.githubusercontent.com/89802481/229369757-1be1867e-88e0-4ac3-a511-2b32e449342d.png)

All data destined for mgmt02 (172.16.200.11) on the MGMT segment from traveler-timothy will be routed via the Wireguard server on jump-timothy. But first, jump-timothy on the DMZ needs to communicate with mgmt02 on the MGMT segment, as specified in the above list of goals. The LAN is in between these two network segments.

On edge01:

```
* Add access from DMZ-to-LAN
```

Then fw-mgmt needs to be configured to allow the aforementioned traffic from the LAN to MGMT:

```
* Add access from LAN to MGMT
```
