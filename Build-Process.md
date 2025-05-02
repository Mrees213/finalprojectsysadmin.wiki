This article documents our build process as a team for SYS-265, as required for the final project.

NOTE: Hostnames are set as per their _lowercase_ abbreviation + `-sentinels`. For example:

* `w1-sentinels`
* `dc1-sentinels`
* `mgmt1-sentinels`

These machines were cited by the part before the dash, but after this point, I will describe the full hostname and how it was set.

Except for util, whose hostname is just `util`.

# Milestone 1

## IP Addresses and Local Users - done by Daniel Milliren

The first step was assigning IP addresses. The list of IP assignments for this project can be found [here](https://github.com/Mrees213/finalprojectsysadmin/wiki/IP-assignments).

All machines in this project are listed _by their hostname_.

For mgmt1-sentinels, w1-sentinels, and w2-sentinels:

* Right-click on the network icon and select `Open Network & Internet Settings`.
* Click `Change Adapter Options` from the window that pops up.
* Right-click `Ethernet0` and click `Properties`.
* From here, assign the IP.
* Right-click `This PC` in File Explorer and click `Properties > Computer name, domain, and workgroup settings > Change Settings`, then click `Computer Name > Change...` in the window that pops up.
* From there, change the `Computer name:` field to set the host name.

mgmt1-sentinels has the permanent IP of 172.16.1.14. w1-sentinels and w2-sentinels were given the following temporary static IP addresses prior to the setup of DHCP:

* w1-sentinels received 172.16.1.100.
* w2-sentinels received 172.16.1.100.

All three of the above Windows VMs had their subnet mask set to 255.255.255.0, and all of them had 172.16.1.12 as their primary DNS and 172.16.1.13 as their secondary DNS.

For dc1-sentinels and dc2-sentinels:

* Log in to the machine.
* Run `sconfig`.
* Type `8` for Network Settings and hit Enter.
* Type `1` for the only interface available and hit Enter.
* Type `1` and hit Enter to change the adapter address and set it.
* Type `2` and hit Enter to change the adapter's DNS address and set it.
* Type `4` and hit Enter to return to sconfig's main menu.

dc1-sentinels has the IP address 172.16.1.12 and dc2-sentinels has the IP address 172.16.1.13. Both have a subnet mask of 255.255.255.0.

Next is assigning local administrators.

On w1-sentinels, w2-sentinels, and mgmt1-sentinels:

* In the start menu's search bar, search and run `lusrmgr.msc`.
* Double-click the `Users` folder in lusrmgr.
* Right click on the window that shows the users and click the `New User...` option.
* For my own local accounts, I unchecked `User must change password at next logon` so that my password does not have to be changed on future logins.
* For Derek and Morgan's local accounts, I checked `User must change password at next logon` so that their passwords have to be changed upon logging in. I gave separate initial passwords for each machine.

I then sent Derek and Morgan their local admin credentials for each machine.

dc1, as the primary domain controller, is an exception to this rule: The _unnamed Administrator_ on the first domain controller becomes the unnamed Administrator of _the entire domain_. More on that in the next section.

## Promoting dc1-sentinels to domain controller - done by Daniel Milliren

As the unnamed Administrator, I ran the following in order:

1. `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`
2. `Install-ADDSForest -DomainName sentinels.local`

## Managing dc1

As my named local admin account on mgmt1, I did the following:

1. Upon right-clicking `This PC` in File Explorer, I went into `Properties > Computer name, domain, and workgroup settings > Change settings...`
2. In the new window, I clicked `Change...` under the `Computer Name` tab.
3. A second new window pops up, under which I select `Domain:` in the `Member of` section.
4. I typed `sentinels.local` into the `Domain:` field.
5. I then restarted mgmt1 when prompted to do so.

This joined mgmt1 to the domain. I needed to do this first so as to minimize usage of the unnamed domain administrator, since I am creating the named domain users from mgmt1.

Upon restart, I logged into mgmt1 as `SENTINELS\Administrator` (as there is a local unnamed administrator with the username `Administrator` on mgmt1). This allowed me to do the following in Server Manager:

1. Click on `Manage > Add Roles and Features`.
2. Under `Features > Remote Server Administration Tools > Role Administration Tools`, I selected the following features:
* * `AD DS and AD LDS Tools`
* * `DHCP Server Tools`
* * `DNS Server Tools`
* * `File Services Tools`
3. Install the features.
4. Right-click `All Servers` in the sidebar and click `Add Servers`.
5. Add dc1-sentinels to the server list.

Once this is done, it is now possible for me to create the domain administrators and non-domain users for all three of us.

## Creating domain users

There are six domain users I created:

* `daniel.milliren-adm`
* `derek.aquino-adm`
* `morgan.rees-adm`
* `daniel.milliren`
* `derek.aquino`
* `morgan.rees`

I created them as follows:

1. In Server Manager, click `Tools > Active Directory Users and Computers`.
2. In the new window, go into `sentinels.local > Users`.
3. Right-click `sentinels.local > Users` and click `New > User` in the right-click menu.
4. Rules for who has to change password at next logon are identical to before:
* * Uncheck `User must change password at next logon` for myself.
* * Check `User must change password at next logon` for Derek and Morgan.
5. Add the accounts ending in `-adm` to the `Domain Admins` group.

## **PowerShell method for DNS configuration - done by Derek Aquino**
//For Windows machines, you can also use PowerShell to configure DNS settings:
<br>
**To view current DNS server configuration**
<br>
Get-DnsClientServerAddress

**To view DNS configuration for a specific network interface**
<br>
Get-DnsClientServerAddress -InterfaceIndex 5
<br>
**To set the DNS servers (pointing to domain controllers)**
<br>
Set-DnsClientServerAddress -InterfaceIndex 5 -ServerAddresses 172.16.1.12,172.16.1.13
<br>
<br>
//Adding the computers to our domain
<br>
**This will add the computer to the domain name listed below and it will prompt the user for the password and then force restart once successful.**
<br>
Add-Computer -DomainName "sentinels.local" -Credential (Get-Credential) -Restart
<br>
<br>
**Checking what domain the current computer is on**
<br>
systeminfo | findstr /B /C:"Domain"

## Redundant ADDS - Done by Daniel Milliren

According to ["Implementing Redundancy to Prevent Active Directory Failures"](https://reintech.io/blog/implementing-redundancy-active-directory) by Arthur C. Codex for _ReIntech Media_, it should be possible to create a redundant domain controller by running the following command on dc2-sentinels:

```powershell
Install-ADDSDomainController -NoGlobalCatalog:$false -CreateDnsDelegation:$false -Credential (Get-Credential) -CriticalReplicationOnly:$false -DatabasePath "C:\Windows\NTDS" -DomainName "sentinel.local" -InstallDns:$true -LogPath "C:\Windows\NTDS" -NoRebootOnCompletion:$false -SiteName "Default-First-Site-Name" -SysvolPath "C:\Windows\SYSVOL" -Force:$true
```

However, this didn't work, with `Install-ADDSDomainController` in particular being unrecognized by dc2. Therefore, I tried to set this up manually in Server Manager instead.

The steps for this, according to _Radish Logic_'s article ["Adding a Secondary Active Directory Domain Controller on Windows Server 2016"](https://www.radishlogic.com/windows/adding-a-secondary-active-directory-domain-controller-on-windows-server-2016/), are as follows:

1. Go into `Manage > Add Roles and Features`, then select `dc2-sentinels` after adding it to the All Servers menu.
* * Those wondering how to add a server can go see the *Managing dc1* section for more information.
2. Go add the AD roles and features (same ones as the ones used for dc1).
3. In the post-install configuration window (indicated with a notification under the flag icon), the options under Post-Deployment Configuration should be as follows:
* * `Add a domain controller to an existing domain` is checked
* * `Domain:` field should match the domain name
* * Click the `Change...` button and supply the credentials of a domain admin.
4. On the next step, make sure the following capabilities are checked:
* * `Domain Name System (DNS) Server`
* * `Global Catalog (GC)`
5. Set the DSRM password.
6. Under the `Additional Options` step, make sure it's replicating from dc1.
7. Keep clicking `Next` until you reach the `Prerequisites Check` step.
8. Once reaching the `Prerequisites Check` step, hit `Install`.

Since Derek already set the DNS servers to have each other as alternate DNS servers, dc2 should now be a redundant ADDS. Now, as per _Radish Logic_'s instructions, set the alternate DNS IP for the interface for the client machines w1, w2, and mgmt1 to 172.16.1.13.

## Troubleshooting dc2 - done by Daniel Milliren, currently in progress

First, I used _Windows OS Hub_'s article titled ["Add an Additional Domain Controller to an Existing AD Domain"](https://woshub.com/add-domain-controller-existing-ad-domain/) to find some lead on troubleshooting DC2, because it's clear that DC2 is not allowing logons.

I ran `repadmin /replsummary` on both computers, and I got AD replication error 8524 in the output. That's a problem.

AD replication error 8524 is a _catch-all_ error for DNS issues, according to [Microsoft Learn](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/replication-error-8524). This means that some resolution is failing. Indeed, when I pinged mgmt1 from dc1, mgmt1 didn't respond, but when I pinged dc1 from mgmt1, dc1 did respond. This is bizarre, to say the least.

The next step was running `DCDIAG /TEST:DNS`, which showed an issue with the records, primarily on DC1's end. Microsoft Learn's article recommended the following steps, which I did:

1. Run `repadmin /showrepl dc1-sentinel.sentinel.local` on dc1.
2. Run `repadmin /showrepl dc2-sentinel.sentinel.local` on dc2.
3. If there is a mismatch between the Object GUIDs, then one of the domain controllers has a stale NTDS settings object, which is the one that was created earlier. The NTDS settings objects to check can be found in `Active Directory Sites and Services > Sites > Default-Site-First-Name > Servers > DC1-SENTINELS` and `Active Directory Sites and Services > Sites > Default-Site-First-Name > Servers > DC2-SENTINELS`.

The article recommended me to delete the NTDS settings object that was created earlier. One problem: _The NTDS settings object is the object that represents a Domain Controller in Active Directory_, meaning that this amounted to improper uninstallation of the ADDS role from dc1. I have to remove it via Server Manager and then reinstall ADDS.

The way to do this requires me to first _demote_ dc1. [According to Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/demoting-domain-controllers-and-domains--level-200-), the process for this can be summed up as follows:

1. Go into `Tools > Remove Roles and Features... > Server Selection` and select dc1.
2. Go into `Server Roles` and uncheck `Active Directory Domain Services`.
3. This will show a popup. Remove the management tools from dc1-sentinels.
4. Another popup will show, displaying "Validation Results". Click the `Demote this domain controller` link.
5. Yet another popup will show, asking for credentials. Press the `Change...` button and enter your domain admin credentials. Hit `Next` after this.
6. Check `Proceed with removal` and hit `Next`.
7. Set the local administrator password and write it down. You'll need it to reinstall AD.
8. Hit `Next` and then `Demote`.

Now, redundant ADDS is a primary-primary setup. Replication is a two-way street, not a one-way street. This is why redundancy works for ADDS. Therefore, I can check Microsoft Learn for an alternative to the issue of "how do I make this a redundant domain controller" that I ran into last time. [This article](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-) explains that the following command will install the AD-Domain-Services role:

```powershell
Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools
```

This installs the ADDSDeployment cmdlets. Of these, the relevant cmdlet is [`Install-ADDSDomainController`](https://learn.microsoft.com/en-us/powershell/module/addsdeployment/install-addsdomaincontroller?view=windowsserver2025-ps).

I needed to first set dc1-sentinels's primary DNS to dc2-sentinels (see the *IP Addresses and Local Users* section for more information on how I did this) for the time being.

The command is as follows:

```powershell
Install-ADDSDomainController -InstallDns -DomainName "sentinels.local"
```

And boom! DC1 is reinstalled, and we have redundant ADDS.

# Milestone 2

This section is for Milestone 2's requirements.

## Redundant DHCP - done by Daniel Milliren

First, I logged into root on dhcp1-sentinels.

From here, I ran `nmtui` and changed the following:

1. Under `Edit a connection > ens192`, I changed the configuration as follows:
* * `IPv4 CONFIGURATION` is set to `Manual`.
* * `IPv6 CONFIGURATION` is set to `Disabled`.
2. Under `Edit a connection > ens192 > IPv4 CONFIGURATION > Show`, I changed the configuration as follows:
* * `Addresses` is set to 172.16.1.10/24.
* * `Gateway` is set to 172.16.1.2.
* * `DNS servers` is set to list _both_ 172.16.1.12 and 172.16.1.13.
* * `Search domains` is set to `daniel.local`.
* * `Require IPv4 addressing for this connection` is checked.
3. I changed the host name to `dhcp1-sentinels.sentinels.local` via the prompt under `Set system hostname`
4. I pressed Enter on `<OK>` to exit nmtui.

In Server Manager on mgmt1-sentinels, I did the following:

1. I clicked on `Tools > DNS`.
2. I right-clicked `DNS > dc2-sentinels.sentinels.local > Forward Lookup Zones > sentinels.local` and selected `New Host (A or AAAA)...` from the right-click menu.
3. In the new window, I configured the settings of the new record as follows:
* * `Name` is set to `dhcp1-sentinels`.
* * `IP address` is set to 172.16.1.10.
* * `Create associated pointer (PTR) record` is checked.
4. I clicked `Add Host`.

Next, I logged into root on dhcp2-sentinels.

From here, I ran `nmtui` and changed the following:

1. Under `Edit a connection > ens192`, I changed the configuration as follows:
* * `IPv4 CONFIGURATION` is set to `Manual`.
* * `IPv6 CONFIGURATION` is set to `Disabled`.
2. Under `Edit a connection > ens192 > IPv4 CONFIGURATION > Show`, I changed the configuration as follows:
* * `Addresses` is set to 172.16.1.11/24.
* * `Gateway` is set to 172.16.1.2.
* * `DNS servers` is set to list _both_ 172.16.1.12 and 172.16.1.13.
* * `Search domains` is set to `daniel.local`.
* * `Require IPv4 addressing for this connection` is checked.
3. I changed the host name to `dhcp2-sentinels.sentinels.local` via the prompt under `Set system hostname`
4. I pressed Enter on `<OK>` to exit nmtui.

In Server Manager on mgmt1-sentinels, I did the following:

1. I clicked on `Tools > DNS`.
2. I right-clicked `DNS > dc2-sentinels.sentinels.local > Forward Lookup Zones > sentinels.local` and selected `New Host (A or AAAA)...` from the right-click menu.
3. In the new window, I configured the settings of the new record as follows:
* * `Name` is set to `dhcp2-sentinels`.
* * `IP address` is set to 172.16.1.11.
* * `Create associated pointer (PTR) record` is checked.
4. I clicked `Add Host`.

On both dhcp1-sentinels and dhcp2-sentinels, I ran the following commands:

```bash
adduser daniel.milliren-loc
usermod -aG wheel daniel.milliren-loc
passwd daniel.milliren-loc
exit
```

This series of commands created my named local admin, gave it sudo permissions (the sudoer group in CentOS and Rocky Linux is `wheel`), set my password, and logged out of root.

Now it's time to install DHCP (and harden SSH).

### First Attempt at Installation of DHCP

Sources for this subsection:

* https://yourlinuxguy.com/?p=269
* https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/networking_guide/sec-dhcp-configuring-server
* https://tecadmin.net/configuring-dhcp-server-on-centos-redhat/
* https://idroot.us/how-to-install-dhcp-server-on-centos-7/

I first logged in as my named sudoer user.

Upon logging in, I first ran the following command on both dhcp1-sentinels and dhcp2-sentinels:

```bash
sudo yum update -y
sudo yum install dhcp -y
```
These didn't appear to work, which I only noticed after creating the configs. Oh well.

### What exactly is "Redundant DHCP" anyways?

This is the next step. There are two distinct functions that both dhcp1-sentinels and dhcp2-sentinels must do in order to work properly:

1. Cover the range 172.16.1.100 to 172.16.1.150
2. Perform DHCP failover

The latter requirement is the mechanism by which DHCP incorporates redundancy.

Now, as per Jeremy Pavlov's article for _YourLinuxGuy.com_ titled "How do I set up DHCP failover?" states, there has to be two configuration files: The main one will perform something called "DHCP failover", and the second configuration file must contain the rest of the dhcpd configuration. This is to ensure that the failover process _always_ happens before doing anything else.

I will base the main configuration file off of the _YourLinuxGuy.com article_. I've put the text of the `dhcp.conf` files for both VMs below. The secondary config has been renamed to `dhcpd.conf.master` to `dhcp.conf.range` for my purposes, since that's more accurate to what it's actually doing anyways. I'll draw upon the Redhat documentation for `dhcp.conf.range`.

These files were created as follows (on both machines):

```bash
cd /etc/dhcp/
sudo nano dhcp.conf
sudo nano dhcp.conf.range
```

### dhcpd.conf on dhcp1-sentinels

```
failover peer "sentinels"
{
primary;
address 172.16.1.10;
port 847;
peer address 172.16.1.11;
peer port 647;
max-response-delay 180;
mclt 1800;
split 128;
load balance max seconds 3;
}
# Range info in dhcpd.conf.range
include "/etc/dhcp/dhcpd.conf.range";
```

### dhcpd.conf on dhcp2-sentinels

```
failover peer "sentinels"
{
secondary;
address 172.16.1.11;
port 647;
peer address 172.16.1.10;
peer port 847;
max-response-delay 180;
load balance max seconds 3;
}
# Range info in dhcpd.conf.range
include "/etc/dhcp/dhcpd.conf.range";
```

### dhcpd.conf.range on both VMs

```
default-lease-time 600;
max-lease-time 7200;
option subnet-mask 255.255.255.0;
option broadcast-address 172.16.1.255;
option routers 172.16.1.2;
option domain-name-servers 172.16.1.12, 172.16.1.13;
option domain-search "sentinels.local";
subnet 172.16.1.0 netmask 255.255.255.0 {
   range 172.16.1.100 172.16.1.150;
}
```

### Enabling and starting dhcpd

To guarantee that everything works fine before restarting dhcpd, I ran the following commands on both machines:

```bash
sudo mkdir /var/lib/dhcpd/
sudo touch /var/lib/dhcpd/dhcpd.leases
```

The next step was to start and enable dhcpd by running the following commands on both machines:

```bash
sudo systemctl enable dhcpd.service
sudo systemctl start dhcpd.service
```

These last two commands didn't work, alerting me to the fact that dhcpd did not actually install. I have to do some digging to find out how I can install this. How wonderful.

Work in progress.

### Second Attempt at Installing DHCP

I found some new sources to use in combination with my previous sources:

* https://www.linuxquestions.org/questions/linux-newbie-8/install-dhcp-4175703340/
* https://computingforgeeks.com/install-and-configure-dhcp-server-on-centos-rhel-linux/

Now that I know that there is a problem, I started digging into the issue by researching it. On a thread on LinuxQuestions.org about the exact issue I ran into, I found Josphat Mutal's article on installing DHCP for _Computing for Geeks_: The `dhcp` package nearly every guide that I could find cited _does not exist_ in the repositories for yum and dnf that CentOS uses. Instead, the name of the package is actually `dhcp-server`.

I therefore ran the following command on both dhcp1-sentinels and dhcp2-sentinels:

```bash
sudo dnf install -y dhcp-server
```

Problem solved. It didn't overwrite any of my custom configs, so hooray! I re-ran the following commands on dhcp1-sentinels:

```bash
sudo systemctl enable dhcpd.service
sudo systemctl restart dhcpd.service
```

Only for an issue to show up. I ran `journalctl -xe` to find the error below bringing up a "referring pool". 

![WhatAreReferringPools](https://github.com/user-attachments/assets/672c1fb2-6fa9-4a87-8ffa-489d40d937d1)

Jeremy Pavlov's guide does mention this, and gives the syntax for a pool in Pavlov's `dhcp.conf.master` (which corresponds to my `dhcp.conf.range` thing). I've put the relevant excerpt of Pavlov's file below:

```bash
subnet 192.168.1.0 netmask 255.255.255.0
{
pool
{
failover peer "yourlinuxguy";
deny dynamic bootp clients;
range 192.168.1.50 192.168.1.100;
}
}
```

I then used `sudo nano /etc/dhcp/dhcp.conf.range` to change its contents on both machines to the following:

```bash

default-lease-time 600;
max-lease-time 7200;
option subnet-mask 255.255.255.0;
option broadcast-address 172.16.1.255;
option routers 172.16.1.2;
option domain-name-servers 172.16.1.12, 172.16.1.13;
option domain-search "sentinels.local";
subnet 172.16.1.0 netmask 255.255.255.0 {
pool
{
failover peer "sentinels";
deny dynamic bootp clients;
range 172.16.1.100 172.16.1.150;
}
}
```

I then re-ran the systemctl commands for a third time on both machines:


```bash
sudo systemctl enable dhcpd.service
sudo systemctl restart dhcpd.service
```

In doing so, I caught some typos that I made in `dhcp.conf` on dhcp2-sentinels, which I fixed, and then re-ran `sudo systemctl restart dhcpd.service` on dhcp2-sentinels. I was able to find where I made the typo by looking for the details of the error using `journalctl -xe`.

I checked to make sure everything was running after this using `sudo systemctl status dhcpd.service`. Both showed that dhcpd is running with no errors on both machines, so I consider DHCP to be fully installed and configured at this point.

However, when I tried giving the workstations DHCP addresses, it didn't work, and DHCP's logs showed this:

![dhcpdiscover_notresponding](https://github.com/user-attachments/assets/6f35c89a-c38e-421a-8538-d9e109d38afc)

In other words, DHCPDISCOVER was not working for some reason. I checked the _Computing for Geeks_ article and found that I missed the firewall configuration step. I ran the following commands on both VMs, copied from that aforementioned article:

```bash
sudo firewall-cmd --add-service=dhcp --permanent 
sudo firewall-cmd --reload
```

This still didn't fix the problem. The workstations had no DNS or IP, so I went troubleshooting.

### Configuring the Workstations to use DHCP

I logged into both w1-sentinels and w2-sentinels as my domain admin account. I first right-clicked on the ![network_icon](https://github.com/user-attachments/assets/bb63341b-126e-451a-8f69-070733ce182e) icon and clicked `Open Network & Internet Settings`. From there, I went into `Change adapter options` and right-clicked `Ethernet0`. Under `Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties`, I checked `Obtain an IP address automatically` and `Obtain DNS server addresses automatically`.

### Troubleshooting DHCP

I decided to look up the error, and here is what I found.

There were two sources in English that I found that served as general guides to troubleshooting DHCP. However, they don't mention the specific error I'm dealing with, so they'd be hard to use.

Sources in English:

* https://community.fortinet.com/t5/FortiNAC/Technical-Tip-DHCP-service-running-but-isolated-hosts-do-not-get/ta-p/196090
* https://www.redhat.com/en/blog/troubleshoot-network-dhcp-configuration

The process of troubleshooting dhcpd when this particular error occurs is... _complicated_. The process of troubleshooting is ridiculously difficult. I have struggled to find English-language articles on this particular error. However, I've been studying Japanese for some time now, and there were two sources in Japanese that _appear_ to provide possible solutions:

* https://www.web-dev-qa-db-ja.com/ja/linux/iscdhcp%E3%81%8C%E3%83%94%E3%82%A2%E9%96%93%E3%81%AE%E3%83%AA%E3%83%BC%E3%82%B9%E3%81%AE%E5%90%8C%E6%9C%9F%E3%81%AB%E5%A4%B1%E6%95%97%E3%81%99%E3%82%8B/960519804/
* https://kawawa.hatenablog.com/entry/2020/12/11/160511

While these pages are in fairly advanced Japanese (and hence I will be using the online English-Japanese dictionary [Jisho](https://jisho.org/) to look up words where necessary), I can try to make some sense of them.

Let's start with the more promising of the two:

#### 「ISCDHCPがピア間のリースの同期に失敗する」on web-dev-qa-db-ja.com

The original post largely shows configuration files and logs similar to the ones I used. The part I care about here is written by "Zeke Uveges", who wrote the following in Japanese:

> 私は以前にこの問題に遭遇しました。私にとっては、両方のサーバーのポート647/tcpをブロックするファイアウォールでした。各サーバーで以下を実行したところ、問題は解決しました。
> 
> ```bash
> firewall-cmd --add-port=647/tcp --permanent
> firewall-cmd --reload
> ```
> 
> その後、dhcpdサービスを再起動します。

I've put some word breaks in and gloss all of the lemmas, save for common particles, inflections, and forms of する (to do) and です (formal copula). Words are separated by spaces, and distinct morphemes within a word are separated by interpuncts. Also note that I am not fluent in Japanese: Even though I know some of that language, 私は日本語を上手ではない。I am using [Jisho](https://jisho.org/) to look up each word individually, then linking to that word's page on Jisho to show the translation of that word.　

> [私](https://jisho.org/word/%E7%A7%81)・は　[以前](https://jisho.org/search/%E4%BB%A5%E5%89%8D)・に　[この](https://jisho.org/word/%E6%AD%A4%E3%81%AE)　[問題](https://jisho.org/word/%E5%95%8F%E9%A1%8C)・に　[遭遇](https://jisho.org/word/%E9%81%AD%E9%81%87)・しました。[私](https://jisho.org/word/%E7%A7%81)・[にとって](https://jisho.org/word/%E3%81%AB%E5%8F%96%E3%81%A3%E3%81%A6)・は、　[両方](https://jisho.org/word/%E4%B8%A1%E6%96%B9)・の　[サーバー](https://jisho.org/word/%E3%82%B5%E3%83%BC%E3%83%90)・の　[ポート](https://jisho.org/word/%E3%83%9D%E3%83%BC%E3%83%88)・647/tcp・を　[ブロック](https://jisho.org/word/%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF)・する　[ファイアウォール](https://jisho.org/word/%E3%83%95%E3%82%A1%E3%82%A4%E3%82%A2%E3%82%A6%E3%82%A9%E3%83%BC%E3%83%AB)　でした。[各](https://jisho.org/word/%E5%90%84)・[サーバー](https://jisho.org/word/%E3%82%B5%E3%83%BC%E3%83%90)・で　[以下](https://jisho.org/word/%E4%BB%A5%E4%B8%8B)・を　[実行](https://jisho.org/word/%E5%AE%9F%E8%A1%8C)・した　[ところ](https://jisho.org/word/%E6%89%80)、　[問題](https://jisho.org/word/%E5%95%8F%E9%A1%8C)・は　[解決](https://jisho.org/word/%E8%A7%A3%E6%B1%BA)・しました。
> 
> ```bash
> firewall-cmd --add-port=647/tcp --permanent
> firewall-cmd --reload
> ```
>
> [その後](https://jisho.org/search/%E3%81%9D%E3%81%AE%E5%BE%8C)、　dhcpd・[サービス](https://jisho.org/word/%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9)・を　[再起動](https://jisho.org/word/%E5%86%8D%E8%B5%B7%E5%8B%95)・します。

Okay, so now we have a way of knowing which words mean what. Here's my translation (again, relying on Jisho to know what the words mean):

> I've previously ran into this question myself. As far as I'm concerned, the firewall blocked port 647/tcp on both servers. On each server, run the following:
>
> ```bash
> firewall-cmd --add-port=647/tcp --permanent
> firewall-cmd --reload
> ```
>
> After that, restart the dhcpd service.

In short, I have to turn on the ports that I've listed in my own dhcpd configs. These ports are 847/tcp and 647/tcp. The commands I ran on both dhcp1-sentinels and dhcp2-sentinels as my named domain admin are as follows:

```bash
sudo -i
firewall-cmd --add-port=647/tcp --permanent
firewall-cmd --add-port=847/tcp --permanent
firewall-cmd --reload
systemctl restart dhcpd.service
exit
```

In other words, I elevated myself to a root shell on both machines, then unblocked both of the ports associated with my configuration, then reloaded the firewall config, then restarted dhcpd, and finally exited the root shell.

The result? When I turned w1-sentinels and w2-sentinels on, they now had their IP addresses assigned by the DHCP servers instead of using APIPA!

## Fixing Ansible - done by Daniel Milliren

Well, after doing all of my work for the DHCP servers, Derek informed me that he couldn't get Ansible working and that he was going "backwards" in his progress on setting up SSH. When I checked, he had been trying to passwordless SSH into the _domain controllers_ via `ssh-copy-id` and installed WinRM on both domain controllers. In short, Derek did not figure out how to fix SSH by Monday.

I now have to _fix_ the mess that he made in trying to set up SSH for mgmt2-sentinels.

The first problem was that name resolution was broken, despite util having been **_joined to Active Directory_**, meaning that this shouldn't be a problem. I checked Server Manager on Apr. 22, and this is what I found:

![WHERE ARE THE SERVERS](https://github.com/user-attachments/assets/6d17ce09-5cf9-4abb-a2e4-767adf4f7741)

Yep. Someone removed dc1-sentinels and dc2-sentinels from the list of managed servers. At this point, I asked my team why this was happening over chat, and I added the servers back, only to see this:

![winRM_issue](https://github.com/user-attachments/assets/fbcc03e2-b646-4678-b296-9cbd2896389b)

This was not good. WinRM is how Server Manager works: No WinRM means Server Manager does not work. I now have to figure out how to fix this, if it is even fixable at all. But I have to (at least) give this a try.

### Troubleshooting WinRM

Without WinRM installed, it's not possible to manage the servers using Server Manager. My first order of business is troubleshooting WinRM. I found three ancient guides on how to troubleshoot this from 2015:

* https://www.hurryupandwait.io/blog/understanding-and-troubleshooting-winrm-connection-and-authentication-a-thrill-seekers-guide-to-adventure
* https://devblogs.microsoft.com/scripting/troubleshoot-winrm-with-powershellpart-1/
* https://devblogs.microsoft.com/scripting/troubleshooting-winrm-with-powershellpart-2/
* https://pitstop.manageengine.com/portal/en/kb/articles/troubleshooting-winrm-errors#Error_WinRM_cannot_complete_the_operation_Verify_that_the_specified_computer_name_is_valid_that_the_computer_is_accessible_over_the_network_and_that_a_firewall_exception_for_the_WinRM_service_is_enabled_and_allows_access_from_this_computer

Let's see what options I have here:

Doctor Scripto's blog posts under Microsoft Dev Blogs give the following set of diagnostic commands for PowerShell:

```powershell
Get-WinEvent -ListLog *winrm*
winrm id
Get-Service winrm
sc.exe query winrm
```

Their results on dc1-sentinels are as follows:

![winrm_dc1_tests](https://github.com/user-attachments/assets/a46996d2-a337-4564-acdf-6bc0d5de184c)

And on dc2-sentinels:

![winrm_dc2_tests](https://github.com/user-attachments/assets/14040562-04bc-4583-b795-3704a7820824)

Or in other words, these diagnostic commands showed no signs, but the Server Manager was still displaying the red warnings from before. Work in progress.

I looked for a source on reinstalling WinRM and found this:

* https://learn.microsoft.com/en-us/windows/win32/winrm/installation-and-configuration-for-windows-remote-management

As it turns out, reinstallation was not necessary. The first fix the _Microsoft Learn_ article proposed was using the command `winrm qc` to reconfigure WinRM. The results were as follows:

![winrm_qc](https://github.com/user-attachments/assets/c17da662-05b1-4005-bafd-08984c0d5e06)

What this means was that WinRM's listener was disabled. The `winrm qc` command re-enabled it, allowing us to regain working DNS and remote management from mgmt1-sentinels.

## Fixing mgmt2-sentinels - Done by Daniel Milliren and Morgan Rees

We logged in as the ansible user on mgmt2-sentinels and started work on identifying and fixing the issues with DNS (as mgmt2-sentinels continued being unable to ping util by its hostname, but mgmt1-sentinels _is_ able to ping util by its hostname.

Daniel grabbed two sources to look for:

* https://vitux.com/how-to-configure-networking-with-netplan-on-ubuntu/ - This is the source Daniel used when learning how to set up Netplan earlier in the semester.
* https://netplan.readthedocs.io/en/latest/netplan-yaml/ - Contains information on Netplan search domains.

Using these sources, we identified the problem as being due to the lack of a search domain. We changed the netplan YAML to the following:

![netplan](https://github.com/user-attachments/assets/1ca99be9-e76c-4b44-91ae-0e0ac01d4534)

We ran the following two commands after this:

```bash
sudo netplan try
sudo netplan apply
sudo systemctl restart network-manager
sudo systemctl restart system-networkd
```

Neither systemctl command worked, so we restarted mgmt2-sentinels afterwards to restart all of the services.

On util, we ran the following commands as root to set up util's ansible account:

```bash
adduser ansible
usermod -aG wheel ansible
passwd ansible
```

I then created the file `/etc/sudoers.d/sys265` and set it to read as follows:

```
ansible    ALL=(ALL)    NOPASSWD: ALL
```

## Setting up SSH on Linux - Done by Daniel Milliren

Source:

* https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

I started this by creating an ssh key as per Github's documentation, and then added it to the ssh-agent and did ssh-copy-id:

```bash
ssh-keygen -t rsa -b 4096 -C "daniel.milliren-adm@sentinels.local"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
ssh-copy-id util
```

This copied a new RSA key to util. Afterwards, I created ansible accounts on dhcp1-sentinels and dhcp2-sentinels so that they can be managed remotely as well, using the same method as was listed for util.

After that, I ran the following commands:

```bash
ssh-copy-id dhcp1-sentinels
ssh-copy-id dhcp2-sentinels
```

And boom! SSH keys are now added to the linux machines.

## Setting up SSH into Windows Hosts - Done by Daniel Milliren

Windows has a number of important considerations: The way SSH works on Windows involves some light registry manipulation. Unfortunately, even that becomes supremely annoying under the right circumstances. The sources I used are as follows:

* https://www.lifewire.com/hkey-local-machine-2625902
* https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-itemproperty?view=powershell-7.5
* https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-itemproperty?view=powershell-7.5

To install SSH onto mgmt1-sentinels, I ran the following in an admin shell:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

The problem is that it resulted in this error:

![OpenSSH_Install_issue](https://github.com/user-attachments/assets/e285b361-3d14-48ca-bbb9-6e8601c5d6da)

As it turns out, Derek already ran this command without this error on mgmt1-sentinels, which makes sense. Let's try the next couple commands:

```powershell
Start-Service sshd
```

And the results are in...

![sshd_missing](https://github.com/user-attachments/assets/fb6c4030-7577-4e5d-875f-53dc179fcc4d)

Well, looks like there's more to fix. SSH's installation instructions for Windows Server 2019 are linked below:

* https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-server-2019

The PowerShell instructions obviously weren't working, so I chose the GUI instructions:

1. Find the `Manage optional features` menu (by searching for it in the Start Menu's searchbar).

2. Click `Add a Feature`.

3. Click `OpenSSH Server` and then click `Install`.

This also didn't work. I looked for a source, and I found this:

* https://answers.microsoft.com/en-us/windows/forum/all/the-service-cannot-be-started-either-because-it-is/edcdfb14-5f76-e011-8dfc-68b599b31bf5

This thread explains that the solution is as follows:

1. Open services.msc.

2. Scroll down to `Windows Installer` once the window opens.

3. Right-click `Windows Installer` and click `Start`.

This started the Windows Installer service, which was stopped. This didn't work, though. The thread proposed three other options as well. The first of these was proposed by linking to an article explaining some tricks to get updates to install properly:

* https://learn.microsoft.com/en-us/previous-versions/troubleshoot/windows-server/cannot-install-updates-programs

This article details a number of methods for fixing this kind of error. First, I tried running the following in cmd.exe to fix the issue:

```
ren %systemroot%\system32\catroot2\Edb.log *.tst
```

The file in question did not exist, so that option didn't work.

One option that looks promising is the PowerShell command `Enable-WindowsOptionalFeature`, whose documentation is linked below:

* https://learn.microsoft.com/en-us/powershell/module/dism/enable-windowsoptionalfeature?view=windowsserver2025-ps

In this case, I ran the following command:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName OpenSSH.Server~~~~0.0.1.0 -All
```

Nothing. I tried similar FeatureName options like `OpenSSH` and I couldn't get it to work either.

I looked further into it and found this article:

* https://thegeekpage.com/services-error-1058-the-service-cannot-be-started/

First, it's back to services.msc. I find the following service and set its startup type from `Disabled` to `Automatic`.

![OpenSSH_Authentication_Agent](https://github.com/user-attachments/assets/9bd82ff4-615a-4512-94c2-9559554d52dc)

After this, I hit `Apply` and then `Start`.

The original Add-WindowsCapability command still didn't work, so I decided to see if I could SSH in now that the OpenSSH Authentication Agent is running, but that didn't work.

The next option the article provides is to check the Windows Registry. How fun. I opened **regedit** and went into `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services`. The relevant service's internal name, according to services.msc, is `ssh-agent`. The `Start` value is set to 2, which is what it's supposed to be set to, and the `DependOnService` value is missing. Oh well.

The third option in the article is to open Run and use that to run `ms-settings:troubleshoot`, click on the `Windows Update` option, and then click `Run the troubleshooter`. I followed those steps and had to wait as the troubleshooter ran. Upon completion of the troubleshooter's scanning process, I clikced `View detailed information`, which showed that some Windows Update issues were resolved. I clicked `Next` to return back to the summary of the results and then `Close the troubleshooter`.

After all of that, I ran that first command again:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

The result is as follows:

![hooray_it_installed](https://github.com/user-attachments/assets/899468e8-3270-4937-9c13-4ab1434779b3)

Now I can continue with the rest of the commands (also run as administrator):

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

This reset the parts of the registry related to SSH, so I re-ran the following:

```powershell
Set-ItemProperty "HKLM:\Software\Microsoft\PowerShell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

This fixed the issue.

![ssh_now_works](https://github.com/user-attachments/assets/3e9b4227-9518-45ce-a8bc-5148a39b8def)

Now I just have to do this for dc1-sentinels and dc2-sentinels. Both machines have working SSH, but I need them to default to PowerShell, not cmd.exe.

I repeat the commands as my named admin account on both dc1-sentinels and dc2-sentinels as follows:

```cmd
powershell
```
```powershell
Set-ItemProperty "HKLM:\SOFTWARE\Microsoft\PowerShell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

I then restarted both dc1-sentinels and dc2-sentinels to enable these changes to change sshd's behavior to default to PowerShell instead of cmd.exe, because PowerShell is more powerful.

## Ansible Playbook

Now, with all of that out of the way, it's time for me to actually do stuff with Ansible (hopefully).

Sources:

* https://galaxy.ansible.com/ui/
  * https://galaxy.ansible.com/ui/standalone/roles/nginxinc/nginx_unit/documentation/
  * https://galaxy.ansible.com/ui/standalone/roles/nginxinc/nginx_config/documentation/
* https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_intro.html

I looked for a simple server that works on CentOS 7, and I have found it: NGINX actually has _official_ roles, which I didn't initially know. I then ran the following commands from /home/ansible as the ansible user:

```bash
mkdir playbook
cd playbook
ansible-galaxy collection install ansible.posix
ansible-galaxy collection install community.general
ansible-galaxy install nginxinc.nginx_unit
ansible-galaxy install nginxinc.nginx_config
```

And boom! I can now write a playbook. I ran `nano nginx_install.yaml` and typed the following:

```yaml
---
- name: Install NGINX on util
  hosts: util
  become: true
  tasks:
  - name: Install NGINX
    nginxinc.nginx_unit:

- name: Configure NGINX on util
  hosts: util
  become: true
  tasks:
  - name: Enable Dynamic Templates
    nginxinc.nginx_config:
      nginx_config_html_demo_template_enable: true
```

I saved this text and exited nano. Next, I ran `nano inv.txt` and typed the following:

```
[windows]
mgmt1-sentinels
dc1-sentinels
dc2-sentinels
[windows:vars]
ansible_shell_type=powershell

[linux]
dhcp1-sentinels
dhcp2-sentinels
util

[dhcp]
dhcp1-sentinels
dhcp2-sentinels

[dc]
dc1-sentinels
dc2-sentinels
[dc:vars]
ansible_shell_type=powershell
```

Time to test ansible with `ansible linux -a pwd -i inv.txt`. The result is as follows:

![python_issue_linux](https://github.com/user-attachments/assets/428109da-e160-4020-ac66-c05515cffbef)

Uh oh. Someone forgot to install python when setting up Ansible. Don't worry, the command Professor Eastman gave the entire class is here to save us:

```bash
sudo apt install ansible sshpass python3-paramiko
```

Except that didn't work. Whoops. As it turns out, Python _is installed_, but it isn't being recognized by Ansible.

## Setting up Python - done by Daniel Milliren

I looked for a source and I found it on April 28th:

* https://dev.to/vidyasagarmsc/ansible-no-python-interpreters-found-for-host-4dpf

At this point, **this process is happening while work is primarily focused on Milestone 3 tasks**, so I will, from this point forward in this section on Ansible, be referencing `dfs1-sentinels`, `dfs2-sentinels`, and `docker-sentinels`, since they were set up before I started work on manually installing Python on all 9 of the systems that mgmt2-sentinels now manages.

This source explains that the error shown above happens when Python 3 does not exist on a target system. What I did to find the entire output is the following command from `/home/ansible/playbook` as the ansible user on mgmt2-sentinels:

```bash
ansible all -a id -i inv.txt 2>test_output.txt
```

That command put the stderr from the test (the warnings shown in the screenshot) into test_output.txt. From here, I can figure out what systems need Python 3 to be manually installed.

The problematic machines, based on opening the file with `nano test_output.txt`, are dhcp1-sentinels, dhcp2-sentinels, and util.

The next option is to show the test output for the Windows machines, which the previous command could not test, so therefore, I ran the following command:

```bash
ansible windows -a pwd -i inv.txt -u daniel.milliren-adm@sentinels.local --ask-pass 2>wintest_output.txt
```

This does a nearly identical test (this time with `pwd` as the command) on the Windows machines instead of the Linux machines. Opening up wintest_output.txt in nano shows that the windows servers don't have python either. The DFS servers weren't in the inventory when I ran this command.

However, since DFS servers and docker aren't configured to use SSH yet, I can safely assume that they don't have Python either for now. This means that SSH has to be set up for the DFS servers and docker, and python needs to be installed. mgmt2-sentinel's python version, according to the output of `python3 --version`, is Python 3.10.12, and `ansible --version | grep 'python version'` states that the python version Ansible believes to be present on mgmt2-sentinels is also Python 3.10.12, meaning that there is no mismatch on mgmt2-sentinels itself.

That leaves me with installing python on the other hosts.

### Python on Windows

Let's first look at Windows:

The official download page of Python for Windows is linked below:

* https://www.python.org/downloads/windows/

The official download link for version 3.12.10 for Windows is below:

* https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe

On the windows systems, I opened cmd.exe and ran the following in C:\Users\daniel.milliren-adm:

```cmd
curl https://www.python.org/ftp/python/3.12.10/python-3.12.10-amd64.exe --output python-3.12.10-install.exe
powershell ls
python-3.12.10-install.exe
```

This downloads the Python installer and saves it to a file, checks the user folder for the installer, and runs it. I clicked `Install Now` to get Python to do a default install. I clicked `Disable Path Length Limit` just in case and clicked `Close`. On mgmt1-sentinels, an elevated shell was needed to run the installer.

### Python on Rocky Linux

The next thing to do was to do install Python on the Linux systems as well.

Source:

* https://computingforgeeks.com/install-python-3-11-on-rocky-almalinux-9/

It seemed like I might be able to install Python 3 on the Rocky Linux systems.

I logged into mgmt2-sentinels, and then sudo-ed into the ansible account. From there, I used SSH to log into each system passwordlessly, and then I ran the following commands on each system:

```bash
sudo dnf -y update
sudo dnf install python3.11 -y
```

When doing this, I also ran `sudo nano /etc/sudoers.d/sys265` on dhcp1-sentinels and dhcp2-sentinels and setting the contents of that file to the following:

```
ansible    ALL=(ALL)    NOPASSWD: ALL
```

This means that I won't be given a billion password requests whenever I try to do anything with Ansible from Linux systems that should be able to handle this passwordlessly.

### Python on Ubuntu

Ubuntu uses a different package manager (`apt`) from Rocky OS. Thankfully, _my laptop runs on a fork of Ubuntu_, namely Zorin OS. This means that `apt` is something I have to use on occasion when installing new software.

Relying on my laptop's own man page for apt, I plan to run the following command:

After derek created the ansible user for docker-sentinels, I ran the following as mgmt2-sentinels' ansible user:

```bash
ssh-copy-id docker-sentinels
ssh docker-sentinels
```

Now that I was remotely logged into docker-sentinels, I checked the following source and `man apt`:

* https://phoenixnap.com/kb/how-to-install-python-3-ubuntu

Then I ran the following based on those sources:

```bash
sudo apt update
sudo apt install python3
```

This installed Python 3.10.12.

I then restarted the services apt asked me to restart, and I then ran the following:

```bash
sudo nano /etc/sudoers.d/sys265
```

I set that file's contents to the following:

```
ansible    ALL=(ALL)    NOPASSWD: ALL
```

Also note that at some point after Derek set up Docker and I set up DFS, I changed `/home/ansible/playbook/inv.txt` to the following:

```
[windows]
mgmt1-sentinels
dc1-sentinels
dc2-sentinels
dfs1-sentinels
dfs2-sentinels
[windows:vars]
ansible_shell_type=powershell

[linux]
dhcp1-sentinels
dhcp2-sentinels
util
docker-sentinels

[dhcp]
dhcp1-sentinels
dhcp2-sentinels

[dc]
dc1-sentinels
dc2-sentinels
[dc:vars]
ansible_shell_type=powershell

[dfs]
dfs1-sentinels
dfs2-sentinels
[dfs:vars]
ansible_shell_type=powershell
```

And boom! Everything's set up for Ansible. I just have to work on the playbook, configure SSH for the DFS machines, and I should be good to go.

Configuring SSH on the DFS machines was as simple as running the following commands in powershell as a named domain admin:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\PowerShell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```

And boom! That's the last of the SSH setup, finally. I had to go back and fix dfs2-sentinels' DefaultShell using [Set-ItemProperty](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/set-itemproperty?view=powershell-7.5) as follows:

```powershell
Set-ItemProperty HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -Force
```

### Going Back to mgmt2-sentinels

Now that everything is configured, I ran the following test commands from mgmt2-sentinels as ansible from the /home/ansible/playbook directory:

```bash
ansible linux -a pwd -i inv.txt
ansible windows -a pwd -i inv.txt -u daniel.milliren-adm@sentinels.local --ask-pass
```

The latter didn't work, as it still didn't detect python for some reason, and "host key checking" was disabled. I fixed the host key checking issue by simply manually doing SSH myself into dfs1-sentinels and dfs2-sentinels, but the python issue exists for all of the Windows Servers.

Linux systems, however, are working fine with ansible.

## Getting to the Bottom of the Issue - Done by Daniel Milliren

Now that it's established that installing Python does _not_ fix this error on Windows, I started to do my research.

* https://techdirectarchive.com/2020/04/18/ansible-no-python-interpreters-found-for-host-tried-usr-bin-python-python3-7-python3-6-python3-5-python2-7-python2-6-usr-libexec-platform-python/

Work in Progress.

## Running Ansible Playbooks - Done by Daniel Milliren

A quick reminder that we still have that playbook from earlier at ~/playbook/nginx_install.yaml:

```yaml
---
- name: Install NGINX on util
  hosts: util
  become: true
  tasks:
  - name: Install NGINX
    nginxinc.nginx_unit:

- name: Configure NGINX on util
  hosts: util
  become: true
  tasks:
  - name: Enable Dynamic Templates
    nginxinc.nginx_config:
      nginx_config_html_demo_template_enable: true
```

I'll first test things by running this playbook. It should only affect util, and is a good start for testing how to go forwards. It didn't work and pointed to the indentation as a syntax error. I've therefore changed the indentation as follows:

```yaml
---
- name: Install NGINX on util
  hosts: util
  become: true
  tasks:
    - name: Install NGINX
      nginxinc.nginx_unit:

- name: Configure NGINX on util
  hosts: util
  become: true
  tasks:
    - name: Enable Dynamic Templates
      nginxinc.nginx_config:
        nginx_config_html_demo_template_enable: true
```

This didn't run, so I ran ansible-lint after reversing the indentation changes:

```bash
sudo apt install ansible-lint
ansible-lint nginx_install.yaml
```

This showed one fatal error: nginxinc.nginx_unit did not properly resolve. Thankfully, NGINX has official playbooks. I'll cite one of the official playbooks for NGINX Unit:

* https://github.com/nginxinc/ansible-role-nginx-unit/blob/main/molecule/common/playbooks/default_converge.yml

This includes the following snippet:

```yaml
...
tasks:
- name: Install NGINX Unit
  include_role:
    name: ansible-role-nginx-unit
  vars:
...
```

Ansible Documentation describes how this works in the following source:

* https://docs.ansible.com/ansible/latest/collections/ansible/builtin/include_role_module.html

On that basis, I changed nginx_install.yaml to the following:

```yaml
---
- name: Install NGINX on util
  hosts: util
  become: true
  tasks:
    - name: Install NGINX
      include_role:
        - nginxinc.nginx_unit

- name: Configure NGINX on util
  hosts: util
  become: true
  tasks:
    - name: Enable Dynamic Templates
      nginxinc.nginx_config:
        nginx_config_html_demo_template_enable: true
```

This still didn't work:

![AnsiblePlaybookIssue](https://github.com/user-attachments/assets/2cf053ad-d2b9-432f-8001-b35d47430597)

I can _at least_ test Ansible's ability to remotely run commands with the following command, which is also in the RVTM:

```bash
ansible linux -a pwd -i inv.txt
```

# Milestone 3

## Docker & Ghost CMS Deployment on Ubuntu - **Done by Derek Aquino**

This documentation outlines the steps to configure networking using Netplan, install Docker CE on Ubuntu, and deploy Ghost CMS using SQLite.

---

### Network Configuration (Netplan)

Edit the Netplan configuration file:

    sudo nano /etc/netplan/01-netcfg.yaml

Example configuration:

    # This is the network config written by 'subiquity'
    network:
      version: 2
      ethernets:
        ens160:
          dhcp4: false
          addresses:
            - 172.16.1.5/24
          routes:
            - to: default
              via: 172.16.1.2
          nameservers:
            addresses: [172.16.1.12, 172.16.1.13]

Apply the changes:

    sudo netplan apply

---

### Docker Installation

#### Step 1: Update and Install Prerequisites

    sudo apt update
    sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

#### Step 2: Add Docker GPG Key and Repository

    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

#### Step 3: Install Docker Engine

    sudo apt update
    sudo apt install -y docker-ce docker-ce-cli containerd.io

#### Step 4: Start and Enable Docker Service

    sudo systemctl start docker
    sudo systemctl enable docker

#### Step 5: Verify Installation

    sudo docker run hello-world

---

### Docker User Permissions

To run Docker without using `sudo`:

    sudo usermod -aG docker $USER
    newgrp docker
    docker run hello-world

---

### Deploying Ghost CMS with SQLite

Run Ghost in a Docker container using SQLite:

    docker run -d \
      --name ghost_cms \
      -e database__client=sqlite3 \
      -e database__connection__filename=/var/lib/ghost/content/data/ghost.db \
      -p 2368:2368 \
      -v ghost_content:/var/lib/ghost/content \
      ghost:latest

Check container status:

    docker ps -a
    docker ps

---

### Helpful Docker Commands

Remove the container:

    docker rm ghost_cms

Check container logs:

    docker logs ghost_cms

Check docker version:

    docker --version

Make Sure Docker starts automatically:

    docker update --restart=always ghost_cms

## Distributed File Systems Replication - Done by Daniel Milliren

Sources:

* https://learn.microsoft.com/en-us/windows-server/storage/dfs-replication/dfsr-overview
* https://learn.microsoft.com/en-us/windows-server/storage/dfs-namespaces/dfs-overview

It is time for me to do my part of the last stretch of this project: DFSR, or Distributed File Systems Replication, is the way Windows handles filesystem redundancy over a network (such as the group LAN).

### Networking

First, I configured both machines' networking and hostnames. Their hostnames are dfs1-sentinels and dfs2-sentinels, respectively, set as follows:

#### On dfs1-sentinels:

```cmd
sconfig
```
```
2) Computer Name
Enter new computer name: dfs1-sentinels
```

Cue restart. I logged back in as local admin, since this isn't joined to the domain yet.

```cmd
sconfig
```
```
8) Network Settings
```
I entered `1` to choose the only interface available.
```
1) Set Network Adapter Address
(S)tatic IP
IP: 172.16.1.20
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.1.2

2) Set DNS Servers
Preferred DNS: 172.16.1.12
Alternate DNS: 172.16.1.13

4) Return to Main Menu
```
This returns back to the sconfig main menu. I did the following:
```
1) Domain/Workgroup
(D)omain
Domain: sentinels.local
```

I logged in as a domain admin, and boom! Joined to the domain.

#### On dfs2-sentinels:

```cmd
sconfig
```
```
2) Computer Name
Enter new computer name: dfs2-sentinels
```

Cue restart. I logged back in as local admin, since this isn't joined to the domain yet.

```cmd
sconfig
```
```
8) Network Settings
```
I entered `1` to choose the only interface available.
```
1) Set Network Adapter Address
(S)tatic IP
IP: 172.16.1.21
Subnet Mask: 255.255.255.0
Default Gateway: 172.16.1.2

2) Set DNS Servers
Preferred DNS: 172.16.1.12
Alternate DNS: 172.16.1.13

4) Return to Main Menu
```
This returns back to the sconfig main menu. I did the following:
```
1) Domain/Workgroup
(D)omain
Domain: sentinels.local
```

I logged in as a domain admin, and boom! This is also now joined to the domain.

### Installing File and Storage Services

I installed this role on both DFS servers as follows:

On mgmt1-sentinels (as domain admin), I did the following:

1. I right-clicked `All Servers` and selected `Add Servers`.
2. I typed `dfs1` into the `Name (CN)` searchbar and hit `Find Now`.
3. I clicked on `dfs1-sentinels` in the list below the search bar and pressed the arrow button in the middle of the menu.
4. I typed `dfs2` into the `Name (CN)` searchbar and hit `Find Now` again.
5. I clicked on `dfs2-sentinels` in the list below the search bar and pressed the arrow button in the middle of the menu.
6. I clicked the `OK` button to add the servers.

Now that the servers are added, I then did the following:

1. I clicked `Manage > Add Roles and Features`.
2. I hit `Next >` twice to arrive at Server Selection.
3. I clicked on `dfs1-sentinels` in the list and hit `Next >`.
4. Under `File and Storage Services`, I checked the following:

```
- ■ File and Storage Services
  - ✓ File and iSCSI Services
    - ✓ File Server
    - ✓ DFS Namespaces
    - ✓ DFS Replication
```

5. I clicked `Next >` twice, then checked `Restart the destination server automatically if required`, then clicked `Install`.

And everything installed properly. I repeated the 5 steps listed above for dfs2-sentinels (selecting `dfs2-sentinels` instead of `dfs1-sentinels`, of course), and it worked.

### Setting up the DFS Share

The DFS Share first requires me to install DFS Management tools on mgmt1-sentinels. I did that as follows:

#### Installing DFS Management Tools

1. Open `Manage > Add roles and features` and click `Next >` twice.
2. Select `mgmt1-sentinels` from the list.
3. Click `Next >` twice to get to the Features page.
4. Check the following:

```
- ■ Remote Server Administration Tools
  - ■ Role Administration Tools
    - ✓ File Services Tools
      - ✓ DFS Management Tools
```

5. Click `Next >`, check `Restart destination server automatically if required`, and then hit `Install`.

And it's as simple as that for installing DFS Management tools. This allows me to remotely manage DFS roles. Time to create a DFS share.

#### Creating a DFS Share

The DFS Share in question is to store the workstations' home directories. I did this as follows:

1. I clicked `Tools > DFS Management`.
2. I selected `DFS Management > Namespaces` in the window that popped up.
3. I clicked `Action > New Namespace...` from the action bar at the top of the window.
4. In the new popup for the new namespace, I clicked `Browse...`
5. I typed `DFS1-SENTINELS` as the object name to select and hit `OK`.
6. In the new namespace wizard, I clicked `Next >` and waited for my input to be validated.
7. I entered `workstation_home` as the name of the DFS share and clicked `Next >`.
8. I left `Domain-based namespace` selected and `Enable Windows Server 2008 mode` checked and hit `Next >`.
  * This means that the namespace is `\\sentinels.local\workstation_home`.
9. I then hit `Create`.

This doesn't handle replication, however. That has to be handled in a different section of DFS Management. The replicability functionality is due to _replication groups_, not namespaces. I did this as follows, keeping DFS Management open:

1. I selected `DFS Management > Namespaces`.
2. I clicked `Action > New Replication Group...`
3. In the wizard that pops up, I leave the type of replication group as a `Multipurpose replication group`, since this will contain user directories, and then I clicked `Next >`.
4. I set the name to `ws_users`, the description to `Workstation user directories go here`, and kept `sentinels.local` as the domain. I then hit `Next >`.
5. I clicked `Add`, select `DFS1-SENTINELS` as the object name, and hit `OK` to add it to the servers containing this replication group.
6. I clicked `Add` again, select `DFS2-SENTINELS` as the object name this time, and then hit `OK` to add it to the servers containing this replication group. I then hit `Next >`.
7. The topology selection screen tells the admin creating the group whether or not they want a "hub" model (publisher and subscriber model), a "full mesh" model (multiple publisher model), or if they want to handle the topology later. I select "full mesh" because there are only two DFS servers and redundancy requires two-way communication. I then hit `Next >`.
8. I left it on default settings - this means it replicates continuously on full bandwith - and then hit `Next >`.
9. I set the primary member to be `DFS1-SENTINELS` - this is where the namespace I want to publish to is anyways - and hit `Next >`.
10. This part is complicated. I clicked `Add`, and in the window that popped up, I clicked `Browse...`. In DFS1-SENTINELS's filesystem is the folder `C:\DFSRoots\workstation_home`. I created a new folder under there titled `ws_users` and selected this new folder as the folder to replicate and hit `OK`.
11. I then hit `OK` on the `Add Folder to Replicate` window that opened when I had originally hit `Add...`, then I hit `Next >`.
12. I then selected `DFS2-SENTINELS` from the menu that showed up, and then I hit `Edit...`.
13. I selected `Enabled` in the new window, and then I hit `Browse...`
14. I created a new folder on `DFS2-SENTINELS`, `C:\ws_users`, and then I selected that new folder and hit `OK`.
15. I went back to the window that popped up when I hit `Edit...` in step 13 and hit `OK`. I then hit `Next >` in the wizard.
16. I reviewed everything and hit `Create`.
17. I then clicked `Close`, upon which the wizard notified me (this is _not_ an error) that the replication will start once the DFS servers pick up the configuration from Active Directory. The time that takes depends on AD's polling interval and replication latency. This shouldn't be a problem, so I hit `Okay`.

We now have a replicated folder in a DFS namespace. Let's add a new namespace server:

1. Back under `DFS Management > Namespaces`, I rightclicked the namespace I had already created and selected `Add Namespace Server...` from the right-click menu.
2. I clicked `Browse...` in the window that popped up, added `DFS2-SENTINELS` as the object name, hit `OK`, and then hit `OK`.

This results in the namespace being handled by both servers. This means we have a replicated folder in a shared namespace between both DFS servers. The namespaces are folders that show up as network folders - So therefore, I had to turn the ws_home folder into a namespace as well:

1. I clicked `Tools > DFS Management`.
2. I selected `DFS Management > Namespaces` in the window that popped up.
3. I clicked `Action > New Namespace...` from the action bar at the top of the window.
4. In the new popup for the new namespace, I clicked `Browse...`
5. I typed `DFS2-SENTINELS` as the object name to select and hit `OK`.
6. In the new namespace wizard, I clicked `Next >` and waited for my input to be validated.
7. I entered `ws_users` as the name of the DFS share and clicked `Next >`.
8. I left `Domain-based namespace` selected and `Enable Windows Server 2008 mode` checked and hit `Next >`.
  * This means that the namespace is `\\sentinels.local\ws_users`.
9. I then hit `Create`.

This created a new namespace. Next, I added dfs1-sentinels to this new namespace:

1. Back under `DFS Management > Namespaces`, I rightclicked the namespace I had already created and selected `Add Namespace Server...` from the right-click menu.
2. I clicked `Browse...` in the window that popped up, added `DFS1-SENTINELS` as the object name, and hit `OK`.
3. I hit `Edit Settings...`, hit `Browse...`, created the folder `C:\DFSRoots\ws_users`, then set the local path on dfs1-sentinels to `C:\DFSRoots\ws_users`, and then I hit `OK`.
4. I then clicked `OK` on the window I opened in step 1.

Tada! Since both the Namespace and Replication groups are together, I decided to publish the replication group in the namespace.

1. Under `DNS Management > Replication > ws_users > Replicated Folders`, I right-clicked the entry `ws_users` in the central menu, and then I selected `Share and Publish in Namespace...`.
2. I clicked `Next >`, as the default settings work for this purpose.
3. DFS1-SENTINELS required me to set its shared folder. I clicked `Edit...` and set the new shared folder to `ws_users1`, setting the permissions so that Administrators have full access and everyone else gets read-only. I then clicked `OK` and then `Next >`.
4. I clicked `Browse...` and set the parent folder to `\\sentinels.local\workstation_home\`, and then clicked `OK`.
5. I set the name of the new folder to `users` and clicked `Next >`.
6. I reviewed everything and clicked `Share`.

And both ws_users and users show up:

![dfs_share](https://github.com/user-attachments/assets/ecbde217-66bd-416a-8175-fd172c2f51a2)

Great.

## Installing Group Policy Management - Done by Daniel Milliren

Since Morgan couldn't do GPO stuff without this particular feature, I installed it on mgmt1-sentinels as follows:

1. I opened Server Manager and clicked `Manage > Add Roles and Features`.
2. I selected mgmt1-sentinels under the `Server Selection` section.
3. Under `Features`, I checked `Group Policy Management`.
4. Under `Confirmation`, I checked `Restart destination server if required`.
5. I clicked `Install`.

Now Morgan can do the GPO stuff. Hooray.

## GPOs - Done by Morgan Rees

From morgan rees himself, Morgan rees gpo hell: 1. Create an AD security group called linux-admins

Open Active Directory Users and Computers (ADUC).

Right-click on the Organizational Unit (OU) you want (or "Users" if no OU).

Click New → Group.

Name the group: linux-admins.

Set the scope: Global or Universal (depending on your domain design).

Set type: Security.

2. Members of linux-admins can sudo to root on a Linux system
s (requires Linux system joined to AD):

Ensure your Linux system is joined to the domain
(usually via realmd, sssd, adcli, or sssd.conf if manual).

bash
Copy
Edit
sudo realm join --user=administrator yourdomain.local
Install SSSD and configure it to use AD groups for access control.

Configure sudoers to allow members of linux-admins to use sudo:

Edit /etc/sudoers safely with visudo.

Add this line:

bash
Copy
Edit
%linux-admins@yourdomain.local ALL=(ALL) ALL
(Notice the % means "group", and you may need the domain suffix.)

Optional but useful:

In /etc/sssd/sssd.conf, you can specify:

ini
Copy
Edit
[domain/yourdomain.local]
ad_access_filter = (memberOf=CN=linux-admins,OU=yourOU,DC=yourdomain,DC=local)
Restart sssd:

bash
Copy
Edit
sudo systemctl restart sssd
3. Create Domain GPO: Allow W1 + W2 to Remote Desktop between each other


Open Group Policy Management (GPMC).

Create a new GPO, e.g., Allow RDP Between W1 and W2.

Edit the GPO:

Go to:
Computer Configuration → Policies → Windows Settings → Security Settings → Windows Firewall with Advanced Security → Inbound Rules.

Create a new inbound rule:

Rule Type: Predefined → Remote Desktop → Enable the rule.

Also:

Go to System Properties → Remote → Allow remote desktop connections via GPO:

pgsql
Copy
Edit
Computer Configuration → Policies → Administrative Templates → Windows Components → Remote Desktop Services → Remote Desktop Session Host → Connections
Set Allow users to connect remotely → Enabled.

Scope the GPO to only apply to W1 and W2 computers.
(Link the GPO to the OU where W1 and W2 are located, or apply security filtering.)