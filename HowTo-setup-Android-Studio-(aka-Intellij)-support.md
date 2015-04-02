1. Fire up [Android Studio (Intellij)](https://developer.android.com/sdk/index.html)
2. ... Preferences > Plugins > Browse repositories > Manage repositories > + (add repository)
3. Paste [this url in the repository dialog box](https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo/intellij/build/ideaRepository/updatePlugins.xml)
4. Hit *OK* to add
5. Hit dropdown 'Repository: All', change to 'Repository: [https://hudson...](https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo/intellij/build/ideaRepository/updatePlugins.xml)'
6. Install all the plugins
 * maybe not all... except for [sdomain](https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo//intellij/build/ideaRepository/org.eclipse.xtext.idea.example.entities.idea-2.9.0-SNAPSHOT.zip) and [example.entities](https://hudson.eclipse.org/xtext/job/xtext-intellij/lastSuccessfulBuild/artifact/git-repo//intellij/build/ideaRepository/org.eclipse.xtext.idea.sdomain.idea-2.9.0-SNAPSHOT.zip), unless you know what you're doing).
7. Update the heck out of Android Studio, SDK, NDK, Plugins etc., then restart Android Studio
8. Pray.
9. Then clone a decent Xtendroid project:

```bash
git clone https://github.com/tobykurien/XtendApp
cd XtendApp
```

10. Import the project via Android Studio
11. Connect a device, build and run the project in Android Studio, Pray again.
12. ????
12. Profit