These parameters are added to the command line when launching Pyfa.  You can do this by creating a shortcut to the executable, or by launching the executable via command line and passing in the appropriate parameters.

## Save Data in Root
### Description
If you want pyfa to store its data in root folder (same folder as executable), use this option
### Switches
`-r` or `--root`
### Example
`pyfa.exe -r`

`pyfa.exe --root`

## Use wxPython 2.8
### Description
Force usage of wxPython 2.8.
### Switches
`-w` or `--wx28`
### Example
`pyfa.exe -w`

`pyfa.exe --x28`

## Debug Mode
### Description
Enables debug mode for additional logging.
### Switches
`-d` or `--debug`
### Example
`pyfa.exe -d`

`pyfa.exe --debug`

## Pyfa Window Title
### Description
Set Window Title
### Switches
`-t` or `--title`
### Example
`pyfa.exe -t "New Title For Window"`

`pyfa.exe --title "Pyfa Is The Coolest Fitting Program Ever"`

## Set SavedData Folder
### Description
Set the folder for savedata location.
### Switches
`-s` or `--savepath`
### Example
`pyfa.exe -s "c:\PyfaData\`

`pyfa.exe --savepath "%ENV_VARIABLE%\PyfaData\"`

## Logging Level
### Description
Outputs more information to the logs.
Valid logging levels are:
* Critical
* Error
* Warning
* Info
* Debug
### Switches
`-l` or `--logginglevel`
### Example
`pyfa.exe -l Info`

`pyfa.exe --logginglevel Debug`


## ESI URL and Datasource
### Description
Specifies the URL and datasource to fetch from when using ESI.
### Switches
`-e` or `--esiurl`
### Example
`pyfa.exe -e https://esi.tech.ccp.is/latest/swagger.json?datasource=tranquility`

`pyfa.exe --esiurl https://esi.tech.ccp.is/latest/swagger.json?datasource=singularity`


## Game Database Name
### Description
Allows setting a specific database name.
### Switches
`-g` or `--gamedatabasename`
### Example
`pyfa.exe -g eve.db`

`pyfa.exe --gamedatabasename eve_sisi.db`