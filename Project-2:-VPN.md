# VPN: WireGuard

Tanisha, a remote systems administrator, will be managing my network and thus needs access to MGMT02 on the MGMT Segment. My job is to allow Tanisha the ability to administer the network via an RDP session into MGMT02. The VPN server should be deployed to either edge01 or jump. 

## **High-Level Brainstorm:** 

* Allow traveler-timothy on the WAN to manage mgmt02-timothy on the MGMT segment
  * traveler-timothy is the equivalent to Tanisha, as both would be accessing my network from the WAN
* Implement firewall rules to allow above
  * traveler-timothy (WAN) --> jump-timothy (DMZ)
  * jump-timothy (DMZ) --> mgmt02-timothy (MGMT)
* traveler-timothy will be the VPN client, jump-timothy will be the VPN server as opposed to edge01-timothy because WireGuard configuration may be more difficult to find for VyOS systems
* RDP requests from traveler-timothy will be forwarded from jump-timothy to mgmt02-timothy like in the last lab

## **To-Do:**

* Install WireGuard server on jump-timothy
* Install WireGuard client on traveler-timothy
* Configure firewalls
  * traveler-timothy (WAN) and jump-timothy (DMZ) need to communicate due to VPN tunnel (edge01-timothy)
  * jump-timothy (DMZ) needs to communicate with mgmt02-timothy (MGMT) which has the LAN separating them (fw-mgmt-timothy)

## 1. Install WireGuard Server on jump-timothy

Source: https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-22-04

### Installation

jump-timothy needs WAN access to download WireGuard. Edit edge01 to allow this:

```
set firewall name DMZ-to-WAN rule 10 action accept
set firewall name DMZ-to-WAN rule 10 description "jump download from WAN"
set firewall name DMZ-to-WAN rule 10 source address 172.16.50.4
commit
save
```

Back on jump-timothy, install WireGuard:

```
sudo apt update
sudo apt install wireguard
```

I need to generate a key pair for the server. First, I will create the private key and restrict its permissions.

```
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
```

Next, create the corresponding public key:

```
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key
```

