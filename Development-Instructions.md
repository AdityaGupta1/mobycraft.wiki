== Development Instructions

This mod does not currently have a packaged JAR file for use because of issues with the libraries needed for docker-java (the Java API that the mod uses to do Docker stuff). To run the mod, you will need to run it from a development environment. 

Once you have the mod installed, feel free to make pull requests to the code if you can help improve the mod or fix an issue.

To download and run the mod, you will need:

. http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html[JDK]
. http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/mars2[Eclipse]
. http://files.minecraftforge.net/maven/net/minecraftforge/forge/1.8.9-11.15.1.1722/forge-1.8.9-11.15.1.1722-mdk.zip[Minecraft Forge]

Click on the name of each tool to download it.

After you have downloaded the tools, install JDK by opening the executable that you get from downloading it.

After you have installed JDK, follow the instructions for Mac or Windows as explained below.

=== Mac
. In Finder, go to Applications, Utilities, double click on Terminal
. Change directory to Desktop as `cd Desktop`
. Make a new directory by giving the command `mkdir forge`
. Change to the directory `cd forge`
. Unzip the downloaded Forge 1.8 zip file as `unzip ~/Downloads/forge-1.8-11.14.3.1450-src.zip`
. Give the command `./gradlew setupDecompWorkspace eclipse`. The output should show `BUILD SUCCESSFUL`.

=== Windows
. Open a Command Prompt as explained at http://windows.microsoft.com/en-us/windows-vista/open-a-command-prompt-window
. Change directory to Desktop as `cd Desktop`
. Make a new directory by giving the command `mkdir forge`
. Change to the directory `cd forge`
. In File Explorer, double click on the Forge 1.8 zip file downloaded earlier and extract all the contents in this newly created directory.
. Give the command `gradlew setupDecompWorkspace eclipse`. The output should show `BUILD SUCCESSFUL`.

After installing the tools correctly, do the following steps:

. Open up Eclipse
. In the "`Select a workspace`" window, choose the location of `eclipse` directory in the unzipped forge directory as the workspace
. Click on "`OK`"
. In the Eclipse window, you should see a "`MDKExample`" folder and be able to expand it. There should be no red exclamation marks next to it.

The last steps before you can run the mod are:

. https://github.com/AdityaGupta1/mobycraft/archive/master.zip[Download] this repository as a zip file
. Open up the "`src`" folder - there should be another "`src`" folder inside
. Replace the "`src`" folder in your "`forge`" directory with the "`src`" folder from this repository

After this, when you open up the "`MDKExample`" folder by clicking on the gray arrow next to it, you should see a list of folders with two folders at the top - "`src/main/java`" and "`src/main/resources`". These folders contain all of the mod's source files, images, and other assets.

You should see a green "`play`" button that looks like image:https://github.com/AdityaGupta1/mobycraft/blob/master/images/eclipse-play-button.png[]. Click on that button to run Minecraft. In Minecraft, create a new world and enter the world so you can start using mobycraft!