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