![image](https://user-images.githubusercontent.com/89802481/229323185-8ecf81be-8deb-4703-9fce-a5e8f3c778be.png)

### Configuration

The WireGuard server will need a range of private IPv4 addresses to communicate with VPN clients. To follow the tutorial, I'll be using the ``10.8.0.0/24`` range of IPs. The address for the WireGuard server will be ``10.8.0.1``. I then created a configuration file and added the specified lines to it:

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

To route a WireGuard client's traffic through the WireGuard server, I will need to configure IP forwarding. Edit the following file with the following lines:

```
sudo nano /etc/sysctl.conf
```

```
## Add to /etc/sysctl.conf:
net.ipv4.ip_forward=1
```

#### WireGuard Server Firewall

Add the following lines of firewall rules to the file in accordance with the guide.

```
sudo nano /etc/wireguard/wg0.conf
```

```
PostUp = ufw route allow in on wg0 out on ens160
PostUp = iptables -t nat -I POSTROUTING -o ens160 -j MASQUERADE
PreDown = ufw route delete allow in on wg0 out on ens160
PreDown = iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
```

The above lines allow IPv4 traffic received on the virtual ``wg0`` interface to be forwarded to the physical ``ens160`` interface, as well as masqueraded to make the traffic's origin appear to be from the server's physical interface address.

Update edge01's firewall rules to allow inbound connections to port 51820 (WireGuard) on jump-timothy:

```
set firewall name WAN-to-DMZ rule 30 action accept
set firewall name WAN-to-DMZ rule 30 description "Allow Wireguard traffic to jump-timothy"
set firewall name WAN-to-DMZ rule 30 destination address 172.16.50.4
set firewall name WAN-to-DMZ rule 30 destination port 51820
set firewall name WAN-to-DMZ rule 30 protocol udp
commit
save
```

* Note to self that I may need to allow RDP traffic from the WAN to jump-timothy soon for Tanisha

#### Starting WireGuard Service

```
sudo systemctl enable wg-quick@wg0.service
sudo systemctl start wg-quick@wg0.service
sudo systemctl status wg-quick@wg0.service
```

![image](https://user-images.githubusercontent.com/89802481/229367433-288a4958-4ed7-4d32-a453-9b45ab7dd869.png)

### Summary

Thus far, WireGuard has been installed on jump-timothy and its local firewall has been configured to forward traffic destined to the virtual VPN interface to the physical network interface. edge01-timothy was also configured to allow WireGuard traffic from the WAN to jump-timothy on the DMZ.

## 2. Install Wireguard Client on traveler-timothy

Sources: 
* https://serversideup.net/how-to-configure-a-wireguard-windows-10-vpn-client/
* https://fabianlee.org/2021/05/30/ubuntu-wireguard-vpn-for-ubuntu-servers-with-a-windows-client/

### Installation

Download the WireGuard client installer for Windows 10 [here](https://www.wireguard.com/install/). Once it's installed, the GUI will automatically open. Select the drop-down arrow of 'Add Tunnel' then 'Add empty tunnel'. Here we will be creating the tunnel that Tanisha will use to gain access to the network.

![image](https://user-images.githubusercontent.com/89802481/229367635-573d5872-1496-4be8-9fce-f2ccb188bf48.png)

A new key pair will be created.

![image](https://user-images.githubusercontent.com/89802481/229367850-1c343a8a-3ef2-4ab4-8841-d63772e30866.png)

### Configuration

Before I can continue, traveler-timothy on the WAN needs a way to access jump-timothy's WireGuard server, so I will make any traffic destined to port 51820, WireGuard's port, be sent to jump-timothy. Without these vital configurations, there would be no way that Tanisha could access the WireGuard server. Note to self: if anyone on the WAN needs connecting to internal resources, always consider port forwarding. **DON'T FORGET!** This took me ages to remember with this lab.

```
set nat destination rule 30 description "Tanisha to jump-timothy"
set nat destination rule 30 destination port 51820
set nat destination rule 30 inbound-interface eth0
set nat destination rule 30 protocol udp
set nat destination rule 30 translation address 172.16.50.4
set nat destination rule 30 translation port 51820
```

The client's WireGuard configuration within the GUI needs to be edited to establish a connection to jump-timothy. Ensure that the server's public key is specified under the ``[Peer]`` section. Edit the tunnel in the Wireguard GUI and add the following lines:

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

The ``Address`` field is a unique IP address on the ``10.8.0.0/24`` VPN subnet so it can communicate with the VPN server at ``10.8.0.1``.

The ``AllowedIPs`` field specifies what destination address is allowed to be routed through the VPN server, in this case mgmt02-timothy's IP.

The ``Endpoint`` field specifies the public address (not virtual VPN address) of the WireGuard server, jump-timothy. Note that the IP is that of edge01's WAN adapter due to port forwarding.

### Summary:

At this stage, I have installed and configured WireGuard on traveler-timothy so that any traffic destined for mgmt02-timothy is sent through the VPN tunnel to jump-timothy and forwarded onward. 

Note from future Me: I also discovered the cause of my future errors by adding NAT destination rules and port forwarding jump-timothy. I also changed the IP in the client configuration accordingly, from jump's real IP to edge01's public IP.

## 3. WireGuard Client and Server Communication

The WireGuard client's public key now needs to be added to jump-timothy. On jump:

``sudo wg set wg0 peer 7g5FzFBvZVWCipkbUvVHoUtZurUxfbZJ/eNk5pBf12g= allowed-ips 10.8.0.2``

Check the status of the tunnel with ``sudo wg``

![image](https://user-images.githubusercontent.com/89802481/229369757-1be1867e-88e0-4ac3-a511-2b32e449342d.png)

All data destined for mgmt02-timothy (172.16.200.11) on the MGMT segment from traveler-timothy will be routed via the WireGuard server on jump-timothy. But first, jump-timothy on the DMZ needs to communicate with mgmt02 on the MGMT segment via RDP, as specified in the above list of goals. The LAN is in between these two network segments.

On edge01:

```
set firewall name DMZ-to-LAN rule 30 action accept
set firewall name DMZ-to-LAN rule 30 description "jump to mgmt02 (MGMT)"
set firewall name DMZ-to-LAN rule 30 destination address 172.16.200.11
set firewall name DMZ-to-LAN rule 30 source address 172.16.50.4
set firewall name DMZ-to-LAN rule 30 destination port 3389
set firewall name DMZ-to-LAN rule 30 protocol tcp
commit 
save
```

Then make sure the WireGuard tunnel can be activated on traveler-timothy within the GUI.

![image](https://user-images.githubusercontent.com/89802481/229371882-11fb7254-0a12-44d6-8e10-4bd86b154a91.png)

### Summary

This is the last of the configuration that needs to be done for traveler-timothy to access mgmt02 via a VPN. In this last step, I configured edge01 to allow RDP traffic from the DMZ to the LAN (it was already configured from the LAN to MGMT due to the last lab). Then I activated the WireGuard tunnel which should successfully allow traffic bound for mgmt02 to be forwarded via jump.

## Success

![image](https://user-images.githubusercontent.com/89802481/229379707-3fd1ec29-3fb4-4b44-9297-424511802510.png)

![image](https://user-images.githubusercontent.com/89802481/229379718-8b2a6513-d0e8-4cf4-b2e0-87cf4c2017b2.png)

Hallelujah

## Troubleshooting

At this point, an RDP session would not work after all of the above configuration. 

Within the WireGuard GUI, data was being sent out from traveler-timothy but not being received by jump or mgmt02. I noticed that the guide I followed had the peer's ``Endpoint`` field configured to include the WireGuard port ``51820`` when communicating with the server. However the port for the actual tunnel connection was randomized and changed every time I activated/deactivated the tunnel. This may mean that the WireGuard tunnel between traveler and jump was using a randomized port while the peer needed to communicate with the server specifically on port 51820, so I specified the correct port with the ``ListenPort`` field.

It still was not working. Upon reading the guide comments, I noticed that I can specify ``AllowedIPs`` from within the server configuration file which was not mentioned in the guide. I added the following lines to the ``/etc/wireguard/wg0.conf`` file to allow traveler-timothy and then restarted the Wireguard service on the server.

```
[Peer]
AllowedIPs = 10.8.0.2/32
```

![image](https://user-images.githubusercontent.com/89802481/229379363-acf0ad71-fcb4-49e9-b7c1-54d58086d81c.png)

The client's public key will appear after restarting the service.

It was still not working so I checked and updated the local firewalls of traveler-timothy and jump-timothy, making sure that port 51820 was allowed.

But lastly, I discovered that I had forgotten to port forward jump-timothy to the WAN. Meaning that Tanisha/traveler's WireGuard traffic destined for mgmt02 had nowhere to go. All changes are put in the necessary places in the above documentation.