# Nuke Script Teleporter Tool v01.alpha release!
Are you tired of dragging your mouse all day?

![](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/02_style/images/tool_001.png)

### INTRODUCTION

Teleporter is a Nuke tool designed to increase productivity by making navigation through Nuke scripts faster. 
A Bookmark like system that allows the user to set up chosen parts of the script that will need to be revisited constantly, enabling to move between them quickly.

![how to use the tool](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/how_to.gif)


### ENVIRONMENT [in development]
OS: Windows (Linux, Mac)

### PROJECT FEATURES

- Quick and easy Nuke script navigation via bookmarks.
- Project customization. [upcoming feature] Add icons and images to customize the tool according to the current project to give it some flavour.

### INSTALLING THE TELEPORTER

Once you have downloaded the tool, extract all the contents in your .nuke folder.

Add the following lines to your init.py

`
###TeleporterTool
nuke.pluginAddPath("./TeleporterTool")
`

Add the following lines to your menu.py

`
###teleport_tool
teleport = nuke.menu('Nuke').addMenu('Teleporter')
teleport.addCommand('Teleporter', 'import teleporter_module ;teleporter_module.teleporter_tool_panel()')
`


### USING THE TELEPORTER

**1.** Open Nuke and you should now see a new menu called Teleporter.

![Step 1](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/step_01.gif)

**2.** Select the nodes you want to save, label them with a name, and click Bookmark.

![Step 02](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/step_02.gif)

**3.** Repeat step 2 as many times as needed. 

![Step 03](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/step_03.gif)

**4.** Once you have created some Bookmarks, you only have to click Teleport every time you need to quickly jump between the different areas previously bookmarked.

![Step 4](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/step_04.gif)

**5.** Due to the current state of the development, you can edit the name of any bookmarks by first clicking the teleport button and then unlocking the text edit line. Once you have set the new name, do not forget to click bookmark again. 


Remember that you can create as many Bookmarks as you need, it does not cost a penny!

![Step 6](https://github.com/chanofeles/Python-Masterclass-Assignments/blob/master/04_ui/wiki/step_06.gif)


Cheers!!! 

PS. Expect updates with new functionalities and an overhauled design. 




