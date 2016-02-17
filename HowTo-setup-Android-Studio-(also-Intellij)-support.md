1. Fire up [Android Studio 2 beta5+](http://tools.android.com/download/studio/canary/latest) (currently in canary channel) or IDEA intellij >=15
2. ... Preferences > Plugins > Browse repositories > Manage repositories > + (add repository)
3. Paste the IntelliJ Releases or Nightly Builds (recommended) URL from the [Xtend download page][2]
4. Hit *OK* to add
5. Hit dropdown 'Repository: All', change to 'Repository: https://download.eclipse...Plugins.xml', press the refresh button
6. Install all the plugins (3 of them)
7. Update the heck out of Android Studio, SDK, NDK, Plugins etc., then restart Android Studio
8. Then clone a decent Xtendroid project: `git clone https://github.com/tobykurien/XtendApp`
9. Import the project via Android Studio
10. Connect a device, build and run the project in Android Studio.
11. Instant Run also works with Xtendroid

[1]: https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo/intellij/build/ideaRepository/updatePlugins.xml
[2]: https://eclipse.org/xtend/download.html
[3]: https://confluence.jetbrains.com/display/IDEADEV/IDEA+15+EAP

