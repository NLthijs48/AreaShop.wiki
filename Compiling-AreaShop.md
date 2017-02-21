AreaShop is a Maven project with a couple of modules (these modules are to support multiple versions of the dependencies).

## Compile using Intellij IDEA
1. Startup Intellij IDEA
1. Go to `File > New > Project from Version Control > Git`.
1. Enter `https://github.com/NLthijs48/AreaShop.git` into the `Git Repository URL` field.
1. Select the directory you want to put the project in.
1. Click the `Clone` button
1. Click the `Add as Maven Project` link in the notification you get in the bottom right corner (if you missed it: `View > Tool Windows > Event Log`)
1. Create a build configuration to build the jar file:
  1. Click the downwards arrow in the top right corner next to the grayed out play icon, then click `Edit Configurations`
  1. Click the green plus button and select the `Maven` entry.
  1. Enter a name, something like `Build jar`.
  1. Change the work directory to the directory of the project itself.
  1. In the `Command line` field enter `install`.
  1. *Optional:* in the general tab deselect the `Use project settings` checkbox and enter `1C` into the `Threads` field. This will make the build use as much threads as cpu cores your machine has and speeds up the compilation.
  1. Click the `OK` button.
1. Now click the green play button in the top right corner.
  * If you get an error like `Project SDK is not specified` fix this by clicking the `Configure` link it shows and select your Java SDK (you might need to click the `new` button and select the JDK you have installed, on Windows this would be located at `C:/Program Files/Java/jdk<version>` or `C:/Program Files (x86)/Java/jdk<version>`)
1. It is now building AreaShop, which will (especially the first time) take a while.
1. If it shows a `BUILD SUCCESS` in the end it has worked, and the jar of AreaShop can be found in the `AreaShop/target/` folder of your project. If you encounter problems, try googling them first and if that does not work [create an issue](https://github.com/NLthijs48/AreaShop/issues).

## Compile using the command line
1. Navigate to the directory you want the project in: `cd path/to/directory`.
1. Clone the repository: `git clone https://github.com/NLthijs48/AreaShop.git`.
1. Go to the cloned repository: `cd AreaShop`.
1. Make sure maven is installed (the `mvn` command is required), see [this guide](https://maven.apache.org/install.html).
1. Run a Maven build: `mvn install` (or `mvn package` if you don't want it in your local repository).
1. The result can be found in `AreaShop/target/`.

## Build options
There are a couple extra options you can use with the Maven build (add these options after the `install` command):
* **Source:** generate a jar file that has the sources of the project, add `-Dsources`
* **Javadoc:** generate javadocs to the given directory, add `-Djavadocs=path/to/target/folder`
* **Build number:** add a suffix to the build number (used by the Jenkins build server), add `-Dbuild.number=abc`
* **Copy jar file:** copy the resulting jar file to the given location (automatic installation on your test server), add `-DcopyResult=path/to/plugins/folder`