OpenKeeper uses Gradle to be IDE independent. You can run, commit and update the project from any Java IDE supporting Gradle, or even no IDE at all, since Gradle can build the code on it's own.

# jMonkey SDK (based on Netbeans)
While you don't really need to use the JME SDK, I personally use it, JME 3.1 ALPHA SDK version (Netbeans 8.x). It comes with material editors and whatnot you can possibly use.

First, install gradle plugin :

Tools / Plugins / Available plugins / search "gradle"

Then,

* Clone https://github.com/tonihele/OpenKeeper with Team / Git / Clone /,
* Press "Next" and make sure the remote branch "Master*" is selected
* Press "Next" and select a destination directory.
* Press "Finish" and wait for the cloning.
* Ask to open existing project after cloning.
* Wait for cloning and you're done.

**To get JAVADOC & sources for the used libraries, right click OpenKeeper - Dependencies on Projects tab. Select "Download sources".**

> Note to jMonkey SDK users on Linux : On a fresh install, you may have to set all the bins in /home/myName/jmonkeyplatform/jdk/jre/bin to executable.
