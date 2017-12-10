An overview of Mods is available in the [ReadMe](https://github.com/vletroye/Mods/blob/master/README.md)

# Installation
## Install my Mods Packager

Mods Packager is a AnyCPU .Net 4.5 Application for Windows. There is currently no Installer. You have to download the last release.zip file from [here](https://github.com/vletroye/Mods/releases) and unzip it into a folder.

From that folder, run Mods.exe. This is my Mods Packager. Your Antivirus could need to time to analyze it.

Mods.exe has dependencies on various libraries:
- [BouncyCastle](https://www.bouncycastle.org/): API intended to sign the SPK files in the futur...
- [Magick.NET-Q16-AnyCPU](https://www.nuget.org/packages/Magick.NET-Q16-AnyCPU/): API used to make icons transparent.
- [Newtonsoft.Json](https://www.nuget.org/packages/newtonsoft.json/): API used to serialize and deserialize Json strings.
- [ScintillaNET](https://github.com/jacobslusser/ScintillaNET): API used to highlight Shell Scripts and Json.
- [YamlDotNet](https://www.nuget.org/packages/YamlDotNet/): API used to serialize and deserialize Yaml strings.
- [ZTn.Json.Editor](https://github.com/zetoken/JSon-Editor): UI used to edit json string.

Mods.Exe uses various resources located in the subfolder 'Resources':
- HelpSynoWizard.csv: contains a description of all fields supported in installation/uninstallation/upgrade json wizards. These information come from Synology's [Developer Guide](https://developer.synology.com/developer-guide/synology_package/WIZARD_UIFILES.html).
- synology_models.yaml: contains all architectures and models of Synology. You can edit that file or take the latest version from the [SSPKS Package](https://github.com/jdel/sspks/find/master).
- Pack.cmd and Unpack.cmd: used to pack all Package's files into a new SPK or to unpack all files from an existing SPK.
- 7z.exe and 7z.dll: required to pack or unpack files

When run for the first time, Mods.exe will add several resources in the subfolder 'Resources':
- backwizard.png: used as background image when rendering installation/uninstallation/upgrade json wizards.
- default.runner: default script going to be used to run your own script in a floating/popup of the DSM. You can edit that script directly with notepad++ or within Mods Packager.

## Install Packages created with Mods Packager

Once a Package has been generate with Mods Packager, it can be installed on your DSM. But here are some prerequisite.

First, you have to install a special package required to run third party packages... For that purpose, add a custom Package Source in your DSM:
1. Open 'Package Center'.
2. Click on 'Settings'.
3. Click on 'Package Sources'.
4. Click on 'Add'.
5. Add 'cphub' with 'https://www.cphub.net' as Location.

![](https://i.imgur.com/3jDbPq5.png)

The Package to be installed is [Init 3rdParty](https://www.cphub.net/?p=init3p). Do:
1. Open 'Package Center'.
2. Click on 'Community'.
3. Click on 'Install' under 'Init 3rdParty'.

![](https://i.imgur.com/Q44u7cB.png)

Next, allow installation of your own packages. Do:
1. Open 'Package Center'
2. Click on 'Settings'
3. Select the option 'Any Publisher' in the section 'Trust Level'

![](https://i.imgur.com/sjWnziY.png)
