# The _Preferences_ Tab

In the _Dialog Preferences_ section (1) you can disable or enable
the _always on top_ behavior of the _Tag Pages_ or _Find Tagged Pages_ dialog.

The _Operating System Integration_ section (2) allows select or deselect the
_Windows Search Service_ for full text search. By default this option is **off**
because one of the recent Windows updates (particularly the Windows 10 Creators
update 1703) broke the _Windows Search Service_ integration
of OneNote 365 / 2016. As a consequence the tagging kit add-in no
longer could find pages by tags or full text search.
A defect report has been sent to Microsoft already.

When this option is unchecked a slower, alternative approach for
finding page tags is used.  On Systems where the OneNote / _Windows Search Service_
integration still works, this option can be checked to find tagged pages.

For full text search currently no alternative exists.
Hence searching by text in the _Tagging Kit_ may return no results.
Here we need to wait for a Microsoft fix.

>![Preferences Tab](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/PreferencesTab.png)
