The table below is a _requirements verification traceability matrix_, or RVTM. This is a common format for describing testing and the requirements of a build.

<table>
<th>Requirement</th><th>Description</th><th>Test</th>
<tr>
<td>1</td>
<td>dc1 and dc2 must be redundant. For any given fake user that has never been entered as credentials before, the login screen must only state that it couldn't connect to the domain if both dc1 and dc2 are off.</td>
<td>1</td>
</tr>
<tr>
<td>1.1</td>
<td>All computers should be able to ping or connect to dc1 and dc2.</td>
<td>2</td>
</tr>
<tr>
<td>2</td>
<td>All computers should be able to ping Google.</td>
<td>2</td>
</tr>
<tr>
<td>3</td>
<td>ansible@mgmt2-sentinels should be able to SSH into mgmt1-sentinels, dc1-sentinels, and dc2-sentinels using the credentials of a domain user.</td>
<td>3</td>
</tr>
<tr>
<td>4</td>
<td>mgmt1-sentinels, dc1-sentinels, and dc2-sentinels should all default to PowerShell instead of cmd.exe when accessed via SSH.</td>
<td>3</td>
</tr>
<tr>
<td>5</td>
<td>ansible@mgmt2-sentinels should be able to SSH without a password into dhcp1-sentinels, dhcp2-sentinels, and util.</td>
<td>4</td>
</tr>
<tr>
<td>6</td>
<td>dhcp1-sentinels and dhcp2-sentinels must provide redundant DHCP. APIPA should only show up if dhcp1-sentinels and dhcp2-sentinels are both offline.</td>
<td>5</td>
</tr>
<tr>
<td>7</td>
<td>Util must be joined to sentinels.local via realmd.</td>
<td>6</td>
</tr>
<tr>
<td>8</td>
<td>Ghost CMS must be functional.</td>
<td>7 & 9</td>
</tr>
<tr>
<td>9</td>
<td>DFS Namespace \\sentinels.local\workstation_home\users must be redundant.</td>
<td>8</td>
</tr>
<tr>
<td>10</td>
<td>Ansible can run commands against the Linux machines</td>
<td>10</td>
</tr>
</table>

# Test 1

The requirements this fully demonstrates are as follows:

**1** - Redundant ADDS

Take 3 users that do not exist on the domain and which have never been entered into a domain computer. Let's use the following example names for this document:

- `hatsune.miku`
- `moomin`
- `jotaro.kujo`

First, test the case with neither DC up:

1. Turn off both DCs, and start up just mgmt1.
2. Enter a domain user whose username is hatsune.miku and any password into mgmt1.
3. The results should say that the machine couldn't connect to the domain.
4. Repeat with usernames moomin and jotaro.kujo.

Now test the case with just DC1 up:

1. Turn on DC1 and restart mgmt1.
2. Enter hatsune.miku as the username and any password into mgmt1.
3. It should now say that the username or password is incorrect.

Now test the case with both DCs up:

1. Turn on DC2 and restart mgmt1.
2. Enter moomin as the username and any password into mgmt1.
3. It should now say that the username or password is incorrect.

Now test the case with just DC2 up:

1. Turn off DC1 and restart mgmt1.
2. Enter jotaro.kujo as the username and any password into mgmt1.
3. It should now say that the username or password is incorrect.

This proves that a query to the domain controllers gets a valid response in all of the following cases:

- When DC1 is up and DC2 is down
- When DC1 is up and DC2 is also up
- When DC1 is down and DC2 is up

# Test 2

The requirements this fully demonstrates are as follows:

**1.1** - Ability to ping domain controllers

**2** - Ability to ping Google

For each VM, run the following commands:

```cmd
ping -n 1 google.com
ping -n 1 dc1-sentinels
ping -n 1 dc2-sentinels
```

# Test 3

The requirements this test fully demonstrates are as follows:

**3** - Ability to SSH into mgmt1-sentinels, dc1-sentinels, and dc2-sentinels as a domain user

**4** - PowerShell as OpenSSH default shell

Run as the ansible account the following commands:

```bash
ssh daniel.milliren-adm@sentinels.local@mgmt1-sentinels
ssh daniel.milliren-adm@sentinels.local@dc1-sentinels
ssh daniel.milliren-adm@sentinels.local@dc2-sentinels
```

If all of these, upon entering the password, show a PowerShell shell instead of a cmd.exe shell, then this test is passed.

# Test 4

The requirements this test fully demonstrates are as follows:

**5** - Passwordless SSH into dhcp1-sentinels, dhcp2-sentinels, and mgmt1-sentinels

Run as the ansible account the following commands:

```bash
ssh dhcp1-sentinels
ssh dhcp2-sentinels
ssh util
```

If all three log in without prompting for a password, then this test is passed.

# Test 5

The requirements this test fully demonstrates are as follows:

**6** - Redundant DHCP

Sources:

* https://www.geeksforgeeks.org/what-is-apipa-automatic-private-ip-addressing/
* https://www.faqforge.com/windows/release-renew-dhcp-lease-windows/

The terminology here is as follows:

