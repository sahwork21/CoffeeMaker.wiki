## Description
This is the guide on how to setup, unit test, and system test the CoffeeMaker system.

## Setting up the project
### Importing the CoffeeMaker Project into Eclipse

Clone the CoffeeMaker repository into a local repository on your device. If you cloned the repository on the command line you will have to add it to your Git Repositories view in Eclipse. If you cloned the repository with Eclipse's git tools the repo will appear in your Git Repositories view after a refresh.

After cloning in your repository and you are able to view it on the Git Repositories view you can begin the next steps.

To import the project
* Right-click on the package explorer.
* Select the option Import > Maven > Existing Maven Projects.
* Select your cloned CoffeeMaker repository for the "Root Directory" option and select the /pom.xml file.
* Click finish and your project will be imported.

### Application configuration with .yml file

To allow your database and application to communicate there is a .yml file that must be setup.

Create a copy of the file ```CoffeeMaker/src/main/resources/application.yml.template``` and title it ```CoffeeMaker/src/main/resources/application.yml```. Then add your MySQL database credentials to the application.yml file that says username and password.

**Do not rename the file application.yml or your credentials may be leaked. Do not put your credentials into the application.yml.template or they may be leaked**

### Checkstyle

To receive a full grade there must be no checkstyle errors on your files in ```src/main/java```. Update your checkstyle by selecting Window > Preferences > Checkstyle. Then select new and import the course's required checkstyle .XML file.

To check your main folder right-click ```src/main/java``` and select Checkstyle > Check code with checkstyle. Fix any warnings in your project to receive full credit.

### Unit Testing the application

Make sure your MySQL80 is running. Also, make sure your database tables are empty or dropped.

To run all unit tests right-click the file ```src/test/java``` and select Run as > JUnit Test. To test individual JUnit tests right-click the file or package and select Run > JUnit Test. 

### Running the application on localhost

Make sure your MySQL80 is running.

Select the CoffeeMaker project folder and right-click. Select Run as > Java Application then select CoffeeMakerApplication on the popup menu that appears. Go to your browser and type in the url ```localhost:8080``` to take your to CoffeeMaker on your browser.

If the application fails to load then your JDK is incorrect or you need to have Maven clean your project.

To get the right JDK select Window > Preferences > Java > Installed JREs > Add.
Then select Standard VM, next, and select the directory button next to JRE home. Find your JDK in your file system (usually it is in ProgramFiles/Java)
Select your JDK 11 and finish. Then select that JDK as the installed JRE and apply.

If that did not work check your application.yml has your information and the application.yml.template has no username and no password.

If the project failed and you have JDK 11 and your application.yml is okay your Maven build needs to be fixed.
Right-click on pom.xml > run as > maven clean
Right-click on pom.xml > run as > maven install


### Generating a Manager user and other roles

To generate a Manager user start the application and you will be presented with the sign-in page. Scroll down and click the button ```Generate Demo Users```. A Manager, Barista, and Customer will all be created if their username are not already taken. The credentials for the Manager are username: Manager password: Manager. The Barista and Customer follow the same pattern for their usernames and passwords.

To create a new Barista login as the Manager and select the Manager Baristas button. Then enter the username and password for the Barista you want to create. 

To create a new Customer select create account on the sign-in page. This will take you to the sign-up page where you can create a new Customer account.

## GitHub sharing

To share the project push the changes from your local repository to the remote git repository. **Make sure you are not on the main branch when pushing**. Create pull request from your branch into the development branch Make sure your project is building correctly in the GitHub actions. (No failing tests, the project builds, and no checkstyle errors in main).

## Backend information

the package ```src/main/java/edu.ncsu.edu.coffeeMaker.models``` contains all the classes that become JSON objects in the frontend and are saved to the databases. Any model you want to interact with using API endpoints needs the ```@Entity``` annotation and to extend the ```DomainObject``` class. These models also need a repository interface that implements JPARepository<[Name of Class], Long> and a Service class that contains a repository interface for the class.


## API information

API controller files are located in ```src/main/java/edu.ncsu.edu.coffeeMaker.controllers```

API endpoints need to have the ```@RestController``` annotation. These calls will be made by the frontend to access information in the database. The service classes for various models will be used to create, read, update, and delete objects.

To test API endpoints are properly saving data use the MySQL database application and check that the tables contain the correct information.

You can also test that get operation work correctly by running your project and typing in the URL ```localhost:8080/api/v1/[API Request]```. This will open a new page that shows you what your database contains in JSON form.

Any service class meant to facilitate CRUD operations with the database should have the ```@Autowired``` annotation. The annotation should be for a private field of type Service class. This annotation allows Java to objects to make SQL injections.

## Frontend information

HTML and JavaScript pages can be found in ```src/main/resources/templates```. There are folders containing the HTML and JS files for the various user roles in the system.

To create a Java Script file or tag add the information to the <script> tag or in the .js file.

```var app = angular.module('myApp', []); app.controller('ControllerName', function($scope, $http, $q) {}```



To use your javascript on your HTML page add the JavaScript code in a <script> tag inside the <\\head> tags

```<script> /*<![CDATA[*/ JavaScript code /*]]>*/ </script> or import with <script src=/page.js></script>```

Also include this line in your HTML page to allow your javascript to work.

```<html ng-app="myApp" xmlns:th="http://www.thymeleaf.org">```

To make sure your application routes properly modify the file RoutingController.java located in ```src/main/java/edu.ncsu.edu.coffeeMaker.controllers.routing```

## Testing rules

To create new unit tests make sure they use the ```@Transactional``` annotation if they have any database interactions. 

Use a MockMVC to test that API operations work in the backend before using them.

To System test start the application and use it as intended while checking that data changes properly.