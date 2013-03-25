# PassphraseInfo

## Description

Examines the hash provided and returns the information which is encoded within 
it, including the algorithm, version and iterations.

These details can be used to determine whether a passphrase might need to be 
re-hashed using a newer algorithm or increased number of iterations.


## Returns

A struct containing information about the hash provided.


## Function syntax

    PassphraseInfo( Hash [, Algorithm ])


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

The PassphraseInfo function might be used inside a scheduled task that runs 
occasionally to check for accounts that need to be refreshed:

	<cfquery name="OldUsers" datasource="UserAuth">
		SELECT Id , Hash
		FROM User
		WHERE LastModified < <cfqueryparam value=#Now()-60# cfsqltype="cf_sql_date" />
		AND   IsStale = 0
	</cfquery>
	
	<cfset StaleHashes = [] />
	
	<cfloop query="OldUsers">
		<cfset HashInfo = PassphraseInfo ( OldUsers.Hash ) />
		
		<cfif HashInfo.Algorithm NEQ CurrentAlgorithm
			OR HashInfo.Iterations < MinCurrentIterations
			>
			<cfset ArrayAppend( StaleHashes , OldUsers.Id ) />
		</cfif>
	</cfloop>
	
	<cfif ArrayLen(StaleHashes)>
		<cfquery datasource="UserAuth">
			UPDATE User
			SET IsStale = 1
			WHERE Id IN (<cfqueryparam list value=#ArrayToList(StaleHashes)# cfsqltype="cf_sql_integer />)
		</cfquery>
	</cfif>

It is not possible to calculate a newer hash without the passphrase, thus you 
cannot simply update a hash to increase the iterations, and instead need to set 
a flag to indicate the action must be performed at the next login.