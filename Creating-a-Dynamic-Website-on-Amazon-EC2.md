# Creating a Dynamic Website on Amazon EC2

<img width="859" alt="Screenshot 2023-11-25 at 2 22 52 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/395ed0f8-100c-4b68-9e58-a3820f41f000">

I'm thrilled to share the next exciting chapter in our AWS journey: Creating a dynamic website on EC2 for your café that not only showcases your offerings but also enables customers to place orders seamlessly. Building on our previous project of creating and hosting a static website, we'll now explore how to elevate your café's online presence. I will use my project 2 as a guide and walkthrough to provide context.

<img width="752" alt="Screenshot 2023-11-25 at 1 24 19 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/15b1f11c-9305-4b70-a3b6-652db6e414d2">

**Task 1: Launch an EC2 instance in your AWS account.** 

Remember to choose an instance type that suits your application's needs. (As shown above, Alxafrica did this before we started the project.) If you are starting from scratch check it out from YouTube. If you do it successfully, your architecture should look like below. 

**Pro Tip:** Efficiency is Key!

<img width="788" alt="Screenshot 2023-11-25 at 1 24 01 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/94137e08-f2a4-43fe-aa58-a5e80b6a9ba6">

**Task 2: Connecting AWS Cloud9 IDE to Your EC2 Instance**

In the search box next to Services in your console, search for and select Cloud9, to go to the AWS Cloud9 console. Access AWS Cloud9 and create a new environment. Connect it to your existing EC2 instance by clicking "open" from the running instance. This provides a collaborative and integrated development environment right in your browser.

<img width="957" alt="Screenshot 2023-11-25 at 1 49 37 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/bd632f72-a933-4dc1-bc46-8c0164634b2b">

_In simple terms, AWS Cloud9 is like your café's virtual kitchen – a place where the magic happens. By connecting it to your EC2 instance, you're ensuring seamless collaboration between your development environment and the server where your website lives. By using the AWS Cloud9 environment, you have no need for manual key pairs or SSH connections. The integrated development environment is at your fingertips._

**Task 3: Analyzing the LAMP Stack Environment**

<img width="864" alt="Screenshot 2023-11-25 at 4 00 58 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/c484ccff-3c04-4dc6-bfe3-8604a9784ca1">

Uncover the magic behind the scenes:
Check the OS Version:
Run _cat /proc/version_ to discover your Amazon Linux instance. Think of it as the heartbeat of your café's digital presence.
Web Server, Database, PHP Details:

Peek into your LAMP stack with _sudo httpd -v_ and _mysql --version_.

**Pro Tip:** Run these one after the other.

Ensure they're not just installed but also set to start automatically after any future EC2 restart.
Use _sudo chkconfig_ to ensure services start automatically. No need to worry about forgetting to kick-start your web server and database.

<img width="717" alt="Screenshot 2023-11-25 at 3 59 46 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/e2cc62c8-4efa-4c51-9f03-03ad458a316a">

**Task 4: Making the Website Accessible**

Make the AWS Cloud9 editor work seamlessly with your Apache web server by creating a symlink from the default editor workspace to /var/www.
Create a simple test webpage in the CaféWebServer's www directory using the AWS Cloud9 editor.
**Pro Tip:** Ensure you can load your webpage from the internet. Verify and update security group configurations to allow inbound HTTP traffic on TCP port 80.

**Task 5: Installing the Café Application**

Now, let's make all the changes to a dynamic café application:
* Download and Extract Files:
Fetch application files using commands like wget and extract them with tar -zxvf.
* Configure Application Parameters:
Leverage AWS Systems Manager Parameter Store to manage application parameters efficiently.

<img width="576" alt="Screenshot 2023-11-25 at 4 00 18 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/783c09e9-274b-43e1-bf50-58f2140e7355">

**Pro Tip:** Test the Café Website by ensuring your website is running smoothly. Don't forget to resolve any potential issues for a flawless experience.

**Task 6: Creating Development and Production Websites in Different AWS Regions**

Create an Amazon Machine Image (AMI) of your EC2 instance. 
Launch a new instance from the AMI in a different AWS region to fulfil the café's dream of having development and production environments.
**Pro Tip:** Duplicate the Magic!

**Task 7: Verifying the New Café Instance**

Verify your new instance in the Oregon Region. 
Copy the IPv4 public IP address and witness your café's website magic in a new AWS region.
**Pro Tip:** Double-Check for Perfection!

<img width="894" alt="Screenshot 2023-11-25 at 2 28 10 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/e3fcc468-da4b-4016-8ecc-fc479c3e2136">

Embarking on this journey to create a dynamic website for your café not only enhances the customer experience but also showcases the power of AWS in transforming your business. If you went through all the steps diligently and carefully, your architecture should look like this.

<img width="825" alt="Screenshot 2023-11-25 at 1 24 09 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/80deb65e-d92c-4500-aa26-352f447beafb">

Remember, the cloud is a vast landscape, and by taking these steps, you're not just creating a website; you're setting the stage for a resilient, scalable, and future-ready café. Stay tuned for another AWS Hands-on project breakdown.
Happy coding! ☕️💻 


