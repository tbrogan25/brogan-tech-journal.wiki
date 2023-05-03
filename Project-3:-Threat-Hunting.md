# Project 3: Threat Hunting w/ APT32

> Document any client modifications (example, enabling powershell logging), agent deployment and configuration, server monitoring configuration. 

## 1.1 Threat Actor

> Introduce your threat actor and the specific TTPs you are looking for. Who are they and what is their attribution and motivation. Provide an overview of a specific incident attributed to this attacker. 

### Overview: 

The threat group APT32 is believed to operate out of Vietnam and has been linked to a range of cyber espionage campaigns targeting various industries, including automotive, government, human rights, and media organizations. APT32's primary motivation is believed to be espionage, stealing sensitive information from their targets to support Vietnam's economic and national security interests. APT32 is known for using the following TTPs to compromise their targets:

### TTPs:

* PowerShell tools, one-liners, scripts used as backdoors are downloaded from Google Drive, which connects back to a C&C server
* Scheduled tasks are used to achieve persistence by executing the aforementioned PowerShell script
* Create a Registry run key or startup folders to execute PowerShell scripts on startup
* Clearing event log entries

### Incident:

In 2020, APT32 was discovered carrying out a cyber espionage campaign targeting several foreign organizations, including the government of Laos, a neighboring country of Vietnam. Laos is a member of the Association of Southeast Asian Nations (ASEAN) and has close ties with China. APT32 has previously been linked to attacks targeting ASEAN member countries and has been accused of carrying out cyber espionage campaigns on behalf of the Vietnamese government against China. It's possible that APT32 targeted Laos to gather information about the country's relationship with China and to advance Vietnam's interests in the region. 

The attack, which was dubbed "Operation SignSight," involved the use of various TTPs, including PowerShell scripts, scheduled tasks, and registry run keys.

APT32 used PowerShell scripts to establish persistence on the targeted systems. The group would use the scripts to create scheduled tasks that would execute the scripts at specific times or intervals. The scripts were designed to connect to command and control servers controlled by the group, allowing them to exfiltrate sensitive data.

To ensure that the scripts would execute on startup, APT32 also created registry run keys. These keys would execute the PowerShell scripts as soon as the system was started, providing the group with continuous access to the compromised systems.
To cover their tracks, APT32 also cleared event log entries related to the execution of the PowerShell scripts. This made it difficult for the victims to detect the group's activities and trace them back to APT32.

## 1.2 Actor Activity

> Create the conditions that generate the telemetry that are associated with at least three of your TTPs. This could be logs, active processes, strange use of powershell, files, callouts to specific IPs or DNS ,hashes etc…

### Narrative

My virtual network environment that I have built throughout the semester belongs to the Laotian government. The threat group APT32 aims to gain access to sensitive information about the government's political and economic activities with China. They have discovered the presence of the network, however, the Laotian government is not oblivious to cyber threats. 

They use a SIEM called Wazuh, a dashboardable security platform used for viewing event logs and potential indicators of compromise, to monitor their workstations. ``wks01-timothy`` is a Windows 10 workstation and Wazuh agent on the government LAN, and thus reports data to the local Wazuh server. APT32 has set their sights on this workstation because it is known that a specific employee uses their work email address on it.

They will send a spearphishing email that can download a PowerShell script onto ``wks01-timothy,`` which will then create both a scheduled task and a registry run key that executes it upon startup. It also clears the event logs of the script running as to make it difficult for detection.

### TTPs in Action

The following actions adhere to typical APT32 tactics, techniques, and procedures, which I will use to generate the proper detection telemetry:

#### 1. Phishing Email

