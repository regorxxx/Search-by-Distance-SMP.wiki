# Script host
First thing required is a component which will host the script files (in JS language) provided by this repository; this component adds new UI panels which may be added to any layout to load such scripts. In resume, these are the following steps:
1. Download and install a compatible script [host component](./Installation#spider-monkey-panel-smp--jsplitter) according to your architecture (x86 or x64).
2. Add a script host panel to your [UI layout](./Installation#smp--jsplitter-ui-layout-and-panel-configuration).
3. Download and install the script files (as [file](./Installation#script-files), package installation is not supported).

## Spider Monkey Panel (SMP) / JSplitter installation
**[Spider Monkey Panel](https://theqwertiest.github.io/foo_spider_monkey_panel/) (x86) 1.6.1+** or **[JSplitter](https://foobar2000.ru/forum/viewtopic.php?t=6378) (x86 & x64) 3.6.1.0+ is required.** Scripts are compatible with both components and both may be installed at the same time; check this [page for more info](./SMP-vs-JSplitter-notes).

For SMP, It's recommended to download this [mod version](https://github.com/regorxxx/foobar2000-assets/raw/main/Spider%20Monkey%20Panel/foo_spider_monkey_panel-v1.6.1-mod.fb2k-component) which includes some improvements (see [here](https://github.com/regorxxx/foobar2000-assets/tree/main/Spider%20Monkey%20Panel)). This same version is available on every new release of my scripts (so there is no need to redownload or reinstall it, and you can totally ignore it if using JSplitter).

Add the component to your foofar2000 installation at the Preferences\Components section. Then click install and load the component file.

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/5406892f-4927-4eee-a466-a42622a79dce)

## SMP / JSplitter UI layout and panel configuration
An SMP or JSplitter panel must be added to the current layout anywhere on the UI. There are some minor differences between the Default UI (DUI) and Columns UI (CUI), but in both cases the layout can be edited using the menu ’View\Layout\Live editing’:

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/c0e63f70-547a-4d34-9bcb-6f936afa39bc)

Multiple SMP or JSplitter panels can be added to a layout (being totally independent entities), therefore multiple script panels may be added. 

After a panel has been added to the current UI, it must be configured to load the main script file (**different for every script/package**), either as package or file (**as required on the next steps below**). It can be done by right clicking on the blank SMP/JSplitter panel.

![image](https://github.com/regorxxx/Playlist-Tools-SMP/assets/83307074/dd62b2a5-1cb1-40ee-be8c-bd921e12ac6a)

**Set an unique name for the panel so popups can use it instead of panel UUIDs.**

# Scripts files and dependencies
## Script files
Copy all files from the zip into a folder within foobar profile path. For ex: '[profile]\xxx-scripts\'. 

* For standard installations: ’C:\Users\yourUser\AppData\Roaming\foobar2000\xxx-scripts\...’
* For portable installations >= 1.6: ’.\foobar2000\profile\xxx-scripts\...’

If there is no such path, create the required folder and copy the files there. 

Multiple scripts may share some files (specially helpers) so overwrite if asked to do so. Then load the script named ’**buttons_toolbar.js**’ **[(*)](./Installation#installation-along-buttons-framework-compatible-scripts)** into a [SMP/JSplitter panel within foobar (as shown above)](./Installation#smp--jsplitter-ui-layout-and-panel-configuration). After that you can directly add buttons to the toolbar as explained here **[(*)](./Installation#installation-along-buttons-framework-compatible-scripts)**.

## Dependencies
**Additionally, some fonts are required on the system**. They can be installed by double clicking on the ’.ttf’ files and then selecting the ’install’ option (requires Admin rights):
- Font Awesome (v4.7.0 or greater): found at ’.\resources\fonts\Font Awesome 4.ttf’.
- Arial Unicode MS: should already come with Windows, otherwise found at ’.\resources\fonts\Arial Unicode MS.ttf’.
- Segoe UI: should already come with Windows, otherwise found at ’.\resources\fonts\Segoe UI.zip’.
- Tahoma: should already come with Windows.

If any font is missing, warnings will be shown with popups and instructions to fix it.

In general -for all my scripts-, dependencies can be found within the '_resources' subfolder. This subfolder may be found within your downloaded files.

# Portable installations tip
When the script finds it’s being loaded within a portable installation, it will set the default paths using relative paths. It will also warn with popups and/or the console about the -non recommended use of absolute paths on portable installations.

## Note on upgraded portable installations
If you upgraded to >1.6 from an older portable version then it may be possible that the ’profile’ folder does not exist. In such case you have to create it and move all the configuration folders/files to it (ask for support at the forum in this case).

# Installation along Buttons framework compatible scripts
When using this script along [Search-by-Distance-SMP](https://github.com/regorxxx/Search-by-Distance-SMP) or other button tools, all buttons files must be loaded within the toolbar (instead of an independent panel per button). Go to [Toolbar Configuration](./Toolbar-Configuration) for further instructions.

# Multiple panels
Multiple panels (toolbars) are allowed without any special requisite. Note some panels may use share some files (to speedup their processing). Some features may require every panel to have different names, it will be warned via popups.

# Updating from older script versions
There is nothing special to do but following the standard installation steps and overwriting all files as needed. In case an update changes something or requires an additional step, that will be warned on the release itself.