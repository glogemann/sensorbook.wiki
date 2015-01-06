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
![](http://serialhub.azurewebsites.net/gitpictures/website4.png)

The website now contains all required PHP and files. Best is to disconnect from the GIT repository as you have to modify some files with your credentials. Those should not make the way to the GIT repository. 
To modify the files enable “Edit in Visual Studio Online” 
![](http://serialhub.azurewebsites.net/gitpictures/website5.png)

Also change the start file of the website to “hostingstart.php” and move this to the top of the list. 
![](http://serialhub.azurewebsites.net/gitpictures/website6.png)

![](http://serialhub.azurewebsites.net/gitpictures/website7.png)

##Step 3: create a storage to save Sensor data history. 
Sensorbook saves current data in the SQL database but also logs all requests and transactions in a table storage. 
Create the store in the same location as the SQL Database and the Website.
![](http://serialhub.azurewebsites.net/gitpictures/storage1.png)

##Step 4: configure the PHP script: 
Finally the PHP scripts must be setup with the credentials for the SQL Database, and the storage Account. Also you need to define the “Master access token” that must be sent with every request to have general access to the site. Also there is an admin token that allows to manage Sensor Metadata.
Best is to open the previously cloned site with Visual studio Online.
 
* Select the file “configdata_sample.php” and rename it to “configdata.php”
![](http://serialhub.azurewebsites.net/gitpictures/config1.png)

* Add the Database server url (go to “Show Connection Strings” in the AZURE SQL Databses Dashboard) 
![](http://serialhub.azurewebsites.net/gitpictures/config2.png)

* Add User and Password of the Database
![](http://serialhub.azurewebsites.net/gitpictures/config3.png)

* Add the database Name ($db)
![](http://serialhub.azurewebsites.net/gitpictures/config4.png)

* Now Add the Table storage Connection string this is constructed from the account name and the primary key. (Go to “Manage Access Keys” in the Table Store Dashboard)
replace the “mysensorbook” and the key content but keep the format as shown in the example below. 
![](http://serialhub.azurewebsites.net/gitpictures/sconfig5.png)

![](http://serialhub.azurewebsites.net/gitpictures/sconfig6.png)

* To secure your instance of sensorbook you need to define an “Accesstoken”. This is used by every sensor and to create a sensor. Also you need to define a “Adminkey” this is used by the configuration tools to access all sensors and Manage the Metadata. 

##Step 5: init the Database. 
Finally you need to create the table format in the database. Open the http://<website>/init.php. If this returns no error Sensorbook is ready to go. If you have defined an Accesstoken then you need to add “ ?t=<accesstoken>”.  
It is also recommended to delete this file after this. 











