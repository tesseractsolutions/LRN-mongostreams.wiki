### Step1 -Take a backup of your database using following command(Open new terminal)

**$mongodump --port 2000**
	 
![mongodump](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongodump.png)

**This backup data is present in the following location**

**/var/lib/mongo/dump/**

### Step2 - Now to migrate mongodb version from 3.4 to 3.6 you have to stop mongodb server.

**$ sudo service mongod stop**


### Step3 - Now remove the binaries of mongodb 3.4 by using following command

**$sudo yum remove -y mongodb-org**

![mongodelete](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongodelete.png)
        
**$sudo yum remove -y mongodb-org-server**

![remove-server](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/server.png)
	 
**$sudo yum remove -y mongodb-org-shell**

![shell-remove](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/shell.png)
	 
**$sudo yum remove -y mongodb-org-tools**

![tools-remove](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/tools.png)
        
**$sudo yum remove -y mongodb-org-mongos**

![mongos-remove](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongos.png)
	 
### Step4 – Now create new file for mongodb-org-3.6.repo in /etc/yum.repos.d /  location and insert following script in that file.

**[mongodb-org-3.6]**

**name=MongoDB Repository**

**baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.6/x86_64/**

**gpgcheck=1**

**enabled=1**

**gpgkey=https://www.mongodb.org/static/pgp/server-3.6.asc**

### Step5 - Now run following command to install binaries for mongodb-3.6

**$ sudo yum install mongodb-org**

![mongo-org](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongo-org.png)	
       
**Type “y” and press enter**

![mongo-y](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongo-org-y.png)
 
**Now again start mongod service using following command**

**$ sudo service mongod restart**

### Step6 - Now start your mongodb instance of version 3.6 using following command

**$mongod --dbpath /home/BDG/mongo1 –logpath   /home/BDG/mongo1/log/mongod.log –port 2001**

### Step7 – Now run following command in new terminal to enter into mongo shell

**$ mongo –port 2001**	

![mongorun](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongorun.png)
 
### Step8 - Now restore your data from the dump folder to the new version using following command(In new terminal)

**$ mongorestore --dir /var/lib/mongo/dump/ --port 2001**

![mongrestore](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongorestore.png)

**Now you can see your database and collections in new mongo server.**

![mongo-db](https://github.com/tesseractsolutions/LRN-mongostreams/blob/image/mongo-db.png)
 
**Like this you can migrate from one mongdb version to another version.**




