AreaShop is a Maven project with a couple of modules (these modules are to support multiple versions of the dependencies). If you are familiar with Maven then you should be able to build AreaShop easily.

#### Cloning the repository
You can clone the AreaShop repository here from GitHub to your local computer, if you have the GitHub Windows client installed then you can simply click the `Clone in Desktop` button on the bottom right corner of the page. Otherwise you can use the `git clone` command. If you don't know how to use git or have no interest in using it then you can also simply click "Download ZIP" to download the project.

#### Creating a project
Now you can create a project with your IDE, since I'm using Eclipse this guide will use that, but the same actions can be performed with other IDE's (just Google to find how to do it with your IDE). If you cloned the git repository then you can create a project based on that (import as Maven project), otherwise you can create a new empty Java project and add the files manually.

#### Dependencies
Maven handles all dependencies required to build Shop, if you are not using Maven you will need to add the dependencies manually, you can check the `/AreaShop/pom.xml` file for the exact versions AreaShop uses for each dependency (the minimal requirements listed in the installation instructions should match this).

#### Compile
Use `Run as > Maven Install` on the parent project (using the pom.xml in the root folder) or use `mvn install`. After running the as a Maven install you can find the `AreaShop.jar` file in the `/AreaShop/target/` folder. That plugin file can be loaded on your server.

There are a couple extra options you can use with the Maven command:
* **Source:** generate a jar file that has the sources of the project, add `-Dsources`
* **Javadoc:** generate javadocs to the given directory, add `-Djavadocs=path/to/target/folder`
* **Build number:** add a suffix to the build number (used by the Jenkins build server), add `-Dbuild.number=abc`
* **Copy jar file:** copy the resulting jar file to the given location (automatic installation on your test server), add `-DcopyResult=path/to/plugins/folder`