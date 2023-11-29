Welcome to the AWS-Cloud-Projects wiki!
# Creating a Static Website on Amazon s3

<img width="1227" alt="Screenshot 2023-11-11 at 1 35 23 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/0c3ec587-06a6-411d-8cb2-db43592036af">


In this article, I'll delve into the process of creating and hosting a static website on Amazon S3, using my recently completed project as a guide. 

<img width="488" alt="Screenshot 2023-11-11 at 1 50 47 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/4d37b358-e62f-4e40-8db6-208d66b72f91">

Let's break down the key tasks involved in this endeavour.

1. Creating an S3 Bucket to Host Your Static Website

Step 1: Log in to your AWS Management Console and navigate to the S3 service.

Step 2: Click on "Create Bucket" and provide a unique name, ensuring it aligns with DNS naming conventions.

Pro Tip: Choose a region strategically based on your target audience for optimized latency.


2. Uploading Content to Your S3 Bucket
<img width="1185" alt="Screenshot 2023-11-09 at 6 49 41 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/f6dc8284-d83a-40e4-ad75-9127ca2c8415">

Step 1: Within your newly created bucket, click on the "Upload" button.

Step 2: Select your website content files and upload them.

Pro Tip: Organize your files into a folder structure for better management.


3. Creating a Bucket Policy to Grant Public Read Access
<img width="644" alt="Screenshot 2023-11-29 at 2 20 31 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/2230657d-6aeb-4824-8f93-673bac76c9f3">

Step 1: Navigate to the bucket properties, select "Permissions," and then "Bucket Policy."

Step 2: Add a policy allowing public read access. Be specific about the resources.

Pro Tip: Leverage the AWS Policy Generator for syntax and policy structure.


4. Enable Versioning on the S3 Bucket
<img width="726" alt="Screenshot 2023-11-29 at 10 44 47 AM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/061bdee6-e5d8-4736-8520-8e3f08d06833">

Step 1: In the bucket properties, choose "Versioning" and enable it.

Pro Tip: Versioning helps in maintaining different versions of your files, providing a safety net against accidental deletions.


5. Setting Data Lifecycle Policies in S3
<img width="1218" alt="Screenshot 2023-11-11 at 2 34 10 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/62139859-0d6b-4e49-95b8-cbe04eccad9b">

Step 1: Under the Management tab, select "Lifecycle."

Step 2: Define rules for transitioning and expiring objects.

Data lifecycle configuration

Pro Tip: Utilize intelligent lifecycle policies to automatically move infrequently accessed data to lower-cost storage classes.


6. Enable Cross-Region Replication for Disaster Recovery

Step 1: Navigate to the replication section in your bucket properties.

Step 2: Set up rules for cross-region replication.

Pro Tip: Choose a region geographically distinct from your primary region for effective disaster recovery.
<img width="994" alt="Screenshot 2023-11-11 at 2 08 52 PM" src="https://github.com/JamesDarko/AWS-Cloud-Projects/assets/59957970/1390362a-c38d-459d-9e6a-dc90c374258b">


Architecture Best Practices

Use CloudFront: Implement Amazon CloudFront in front of your S3 bucket for content delivery acceleration and enhanced security.

Security Considerations: Leverage AWS Identity and Access Management (IAM) roles and carefully define permissions.

Monitor and Optimize: Set up AWS CloudWatch metrics for monitoring, and regularly review and optimize your S3 storage costs.

By following these steps and best practices, you'll establish a robust foundation for hosting your static website on Amazon S3. Remember, a well-architected solution not only ensures reliability but also sets the stage for scalability as your website grows. Stay tuned for a step-by-step walkthrough of all my hands-on Projects. Happy hosting!