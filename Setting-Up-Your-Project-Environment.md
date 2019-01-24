Here are the steps you need to take to setup the project properly on your device:

1. Install Java jdk 11: https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html

2. If you're on Windows:
   - Search for "Edit the system environment variables"
   - Click on "Environment Variables"
   - Make sure that your PATH variable contains your jdk installation (ex: "C:\Program Files\Java\jdk-11.0.2\bin"). If it doesn't, add it.
   - To test if your path was set correctly, log out and back in, open your cmd, and type "javac -version". You should see something like this:

![](https://i.imgur.com/nNcCZsR.png)

3. Apply for a student license if that's not already done: https://www.jetbrains.com/student/

4. Download and Install IntelliJ IDEA Ultimate: https://www.jetbrains.com/idea/download/

5. After installation, when asked for the activation of the product, use your JetBrains Account

![](https://i.imgur.com/DzBWLNo.png)

6. Download and install git if not already done: https://git-scm.com/downloads

7. Refer to this page for connecting to your Github account with SSH: https://help.github.com/articles/connecting-to-github-with-ssh/

8. Open Git Bash (Windows) or the Terminal (Mac OS and Linux) and goto the directory where you want to store the project on your computer. Type the following commands:
   - git config --global user.name "FIRST_NAME LAST_NAME" // Put in your first and last name
   - git config --global user.email "example@example.com" // Put in your email address
   - git clone git@github.com:Pwnagebird/Basilisk.git // You'll need to write your SSH passphrase afterwards
   - cd Basilisk // To get into the project directory
   - git checkout develop // A whole bunch of files should now be in your Basilisk project folder.

9. Open the Basilisk Project in IntelliJ IDEA Ultimate. It might be a bit slow at the beginning so give it time.

10.  Go to Maven on the right side of the window:
     - click Basilisk > Lifecycle
     - ctrl+click CLEAN and INSTALL
     - Finally click on "Run Maven Build"

![](https://i.imgur.com/STnzRi8.png)

11. All done!