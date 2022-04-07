# Welcome to the OnenoteTaggingKit wiki!

:warning: This page is for _Tagging Kit_ release 3.8 only! Up-to-date documentation for later releases is at [Tagging Kit Documentation Home](https://wethat.github.io/OnenoteTaggingKit/).

The _OneNoteTaggingKit_ is a free to-use add-in to add page tagging to
OneNote for the desktop. Page tags are based on the built-in OneNote tagging
system and are shared to all connected OneNote clients.

In this wiki you find system requirements, installation instructions, and user guides
for the _OneNote Tagging Kit_

<img align="middle" src="https://github.com/WetHat/OnenoteTaggingKit/wiki/images/logo64x64.png" />
<b>Download latest release</b>: <a href="https://github.com/WetHat/OnenoteTaggingKit/releases/latest">https://github.com/WetHat/OnenoteTaggingKit/releases/latest</a>

To install or upgrade the add-in please follow the instructions on the [[TaggingKit Installation]] page.

## Feature Summary:

![Screenshot](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/TaggingKitIntro.png)

* Page Tags can be added/removed from pages on-the-fly
* Search refinement using page tags (facetted search)
* Page tags are available and fully operational for all users of shared OneNote notebooks (requires add-in to be installed on OneNote clients)
* Full compatibility with built-in OneNote tagging system, even if add-in is not installed.
* Locating notes related to the OneNote page currently being viewed

## Background Information

* [[Why is tagging useful ?|Use of Tags]]
* [[Organizing Notes with Page Tags]]

## System Requirements

* OneNote 2010, 2013, 2016, 2019 or later, OneNote 365 Desktop (from Office 365)
* Windows 7, 8, 8.1, 10 (32-bit/64-bit); Windows Server 2008 R2 or later
* .net 4.5

To check your version of OneNote see [[OneNote Version Check]]

## Reporting Bugs and Requesting Features

If you think the _TaggingKit_ is not working as it should, please check the [troubleshooting tips](https://github.com/WetHat/OnenoteTaggingKit/wiki/Troubleshooting-Tips)

Any ideas for improvements? Please create a [feature request](https://github.com/WetHat/OnenoteTaggingKit/issues)

## Using the Tagging Kit

* [[Adding/Removing Tags on a OneNote Page|Tagging a Page]] 
* [[Finding Notes (aka OneNote pages)|Finding Notes]] 
* [[Manage Settings]]
* [[Sharing Tag Suggestions with others|Sharing Tag Suggestions]] 

![Logo](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/logo100x100.png)

# TaggingKit Development

The developer documentation can be found at [here](https://github.com/WetHat/OnenoteTaggingKit/blob/master/TaggingKitSandcastle/Documentation/Home.md).
 
Following tools are required to develop your own version of the _TaggingKit_:

* VisualStudio 2019 or later. See [Install Visual Studio](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio)
* Windows Installer Toolset [WiX](http://wixtoolset.org/).
  Get the [recommemded build](http://wixtoolset.org/releases/)
* Sandcastle Help File Builder (SHFB) for building help files with the Sandcastle tools.
  Get the latest release for GitHub [EWSoftware/SHFB ](https://github.com/EWSoftware/SHFB/releases)
* If you want to manage your clone of the _TaggingKit_ on GitHub it is also recommended to use the _Git_ distributed version control system: Get it from the
  the [Git - Downloads](https://git-scm.com/downloads) page. 