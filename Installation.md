# Installation

How to install cfPassphrase depends on the CFML engine you are using.

With OpenBD, Lucee and Railo it is possible to install cfPassphrase as an extension.
The process for both of these is the same as for any other extension/plugin, but
is also described in the relevant sections below.

Adobe ColdFusion does not provide an extension API, so it is not possible to
provide the built-in functions, but it is possible to make custom tags act as
built-in tags, and (with CF9 and above) to provide a global CFC.

The steps required for this are detailed below.

Packaged downloads are available on the [project's homepage](http://sorcerersisle.com/projects:cfpassphrase.html).

Note that for simplicity the JAR file is referred to as `cfpassphrase.jar` here - 
the actual filename includes a version number, e.g. `cfpassphrase-0.1.jar` which 
of course indicates the version of cfPassphrase you are using.

Once you have installed cfPassphrase, see [[Usage]] for how to use it.


## ColdFusion

1. Put `cfpassphrase.jar` in `{cfusion}/lib` directory.
2. Put `passphrase.cfc` in `{cfusion}/CustomTag` directory.
3. Put `passphrase.cfm` in `{cfusion}/wwwroot/WEB-INF/cftags` directory.
4. Restart the server.

### Notes:
* For ColdFusion 9 and below, `{cfusion}` is simply `{install-dir}`.
* For ColdFusion 10 and above, `{cfusion}` is `{install-dir}/cfusion`.
* The correct lib directory is the one containing `cfusion.jar`.


## OpenBlueDragon

1. Put `cfpassphrase.jar` in `{openbd}/webapps/openbd/WEB-INF/lib` directory.
2. Rename the file to `openbdplugin-cfpassphrase.jar`
3. Restart the server.

### Notes:
* The correct lib directory is the one containing `OpenBlueDragon.jar`.
* Older versions of OpenBD may require editing `bluedragon.xml` to identify the 
plugin. Check the log file in `{openbd}/webapps/openbd/WEB-INF/bluedragon/work`
to see if the PluginManager is picking up the plugin.


## Lucee / Railo

(For Railo installation, read "railo" for every instance of "lucee" below.)

1. Put `cfpassphrase.jar` in `{lucee-lib}` directory.
2. Put `cfpassphrase.fld` in `{lucee-server}/context/library/fld` directory.
3. Put `cfpassphrase.tld` in `{lucee-server}/context/library/tld` directory.
4. Restart the server.

### Notes:
* Depending on your install method, {lucee-lib} is either `{install-dir}/lib/ext`
or just `{install-dir}/lib` - look for `lucee.jar` to find the right place. 
* The `{lucee-server}` directory defaults to `{lucee-lib}/lucee` but can be 
configured to another location. Check the servlet configuration for a 
`lucee-server-root` parameter to see if it has moved.


## Coldbox Plugin

1. Put `cfpassphrase.jar` in your javaloader lib directory. If you do not have
one, you can create a `lib` directory in the application root.
2. Configure the setting `javaloader_libpath` to point to the `lib` directory.
This setting is defined in the config file (defaults to `conf/Coldbox.cfc`).
3. Put `Passphrase.cfc` in your `plugins` directory - again, this defaults to
being in the application root, but can be re-configured in the config file.
4. Perform an `fwreinit` to pick-up the new config.