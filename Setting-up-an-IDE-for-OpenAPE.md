# Setting up an IDE for OpenAPE
On this page we describe everything you Need to now if you want to develope with OpenAPE.

## Prerequisites
* Maven 3.x,
* Git,
* an IDE, e.g., the Eclipse IDE for Standard Java Developers.
* MongoDb 3.4.x

## Setting up the OpenAPE Project in your IDE
* Checkout the OpenAPE repository to your local System.
* Import it as a new Maven Project into your IDE.

## Installing MongoDB
A MongoDB must be setup in order to run OpenAPE from your IDE. For further instructions go to ``Setup database and server/setup MongoDB`` read the readme.txt and execute the setup.js.


## Running OpenAPE from your IDE
In Eclipse you can start OpenAPE like a regular Java project by pressing f11. If you receive a message that the main method is not specified look for the ``Main``  Class. There you will find the main method.
Navigate your browser to ``localhost:4567``  to see the OpenAPE landing page.
 

## Automated deployment mechanism   
### Setup
The OpenAPE Project Supports an fully automated deployment process. In order to make use of it you Need to complete the following steps:
* create a Maven master Password. Therefore you Need to:
  * Create a file ```Settings-Security.xml``` in  ```<user_home>/.m2``` folder 
  * add the following Content:
```
<settingsSecurity>
    <master></master>
</settingsSecurity>
```
  * open a command line,
  * type ```mvn --encrypt-master-password```,
  * Type in your Password.
  * copy the encrypted Password to your  ```Settings-security.xml```.xml``` and place it between the opening and closing master``` tags.
* Provide the Server Location data:
  * Create a ```Settings.xml``` file in your ```<user_home>/.m2``` Folder,
   * add the following content
```
<settings>
    <profiles>
        <profile>
            <id>openape</id>
            <properties>
                <!-- The Server to which your OpenAPE Application is deployed -->
                <openape.host> </openape.host>
                <!-- The Folder on your host -->
                <openape.installdir> /dev.openape.gpii.eu</openape.installdir>
            </properties>
        </profile>
    </profiles>

    <activeProfiles>
        <activeProfile>openape</activeProfile>
    </activeProfiles>
</settings>
```
   * add the required Information from your Server to the ```<openape.host>``` and ```<openape.installdir>``` properties.
* Provide the Server Access data:  
 * Go to your ```<maven_home>```/conf```Folder and open Settings.xml```.
  * Add a new Server configuration by adding the following Code to the ```<servers>``` tag:
  ```
  <server>
      <id>myopenape</id>
      <username></username>
      <password></password>
  </server>
  ```
  *  Add the user Name and Password for your openAPE Server. If you want to use an encrypted Password (recommended) do the following:
    *   go to the command line,
    * type ```mvn --encrypt-password```
    * type in your Password,
    * copy it to the ```<password>``` tag.

It might be helpful to setup two different profiles in order to enable the deployment to a production and a testing environment.

### Building OpenAPE
Open the command line and move to the folder with your OpenAPE maven project.
if you execute ``mvn package``  the project is build as in the regular maven life cycle.
If you execute ``mvn install``  the regular maven install is executed. Additionally the builded war file is deployed to the locations specified in your settings.xml. This might take a minute or so.

### Typical errors
This are the most likely occuring errors:
*  The script does not finish:
  It is likely that you do not have the apropriate accessrights for the folder to which you want to deploy your war file.
* The script is breaking:
  Again, check the accessrights of your deployment folder. Also, check the linefeeds of the prepare.sh and install.sh files in folder server/src/installation. They must be set to``lf`` and not to ``crlf``.
* Script breaks because of failing Unit tests:
  Sometimes it is not possible to fix the Unit tests immediately. You can skip all test with the ``-DskipTests`` option. In order to do so type ``mvn package -DskipTests``  on the command line (same for install).
* Script is breaking after a long time:
  Make sure that your mongodb is running/is correctly setup. 