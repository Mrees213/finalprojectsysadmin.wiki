This article documents our build process as a team for SYS-265, as required for the final project.

NOTE: Hostnames are set as per their _lowercase_ abbreviation + `-sentinels`. For example:

* `w1-sentinels`
* `dc1-sentinels`
* `mgmt1-sentinels`

These machines will be cited by the part before the dash.

# Milestone 1

## IP Addresses and Local Users - done by Daniel Milliren

The first step was assigning IP addresses. The list of IP assignments for this project can be found [here](https://github.com/Mrees213/finalprojectsysadmin/wiki/IP-assignments).

For mgmt1, w1, and w2:

* Right-click on the network icon and select `Open Network & Internet Settings`.
* Click `Change Adapter Options` from the window that pops up.
* Right-click `Ethernet0` and click `Properties`.
* From here, assign the IP as per the IP assignments page.

For dc1 and dc2:

* Log in to the machine.
* Run `sconfig`.
* Type `8` for Network Settings and hit Enter.
* Type `1` for the only interface available and hit Enter.
* Type `1` and hit Enter to change the adapter address and set it as per the IP assignments page.
* Type `2` and hit Enter to change the adapter's DNS address and set it as per the IP assignments page.
* Type `4` and hit Enter to return to sconfig's main menu.

Next is assigning local administrators.

On w1, w2, and mgmt1:

* In the start menu's search bar, search and run `lusrmgr.msc`.
* Double-click the `Users` folder in lusrmgr.
* Right click on the window that shows the users and click the `New User...` option.
* For my own local accounts, I unchecked `User must change password at next logon` so that my password does not have to be changed on future logins.
* For Derek and Morgan's local accounts, I checked `User must change password at next logon` so that their passwords have to be changed upon logging in. I gave separate initial passwords for each machine.

I then sent Derek and Morgan their local admin credentials for each machine.

dc1, as the primary domain controller, is an exception to this rule: The _unnamed Administrator_ on the first domain controller becomes the unnamed Administrator of _the entire domain_. More on that in the next section.

## Promoting dc1-sentinels to domain controller - done by Daniel Milliren

...

## Redundant ADDS - To be done