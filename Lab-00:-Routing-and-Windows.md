# Routing and Windows

## Summary 

In this lab, I built a (virtual) small enterprise network by configuring multiple VMWare vSphere virtual machines, such as a Windows 10 workstation, pfSense firewall, and Windows Server Core and Server 2019 machines. I also installed and configured an Active Directory domain The firewall is the gateway between the Windows 10 workstation's local-area network and a wide-area network. Log in to vSphere with cyber.local credentials at [vcenter02.cyber.local](https://vcenter02.cyber.local/). Note that the provided virtual machines were untouched prior to beginning the lab.

![image](https://user-images.githubusercontent.com/89802481/212734382-127c8c97-6636-48da-b567-8fbe02099e78.png)

## pfSense Firewall

The firewall needs two network adapters to access both the WAN and LAN. A second adapter can be added  via vSphere settings. Ensure that one adapter is configured for the WAN and the other for the LAN, as shown below.

![image](https://user-images.githubusercontent.com/89802481/212729238-92ba06c2-39d7-44f1-b394-1464737e2fed.png)

### Log-in Credentials

* **User: admin**

* **Pass: pfsense**

### Adapters

* **em0: 10.0.17.117/24** 

* **em1: 10.0.5.2/24**

![image](https://user-images.githubusercontent.com/89802481/212731308-67036805-9162-48b1-81ef-7895c98754ae.png)

For the WAN, the upstream gateway address is 10.0.17.2. When asked about using HTTP for the webConfigurator protocol, select yes, as this protocol determines how to access the firewall via a browser.

![image](https://user-images.githubusercontent.com/89802481/212731776-e91e051c-248f-4a1e-a0f6-66a70bab3090.png)

We are also not using DHCP or IPv6 on the firewall so these prompts can be denied.

![image](https://user-images.githubusercontent.com/89802481/212731996-a52386f7-8500-4291-b45f-6f8877ed857c.png)

To finalize the configuration, firewall settings need to be accessed through a browser. But before we can do that, a client workstation needs to be configured with a working browser.

## Windows 10 Workstation

### Default Credentials

* **User: champuser**

* **Pass: Ch@mpl@1n!22**

Within vSphere, configure the network adapter for the LAN. 





