In my previous article, I demonstrated how to create a dynamic website on EC2 instance to accept orders using my hands-on project from the AWS challenge lab as an example. Now, the café is doing well and hence their database has grown and needs more attention. Today, I want to share a comprehensive guide on how to migrate a MariaDB database that currently runs on an EC2 instance to a MariaDB database hosted on Amazon RDS. On Amazon RDS, tasks such as data backups, database administration, upgrades and patches are automated. All these are at an optimized cost. 

So this is a crucial step in evolving our café's website, allowing it to handle orders more efficiently and reliably. Let's dive into the process using my third project as a guide:


**Task 1: Creating an RDS Instance**

To kick things off, we need to create an RDS instance tailored to our needs. Follow these steps:

1. Navigate to the RDS service in the AWS Management Console.

2. Choose "Create Database" and configure your RDS instance with the specified settings. This is what I used for my work. For guaranteed results, follow them.

 Engine type: MariaDB

 Templates: Dev/Test

 DB instance identifier: CafeDatabase

 Username: admin

 Password: Caf3DbPassw0rd!

 DB Instance Class: db.t2.micro

 Storage type: General Purpose (SSD)

 Allocated storage: 20 GiB

 Disable standby instance

Place in the Lab VPC, using the specified security group, and choose the first    Availability Zone.

Use the default TCP port 3306.

Enhanced monitoring is not supported.

Remember not to wait for the database to finish creating; proceed to the next step after initiating the creation process.

You should have something like this.


**Task 2:   Analyzing the Existing Café Application Deployment**

1. Open the EC2 Console in your AWS console under "services" and select "Running Instances."

2. Click on the Instance and test the café application by loading it in a browser tab using the EC2 instance's public IP address.

3. Verify the functionality by navigating to the Menu page, changing the quantity, submitting an order, and checking the Order History.

Order History

4. Connect to the EC2 instance using AWS Systems Manager to access a terminal session in the browser.


**Task 3: Working with the Database on the EC2 Instance**

1. In the terminal, observe details of the locally installed MariaDB database.

   _service mariadb status_

   _mysql --version_

MariaDB 

2. Access the AWS Systems Manager console, navigate to Parameter Store, and copy the /cafe/dbPassword parameter value.

3. Connect to the database using the terminal-based MySQL client:

  _mysql -u root -p _

4. Observe and confirm the data in the existing database.

5. Exit the SQL client and capture existing data using the mysqldump utility:

_mysqldump --databases cafe_db -u root -p > CafeDbDump.sql_

   

**Task 4: Working with the RDS Database**

1. Return to the RDS service console and confirm the availability of the cafedatabase RDS instance.

2. Establish a network connection from the terminal on the EC2 instance to the new RDS instance.

Pro Tip: Ensure you can run the show databases; command successfully.

Now, let's proceed to import data into the RDS database instance and configure the application to use the new database.

Task 5: Importing Data into the RDS Database Instance

1. Import the data exported earlier to the RDS database using this command:

   mysql -u admin -p --host <rds-endpoint> < CafeDbDump.sql

2. Confirm that the data was imported by connecting to the RDS database and checking for orders.


**Task 6: Connecting the Café Application to the New Database**

1. Return to the AWS Systems Manager console and navigate to Parameter Store.

2. Update the application's PHP code to use the new RDS database connection information.

3. Confirm that the web application now uses the new database.

4. Stop the locally running database on the EC2 instance:

   sudo service mariadb stop

5. Test the application by placing an order and checking "Order History".

If everything works well, then voilá! Your architecture now looks like this


Architecture after RDS migration

Congratulations! 🎉 You've successfully migrated your café's database to Amazon RDS, enhancing its scalability and reliability. This guide should help you navigate the process smoothly. If you encounter any issues, refer to the provided tips or feel free to ask for assistance.

Remember, embracing cloud services like Amazon RDS can significantly improve the performance and resilience of your applications. Stay tech-savvy, and happy coding! 💻🚀 #AWS #DatabaseMigration #AmazonRDS #MariaDB #CloudComputing