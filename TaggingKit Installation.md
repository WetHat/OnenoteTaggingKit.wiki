## OneNote Tagging Kit Installation and Upgrade

1. Verify that you have a supported version of _OneNote. See [[OneNote Version Check]] on how to do that.
2. Make sure OneNote is **not running**! Exit OneNote if necessary.
3. Run the installer downloaded from the [Releases](https://github.com/WetHat/OnenoteTaggingKit/releases) page.
   
   Alternatively you can also install or upgrade the _OneNote Tagging Kit_ via the [Chocolatey](https://chocolatey.org/)
   package manager for Windows. On a _PowerShell_ command prompt type:

>   * Install:
<blockquote><blockquote>

~~~ powershell
C:\> choco install onenote-taggingkit-addin.install
~~~
</blockquote></blockquote>

>  * Upgrade

<blockquote><blockquote>

~~~ powershell
C:\> choco upgrade onenote-taggingkit-addin.install
~~~
</blockquote></blockquote>

4. Accept the license agreement (if not installing via Chocolatey).
5. Start OneNote 
   The OneNote Tagging Kit actions should now be available on the Home tab in
   the Page Tags command group (next to the built-in Tags command group):

   ![Home Tab](https://github.com/WetHat/OnenoteTaggingKit/wiki/images/TaggingKitRibbon.png)

See [[Troubleshooting Tips]] if anything went wrong