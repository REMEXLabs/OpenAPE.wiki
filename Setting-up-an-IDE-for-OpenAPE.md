# Setting up an IDE for OpenAPE
On this page we describe everything you Need to now if you want to develope with OpenAPE.

## Prerequisites
* Maven 3.x,
* Git,
* an IDE, e.g., the Eclipse IDE for Standard Java Developers.

## Setting up the OpenAPE Project in your IDE
* Checkout the OpenAPE repository to your local System.
* Import it as a new Maven Project into your IDE.

## Automated deployment mechanism   
The OpenAPE Project Supports an fully automated deployment process. In order to make use of it you Need to complete the following steps:
* create a Maven master Password. Therefore you Need to:
  * Create a file ```Settings-Security.xml``` in  ```<user_home>/.m2``` folder 
  * open a command line,
  * type ```mvn --encrypt-master-Password```,
  * add the following Content:
    ````
     <securitySettings>
         <master></master>
     </securitySettings>
  * Type in your Password.
  * copy the encrypted Password to your  ```Settings-security.xml```.xml``` and place it between the opening and closing ```master``` tags.
* Provide the Server Location data:
  * Create a ```Settings.xml``` file in your ```<user_home>/.m2``` Folder,
   * add the following content
  ```
  <settings>
      <profiles>
            <profile>
                  <id>openape</id>
                  <properties>
               <!-- The Server to which your OpenAPE Application is deployed <<>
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
   * add the required Information from your Server to the ```<openape.host> and ```<openape.installdir``` properties.
* Provide the Server Access data:  
 * Go to your ```<maven_home>```/conf```Folder and open ```Settings.xml```.
  * Add a new Server configuration by adding the following Code to the ```<servers``` tag:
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
    * copy it to the ```<password```> tag.

From now on you should be able to execute ```mvn install```.