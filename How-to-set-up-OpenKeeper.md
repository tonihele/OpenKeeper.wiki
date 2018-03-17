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

# I just want to play it
Alright, we got you covered. It is either we haven't done any releases yet, or you think our release cycle sucks. You don't need to understand anything about Java, coding or IDEs. Just a bit about executing stuff on the command line. That is the scariest part. But if you manage that. You can just lube up you mouse fingers and start the game.

Here is what you need:
* Java JRE or JDK 8 or newer (though personally I haven't tested 9 or newer)
* Internet connection

Here is what you do:
1. Install Java JRE/JDK
2. Get our code from the branch you want (master is the default and the most stable), just see our GitHub main page and click Clone or download. Download the ZIP and extract it
3. Open command line (CMD) and browse to the directory you just extracted the code
4. Type "gradlew distzip" (or "./gradew distzip" in Linux or similar)
5. Wait until the process completes and you should find a ZIP file under "/build/distributions/"
6. Extract the ZIP where you want and find "bin" directory. There should be the executables, for both Windows and Linux/Mac. OpenKeeper.bat is for Windows, just launch it and play.