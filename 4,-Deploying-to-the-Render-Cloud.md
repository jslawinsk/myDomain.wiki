These instructions detail how to deploy to the Render cloud using the H2 database and a Github repository.

# Why Render

Render does not require a credit card for hobby and student projects. This simplifies life as I will not need to monitor a credit card in order to avoid miscellaneous charges from appearing.

# Create a GitHub Project

The code may be downloaded (Cloned) locally then added to Github as a new project. The project may also be forked which would maintain the links to the original project.

https://github.community/t/the-difference-between-forking-and-cloning-a-repository/10189

## Edit application.properties File

Edit the application properties file located in src/main/resources/application.properties. This may be edited directly in GitHub or pulled locally then pushed to the GitHub project/branch.

### Enable H2 Database

H2 is an in memory database packaged with the application via the pom.xml dependency. This allows for an easier application install because the procedure for setting up a new database is not required. Comment out the PostGreSQL properties and uncomment the H2 prtoperties by adding and removing a #. The following is an image of the completed changes.

![H2 Properties](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/h2properties.png)

### Set Create Database Property

Set the following property to create the database when the application is launched.

![H2 Properties](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/h2propertiescreatedb.png)

### Set Create Test Data Property

To have the application create a sample set of test data set the testdata.create property to true. This will create a user id of ADMIN with password admin.

![Test Data](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/testdataproperties.png)

# Create A Render Project

Navigate to Render and create and account or sign in to an existing account. The basic free tier will suffice for initial deployment.

https://render.com/

## Create New Render App

![Render New](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew.png)

Enter a application name which has not already been used in Render. Press the Create App button.

![Render New 2](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew2.png)

### Connect Heroku to Github

On the Deploy tab select GitHub as the Deployment Method.

![Render New 3](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew3.png)

Press the Connect To GitHub button.

![Render New 4](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew4.png)

Provide GitHub repository information and credentials, select search and connect to the correct repository.

![Heroku New 5](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew5.png)

Render will vierify and indicate Github Connectivity.

![Render New 6](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew6.png)

### Deploy The Application in Render

Under Manual Deploy press the Deploy Branch Button

![Render New 7](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew7.png)

Logs will scroll and indicate if the application was deployed. On the top right the More / View Logs may be used to view application Information.

![Render New 8](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew8.png)
![Render New 9](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew9.png)

Select open App from the top of right button to launch the application. A default user of ADMIN with password admin should have been created.

![Render New 10](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew10.png)
![Render New 11](https://github.com/jslawinsk/myDomain/blob/master/documentation/renderdeploy/herokuNew11.png)

Any changes to data will be reset each time the application is deployed. To make the data store persist a database such as PostGreSQL will need to be deployed.

