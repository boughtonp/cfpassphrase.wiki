# Coldbox Plugin

cfPassphrase is available as a Coldbox plugin. This works the same way on all
CFML engines and does not need separate installation - i.e. you only need to 
follow the "Coldbox Plugin" instructions on the [installation page](./Installation) 
and it will be available for use by calling `getPlugin("Passphrase",true)` from 
the controller, or via Wirebox injection.

If you are unsure about using plugins in Coldbox, please see the 
[relevant Coldbox documentation](http://wiki.coldbox.org/wiki/Plugins.cfm#How_do_I__use_plugins.3F).

For creating a hash use:

	<cfset UserHash = getPlugin("Passphrase",true).hash( PassphraseToHash ) />

When it comes to checking a passphrase, simply retrive the previously calculated
hash and do:

	<cfif getPlugin("Passphrase",true).check( PassphraseToCheck , UserHash ) >


As with any Coldbox plugin, you can it into a CFC or function so the above can 
also be written as:

	<cfargument name="Passphrase" inject="coldbox:myplugin:Passphrase" />
	
	<cfif Passphrase.check( PassphraseToCheck , UserHash )>

For further usage details, read the general [[Usage]] page. Documentation is 
also available for the individual functions: [[PassphraseHash]], 
[[PassphraseCheck]] and [[PassphraseInfo]]; note that the plugin methods do not 
require the "Passphrase" prefix.