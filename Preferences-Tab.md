# The _Preferences_ Tab

![Preferences Tab](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/PreferencesTab.png)
1. In the _Dialog Preferences_ section (1) you can disable or enable
   the _always on top_ behavior of the _Tag Pages_ or _Find Tagged Pages_ dialog.

2. The _Operating System Integration_ section (2) allows select or deselect the
   _Windows Search Service_ for finding page tags. By default this option is **on**.

   When this option is unchecked a slower, alternative approach for
   finding page tags is used. Unchecking this option may be necessary on systems where the OneNote / _Windows Search Service_
   integration is broken (this happened recently when an OneNote upgrade broke the search service integration due to a bug
   in the installer).

3. In the _Tag Options_ section (3) you can configure format and display
   of page tags on a OneNote page:
   * Tag Formats:

     * **Capitalized** - The first character of each tag is changed to uppercase. If a
       tag has multiple words separated by space, the first character of each word is
       changed to uppercase.

       For example: Tag input _documentation_ is changed to _Documentation_
   
     * **HashTag** - The tag is formatted as a [hashtag](https://en.wikipedia.org/wiki/Hashtag),
       by placing the number sign or pound sign # (also known as the hash character) in front of
       a tag word or unspaced phrase.

       For example tag input _Documentation_ is changed to _#documentation_

     * **As Entered** - The tag entered by the user is used _as typed_. No formatting is applied.
       Multi-word tags can be separated by spaces.
   * Tag Display:
   
     * **Below Page Title** - Tags are displayed below the title of a
       OneNote page:

        ![Page Tags](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/TaggedPage.png)

        **Note!** The tags are represented as editable text, but edits do **not** change the actual page tags.
        To change page tags the [Tag Pages](https://github.com/WetHat/OnenoteTaggingKit/wiki/Tagging-a-Page) must be used.
     * **Icon in Page Title** - A single OneNote tag is added to the page title:

       ![Title Tag](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/TitleTag.png)
       
       To see the page tags you need to hover the mouse over the Tag icon.

       This option has been introduced to address negative side effects in
       the OneNote Windows Store version which would display the page tags in
       summary view:

       ![Bad Summary](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/OneNoteUWPSummary1.png)

       instead of a page summary. **Note**: The OneNote Windows Store version does
       not display summary views by default! It needs to be enabled in _Settings_:
       
       ![Summary View Setting](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/OneNotePreview.png)

   **Note**: Tag formatting is applied to new tags only. Tag existing prior to changing
   this option are not affected.


