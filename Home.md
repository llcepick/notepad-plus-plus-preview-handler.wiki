Welcome to the notepad-plus-plus-preview-handler wiki!

This fork is a work-in-progress to use parts of Notepad++ to build a fully functional code-preview handler for Windows Explorer:
- Support dark mode and light mode of Windows to choose color theme - direct use of different themes from Notepad++
- Use Notepad++ language xml files for most file format support
- Allow preview handler colors to be updated quickly - from detecting changes in Notepad++ files
- Support files as large as memory allows - using Notepad++ Scintella/Lexilla for all the grunt work
- Registration of custom file extensions - i.e. no-file-extension - like 'makefile' that other preview handlers cannot
- Allow for user to override what theme is used via a config.xml file for light and dark mode with cascade fallback:
```
<?xml version="1.0" encoding="utf-8"?>
<config>
	<standardlangpath>%PROGRAMFILES%\Notepad++\langs.model.xml</standardlangpath>
	<standardlightmode>%PROGRAMFILES%\Notepad++\stylers.model.xml</standardlightmode>
	<standarddarkmode>%PROGRAMFILES%\Notepad++\themes\Twilight.xml</standarddarkmode>
	<customlangpath>%PROGRAMFILES%\Notepad++\langs.model.xml</customlangpath>
	<customlightmode>%APPDATA%\Notepad++\themes\Solarized.xml</customlightmode>
	<customdarkmode>%APPDATA%\Notepad++\themes\SolarizedBlue.xml</customdarkmode>
</config>
```

Plan
----
- Some code to be able to read Notepad++ theme files and language files are not BSD - need to get confirmation of use with this plugin.
- I already have a prototype - however, cannot be distributed/shared due to differing licenses that are incompatible with each other
- Take the Microsoft Platform SDK Sample - and rewrite a clean-room version of that code minus any code under that license - need code to be BSD license
- Get the Lexilla and Scintella code compiling as a lib - needed for the load into the Windows File Explorer
- Contribute some changes required in Scintella that are required to properly handle multiple-monitor-support with different DPI and dark/light mode switching
- MORE TBD