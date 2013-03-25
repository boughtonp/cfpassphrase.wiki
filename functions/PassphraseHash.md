# PassphraseHash

## Description

Performs a one-way salted hash on the provided passphrase, using a slow key 
derivation function, specified by the algorithm and algorithmparams arguments
(or the default values).

The resulting hash can then be stored for future authentication using the 
[[PassphraseCheck]] function, or by any other tool which supports the algorithm 
used.

## Returns

A string. A salted hash, either base64 or hex encoded (depending on the algorithm used).


## Function syntax

    PassphraseHash( Passphrase [, Algorithm [, AlgorithmParams ]])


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
			<td>The text to be hashed.</td>
		</tr>
		<tr>
			<td>Algorithm</td>
			<td>String</td>
			<td>bcrypt</td>
			<td>The algorithm to use. bcrypt, pbkdf2, scrypt.
			See [[Algorithms]] for details.</td>
		</tr>
		<tr>
			<td>AlgorithmParams</td>
			<td>Struct</td>
			<td>Optional</td>
			<td>Params to provide to the algorithm.
			See [[Tuning Algorithm Params]] for details.</td>
		</tr>
	</tbody>
</table>


## Example

	<cfset User.create( Form.Username , PassphraseHash( Form.Passphrase ) ) />