* "DHCP servers" refers to both dhcp1-sentinels and dhcp2-sentinels.
* "Workstations" refers to both w1-sentinels and w2-sentinels.

This test starts with the workstations on and both DHCP servers off.

The steps are as follows:

1. Log into both workstations (with the DHCP servers off), open cmd.exe, then on each workstation: Run `ipconfig /release`, then run `ipconfig /renew`, then run `ipconfig /all`.
2. Turn on dhcp1-sentinels. On each workstation: Run `ipconfig /release`, then run `ipconfig /renew`, then run `ipconfig /all`.
3. Turn on dhcp2-sentinels. On each workstation: Run `ipconfig /release`, then run `ipconfig /renew`, then run `ipconfig /all`.
4. Turn off dhcp1-sentinels. On each workstation, run `ipconfig /release`, then run `ipconfig /renew`, then run `ipconfig /all`.

If only the first step shows the APIPA range (169.254.0.1 - 169.254.255.254) while steps 2-4 show the range assigned by the DHCP servers (172.16.1.100 - 172.16.1.150), then this test is passed.

# Test 6

This test fully demonstrates the following requirements:

**7** - Util is joined to Domain via realmd

Run the following command on util as any user:

```bash
realm list
```

If it shows that Util is joined to a Kerberos realm named `sentinels.local` whose server software is `active-directory`, then this test is passed.

# Test 7

This test partially demonstrates the following requirement:

**8** - Ghost CMS must be functional

Demonstrating requirement 8 means passing _both_ Test 7 _and_ Test 9.

## Test Name: Docker Functionality Verification

**Date Performed:** April 27, 2025
**Tester:** Derek Aquino
**Host:** docker-sentinels (172.16.1.5)

### Prerequisites:
- Docker daemon installed and running on the host
- Network connectivity to Docker Hub or configured container registry
- User account with Docker permissions

### Test Steps:
1. Verified Docker service is running:
   ```bash
   $ sudo systemctl status docker

2. Test Docker's functionality by running a test container:
   ```bash
   $ docker run --rm hello-world

3. Verify Docker container networking by testing network connectivity:
   ```bash
   $ docker run --rm alpine ping -c 4 8.8.8.8

4. Verify Docker volumes functionality:
   ```bash
   $ docker volume create test-volume
   $ docker volume ls | grep test-volume
   $ docker volume rm test-volume

# Test 8

This fully demonstrates the following requirement:

**9** - \\sentinels.local\workstation_home\users namespace is redundant.

Start with both DFS servers on. Access \\sentinels.local\workstation_home\users from any Windows GUI system as domain admin. If it shows up, then continue.

Now turn off dfs1-sentinels. Access \\sentinels.local\workstation_home\users from any Windows GUI system as domain admin. If it shows up, then continue.

Now turn dfs2-sentinels on, then turn off dfs1-sentinels. Access \\sentinels.local\workstation_home\users from any Windows GUI system as domain admin. If it shows up, then continue.

Now turn off dfs2-sentinels. Access \\sentinels.local\workstation_home\users from any Windows GUI system as domain admin. If it does **not** show up, then continue.

If all four sub-tests are passed, then this test is passed.

# Test 9: Ghost CMS Verification

This test partially demonstrates the following requirement:

**8** - Ghost CMS must be functional

Demonstrating requirement 8 means passing _both_ Test 7 _and_ Test 9.

**Date Performed:** April 28, 2025
**Tester:** Derek Aquino
**Host:** ghost_cms (172.16.1.5)

### Prerequisites:
- Docker daemon installed and running on the host
- Ghost CMS container configured and deployed
- Network connectivity to the Ghost container
- User account with Docker permissions

### Test Steps:

1. Verify the Ghost container is running:
   ```bash
   $ docker ps | grep ghost_cms
   ```

2. Check container logs for successful startup:
   ```bash
   $ docker logs ghost_cms | grep "Ghost server started"
   ```

3. Verify the Ghost process is listening on port 2368:
   ```bash
   $ sudo netstat -tuln | grep 2368
   ```

4. Test HTTP connectivity to Ghost:
   ```bash
   $ curl -I http://172.16.1.5:2368
   ```

5. Verify Ghost homepage returns valid HTML:
   ```bash
   $ curl -s http://172.16.1.5:2368 | grep -i "<html"
   ```

6. Test connectivity to Ghost admin panel:
   ```bash
   $ curl -I http://172.16.1.5:2368/ghost/
   ```

7. Verify data persistence:
   ```bash
   # First, restart the container
   $ docker restart ghost_cms
   
   # Then check if it comes back up with the same configuration
   $ sleep 10
   $ docker logs ghost_cms | grep "Ghost server started"
   ```

8. Check resource usage:
   ```bash
   $ docker stats --no-stream ghost_cms
   ```

# Test 10: Ansible Commands

This fully demonstrates the following requirement:

**10** - The ability to remotely run commands on linux machines dhcp1-sentinels, dhcp2-sentinels, util, and docker-sentinels.

Run the following command:

```bash
ansible linux -a pwd -i inv.txt
```

If the commands are all shown as "CHANGED" with the output "/home/ansible", then this test is passed.