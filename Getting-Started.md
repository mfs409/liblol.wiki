# WARNING: These steps are out of date now that we've switched to Android Studio.  We'll update them soon!

Follow these steps to get started using LibLOL

### Step 0: Prerequisites
To use LibLOL, you will need the following software installed:
* Java 1.7
* Eclipse and the Android SDK
* Git

The instructions on this page assume you are working in a Microsoft Windows environment.

### Step 1: Locate your Eclipse workspace folder
Throughout this tutorial, we will assume that you already have eclipse installed, and that you've run it at least once.  That being the case, you should have a "workspace" folder that houses all of your eclipse projects.  In Microsoft Windows, this folder is usually in your home directory (not your documents directory).  To check, you can start a "git bash" prompt and type:

      cd
      ls

In the list of folders that appears, you should see "workspace".

### Step 2: Decide on a name for your game
In this example, we'll use the game name `doggame`.  However, this isn't enough.  You should imagine that you're going to make lots of games eventually, and that your games will all be marketed through the same website that you manage.  For this example, we'll assume that the website is `www.petgames.com`.

With these names, our game is going to end up using the package name `com.petgames.doggame`.

### Step 3: Get the LibLOL code
Start a "git bash" prompt, and type the following:

   cd
   cd workspace
   git clone https://github.com/mfs409/liblol.git doggame

This will get the code, but your code will not be available to eclipse yet.  We have a little bit more work to do first.

### Step 4: Rename your project files
The code that you checked out will not have the right name.  We need to fix that.  From a "git bash" prompt, type the following:
<pre>
   cd
   cd workspace/doggame
   sh rename.sh
</pre>
You will be prompted for the name of your game, and your package name.  A lot of text will flash by, ending with "Done".  At this point, you have an updated version of the game that is configured just for you.

Note that your repository is still connected to the github liblol repository.  To disconnect it, type:
<pre>
   git remote rm origin
</pre>

### Step 5: Import your projects into Eclipse
Now it's time to open eclipse and import your code.  
* Start up eclipse, and choose File/Import
* In the window that pops up, choose General/Existing Projects into Workspace, and click Next
* Click "Browse" next to "Select root directory", choose your workspace folder, and click "OK"
* Click "Finish"