![image](https://user-images.githubusercontent.com/89802481/233874459-e9d138fc-7cac-438b-ae06-a408ea5bc616.png)

#### 2. PowerShell Script

The scripts, ``logon.ps1`` and ``payload.ps1``, will be downloaded from a phishing email received on ``wks01-timothy``. Once downloaded, ``logon.ps1`` will create a registry run key and schedule a task to execute the ``payload.ps1`` file upon user logon. Because this project's scope entails simply detecting the TTPs of an attack group, I have not actually created a malicious payload that will be executed upon each logon. Instead, the ``payload.ps1`` file will just write all running processes to a file. 

##### ``logon.ps1``

```
# Creates registry run key to execute payload upon logon
$scriptPath = "C:\Users\Tim\Documents\payload.ps1"
$regPath = "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run"
$regName = "Innocent Registry Entry"
reg add $regPath /v $regName /t REG_SZ /d $scriptPath

# Schedules a task to run the test.ps1 script at logon, regardless of power state
$action = New-ScheduledTaskAction -Execute 'Powershell.exe' -Argument '-ExecutionPolicy Bypass -File "C:\Users\Tim\Documents\payload.ps1"'
$trigger = New-ScheduledTaskTrigger -AtLogOn
$settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -Priority 4
Register-ScheduledTask -Action $action -Trigger $trigger -TaskName "Innocent Scheduled Task" -Settings $settings -RunLevel Highest
```

##### ``payload.ps1``

```
Get-Process | Out-File -FilePath C:\Users\Tim\Documents\processes.txt
```

Successful run of the ``logon.ps1`` file:

![image](https://user-images.githubusercontent.com/89802481/233871973-2180055f-0e3f-4a5b-8925-e8f9ef0b743a.png)

Successful creation of the ``processes.txt`` file after logon:

![image](https://user-images.githubusercontent.com/89802481/233872297-fa52eadc-e568-4547-b345-e2423859c36f.png)

#### 3. Registry Run Key 

The creation of a registry run key that executes the ``payload.ps1`` file upon user logon:

![image](https://user-images.githubusercontent.com/89802481/233871896-f85b8efb-4e1c-4ae4-b160-2320e1a54d0c.png)

#### 4. Scheduled Tasks

The creation of a scheduled task that executes the ``payload.ps1`` file upon user logon:

![image](https://user-images.githubusercontent.com/89802481/233872065-fa127d35-1a65-4926-9a72-52f979caabb9.png)



## 1.3 Detect

> Use your chosen detection tools to identify the host, process, file or activity that flags activity by your chosen threat actor. Dashboards in Wazuh or your selected SIEM are encouraged, alternatively, canned queries with your conditions are fine too.

### Wazuh Configuration

``wks01-timothy`` is a Wazuh agent, so the following implementation and configurations will be made to detect the most crucial TTP of APT32.

#### 1. Detecting PowerShell Scripts

I will use Wazuh to monitor for the execution of PowerShell scripts. Because the aforementioned malicious scripts would have been automatically downloaded and executed in this scenario, I need to first generate logs that correspond with PowerShell script execution, then transfer those to Wazuh.

First, I enabled PowerShell Script Block Logging and Module Logging, both of which are GPO settings that produces logs for each line of code that is executed. This means that, once enabled, all PowerShell commands that I type or execute should generate an individual log.

Enabled Block Logging:

![image](https://user-images.githubusercontent.com/89802481/234958379-961d5a71-1b87-4085-b0ef-f93c7b2980bd.png)

Enabled Module Logging:

![image](https://user-images.githubusercontent.com/89802481/234958562-30c13e63-1800-4681-abca-a0398253b4a5.png)

Once these were both enabled, logs would appear in Event Viewer under ``Applications and Services Logs > Windows PowerShell``. 

Logs appearing in Event Viewer:

![image](https://user-images.githubusercontent.com/89802481/234958207-8721eeec-e62a-445c-a2a4-a5eb185c621a.png)

Next, I needed to get these logs from the local ``wks01-timothy`` machine to the Wazuh dashboard. The ``wks01`` machine is part of the ``windows`` agent group, so I edited the ``agent.conf`` file in the Wazuh dashboard to look for the PowerShell event logs in a specific location.

Editing agent.conf for wks01-timothy's group:

![image](https://user-images.githubusercontent.com/89802481/234959457-7547efad-92cd-42ec-beb2-e6c08e0b861f.png)

Next, I added rules to the ``local_rules.xml`` file on the Wazuh server. These four rules create different headers or names for each log that correspond to their relevance, including:

* ``PowerShell Information EventLog``
* ``PowerShell Warning EventLog``
* ``PowerShell Error EventLog``
* ``PowerShell Critical EventLog``

Editing rules:

![image](https://user-images.githubusercontent.com/89802481/234962362-11a63ae5-ff56-4c03-91a3-6d193e365d3f.png)

Lastly, I needed to edit the Wazuh server's ``ossec.conf`` file and also point it to the location of the logs.

Editing Wazuh server configuration:

![image](https://user-images.githubusercontent.com/89802481/234952937-9fd8b290-284d-4e6d-b174-1da1abd3bde6.png)

I then restarted the ``wazuh-manager`` service.

``systemctl restart wazuh-manager``

Now when I enter a command into a PowerShell terminal on ``wks01``, it appears in Wazuh as an event log containing the contents of the same command.

![image](https://user-images.githubusercontent.com/89802481/236043208-74949264-0660-44a3-968f-dfbda46c21a5.png)

![image](https://user-images.githubusercontent.com/89802481/236043333-a4704ccc-9cd5-475e-be7f-f954d79a4665.png)


## 1.4 Roles and Responsibilities

> Lastly, If you were on a team, discuss who did what and any difficulties encountered in the project.

I was not on a team. However, some of the difficulties I faced were:

* Generating PowerShell logs. The ``Turn on Module Logging`` GPO was required to generate the logs, but most online guides only detailed enabling the first ``Turn on PowerShell Script Block Logging`` setting. I found the solution by messing around with the similar GPO settings in the same subfolder.

* Understanding the relationship between the Wazuh agent and server regarding the rules and location of the logs was initially confusing to me. It was hard to wrap my head around: should these config files be edited on the server or agent, or both? Where are the rules being implemented physically? After experimenting with the project, I was able to understand the process more.

## Sources
https://www.mandiant.com/resources/blog/cyber-espionage-apt32
https://subscription.packtpub.com/book/security/9781800202092/11/ch11lvl1sec58/exercise-2-using-wazuh-to-add-powershell-script-block-logging
https://pentestlab.blog/2019/10/01/persistence-registry-run-keys/
https://www.lifewire.com/windows-registry-2625992
https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg-add
https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-value-types
https://www.youtube.com/watch?v=iWOzDs4euG4