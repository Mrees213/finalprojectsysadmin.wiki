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

The terminology here is as follows:

* "DHCP servers" refers to both dhcp1-sentinels and dhcp2-sentinels.
* "Workstations" refers to both w1-sentinels and w2-sentinels.

This test behaves similarly to Test 1. Start with both DHCP servers on and both workstations off. The steps are as follows:

1. Turn on both workstations.
2. Log into both as a domain user.
3. Run in cmd.exe the command `ipconfig`.
4. If both have different IP addresses that are both in the range 172.16.1.100 - 172.16.1.150 and the correct DNS and gateway, continue.

Now shut down both workstations and turn off dhcp1-sentinels, then repeat the above steps. If Step 4 is passed, continue again.

Now shut down both workstations, turn off dhcp2-sentinels, and turn on dhcp1-sentinels, then repeat the above steps. If Step 4 is passed, continue again.

Now shut down both workstations and dhcp2-sentinels. Then turn on both workstations. If Step 4 is failed with both computers having an IP address in the range 169.254.0.1 - 169.254.255.254, then this last sub-test is passed.

If the APIPA addresses (169.254.0.1 - 169.254.255.254) only show up on the fourth sub-test (the one with both DHCP servers down), while the three previous show correct IP addresses, then this test is passed.

# Test 6

This test fully demonstrates the following requirements:

**7** Util is joined to Domain via realmd

Run the following command on util as any user:

```bash
realm list
```

If it shows that Util is joined to a Kerberos realm named `sentinels.local` whose server software is `active-directory`, then this test is passed.