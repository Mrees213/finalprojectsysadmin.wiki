The table below is a _requirements verification traceability matrix_, or RVTM. This is a common format for describing testing and the requirements of a build.

<table>
<th>Requirement</th><th>Description</th><th>Test</th>
<tr>
<td>1</td>
<td>dc1 and dc2 must be redundant. For any given fake user that has never been entered as credentials before, the login screen must only state that it couldn't connect to the domain if both dc1 and dc2 are off (from mgmt1).</td>
<td>1</td>
</tr>
<tr>
<td>1.1</td>
<td>All computers should be able to ping or connect to dc1 and dc2.</td>
<td>1 and 2</td>
</tr>
<tr>
<td>2</td>
<td>All computers should be able to ping Google.</td>
<td>3</td>
</tr>
</table>