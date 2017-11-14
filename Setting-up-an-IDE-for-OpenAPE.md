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
  * open a command line,
  * Create a file ```Settings-Security.xml``` in  ```<user_home>/.m2``` folder 
  * type ```mvn --encrypt-master-Password```,
  * add the following Content:
    ````
     <securitySettings>
         <master></master>
     </securitySettings>
  * Type in your Password.
  * copy the encrypted Password to your  ```Settings-security.xml```.xml``` and place it between the opening and closing ```master``` tags.
* Provide the Server Access data:

  