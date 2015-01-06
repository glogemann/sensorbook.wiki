#Setting Up Sensorbook

##Step 1: Create a SQL Database: 
Sensorbook requires a SQL database to store all current sensor data and also additional metadata of each sensor. 
Create a SQL Database in your local and note the access information.
![<setup SQL Database>](http://serialhub.azurewebsites.net/gitpictures/sql1.png)

##Step 2: Create a Website Instance.
Sensorbook can run on a simple Azure website. And can be cloned directly from the GIT project. Alternatively you can upload the files of the GIT repository using FTP. 
Create a Website that is located in the same area as the SQL Database and connect this with the SQL database. This requires the SQL database credentials from the step before. 
![](http://serialhub.azurewebsites.net/gitpictures/website1.png)

Now configure the Website and “Setup deployment from source control”. Chose GIT and login in with your GIT credentials. Connect the Website to the “sensorbook” repository as shown below.  
![](http://serialhub.azurewebsites.net/gitpictures/website2.png)

Then clone the site. 
![](http://serialhub.azurewebsites.net/gitpictures/website3.png)

