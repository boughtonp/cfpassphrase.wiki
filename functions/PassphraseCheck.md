# PassphraseCheck

## Description

Checks whether the passphrase provided will produce the hash provided, according
to the original algorithm and parameters. (These details are encoded within the 
hash.)

The hashes can be created with the [[PassphraseHash]] function, or by any other
source which has used one of the supported [[algorithms]].


## Returns

A boolean. True if the passphrase passes, false otherwise.


## Function syntax

    PassphraseCheck( Passphrase , Hash [, Algorithm ])


## Arguments

<table>
	<thead>
		<tr>
			<th>Name</th>
			<th>Type</th>
			<th>Default</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>Passphrase</td>
			<td>String</td>
			<td>Required</td>
			<td>The text to be checked against the hash.</td>
		</tr>
		<tr>
			<td>Hash</td>
			<td>String</td>
			<td>Required</td>
			<td>A hash in the format of a <a href="./Algorithms">supported algorithm</a>.</td>
		</tr>
		<tr>
			<td>Algorithm</td>
			<td>String</td>
			<td>Optional</td>
			<td>If unspecified, the algorithm is auto-detected from the hash.</td>
		</tr>
	</tbody>
</table>


## Example

A simplified example showing how PassphraseCheck might be used for logging in:

	<cfquery name="UserQuery" datasource="UserAuth">
		SELECT Id , Hash
		FROM User
		WHERE Username = <cfqueryparam value="#Form.Username#" />
	</cfquery>

	<cfif PassphraseCheck( Form.Passphrase , UserQuery.Hash )>
		<cfset User.login(UserQuery.Id) />
	<cfelse>
		<cfset User.logFailedLoginAttempt(UserQuery.Id) />
		<cfset Errors.append("Incorrect authentication details.") />
	</cfif>