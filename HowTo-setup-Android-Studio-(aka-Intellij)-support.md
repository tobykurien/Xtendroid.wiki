1. Fire up [Android Studio (Intellij)](https://developer.android.com/sdk/index.html)
2. ... Preferences > Plugins > Browse repositories > Manage repositories > + (add repository)
3. Paste [this url in the repository dialog box](https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo/intellij/build/ideaRepository/updatePlugins.xml)
4. Hit *OK* to add
5. Hit dropdown 'Repository: All', change to 'Repository: [https://download.eclipse...Plugins.xml](http://download.eclipse.org/modeling/tmf/xtext/idea/2.9.0.beta5/updatePlugins.xml)'
6. Install all the plugins
7. Update the heck out of Android Studio, SDK, NDK, Plugins etc., then restart Android Studio
8. Pray.
9. Then clone a decent Xtendroid project: `git clone https://github.com/tobykurien/XtendApp`
10. Import the project via Android Studio
11. Connect a device, build and run the project in Android Studio, Pray again.
12. ????
13. Profit

Update 28 oct 2015: The xtend IDEA plugin is starting to resemble something workable from version Android Studio 1.5 preview 2 (canary)