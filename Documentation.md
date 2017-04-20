## Illustration Videos

You can find videos illustrating the use of Mods on [YouTube](https://www.youtube.com/playlist?list=PLkgt4HbjgHDknDaQ-ZRPlEVp0nCF-nTBg)

* [How-to Create a Package for a Synology](https://www.youtube.com/watch?v=IjqGgBeNAlA&list=PLkgt4HbjgHDknDaQ-ZRPlEVp0nCF-nTBg&index=1)
* [How-to Create Installation Wizards for a Package Synology](https://www.youtube.com/watch?v=ytTwGaxZ9ns&list=PLkgt4HbjgHDknDaQ-ZRPlEVp0nCF-nTBg&index=2)
* [How-to Create Installation Scripts for a Package Synology](https://www.youtube.com/watch?v=piZYAfuG960&list=PLkgt4HbjgHDknDaQ-ZRPlEVp0nCF-nTBg&index=3)
* [How-to install a Package created for Synology with Mods](https://www.youtube.com/watch?v=nOaf_t26C6c&list=PLkgt4HbjgHDknDaQ-ZRPlEVp0nCF-nTBg&index=4)

## Overview

<span style="text-decoration:underline">**Main Screen**</span>

Configure here your Package with main information and add one item for each shortcut to be added into your DSM (items can be Url’s, Shell Scripts or php/html applications)

<img src="http://i.imgur.com/4q6idMy.png?1" width="600" height="501" />

 

<span style="text-decoration:underline">**Script Editor**</span>

You can edit you Shell Scripts within an editor with syntax highlighting, based on ScintillaNet. Those Shell Scripts can be either items to be added as shortcuts onto your DSM or start/stop and pre/post-install/uninstall/upgrade Scripts to be used by your package (see next screenshot for the menu to add such Scripts). 

<img src="http://i.imgur.com/9XYjs0W.png" width="600" height="324" />

<span style="text-decoration:underline">**Runner Editor**</span>

A default Php Scripts is used to execute the Shell Scripts on your NAS and display the output in real time. I named that Php Script a “runner”. A custom Runner can be created for each Shell Script (See the tab “Runner Editor” in the screenshot above).

<span style="text-decoration:underline">**Wizard Editor**</span>

You can add install, uninstall or upgrade Wizards (UI) into your package and edit those Wizards with an Editor based on ZeToken’s Json Editor. Don’t worry, context menu will guide you in adding Steps in your wizards and Items in those Steps (like Text Boxes, Combo Boxes, Radio Buttons, Check Boxes, Password Boxes).

(Notice the menu to Edit the Default Runner, Start/Stop Scripts and Pre/Post install/uninstall/upgrade Scripts mentioned upper). 

<img src="http://i.imgur.com/5WT5vmx.png" width="600" height="442" />

 

Latest versions of the Wizard Editor (Alpha 7.3) comes with JSON Syntax highlighting, and Wizard Preview.

<img src="http://i.imgur.com/AOMqaWp.png" width="600" height="396" />