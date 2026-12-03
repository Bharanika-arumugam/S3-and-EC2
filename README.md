# CLOUD-STORAGE-CREATION-S3-AND-LAUNCHING-AN-EC2-INSTANCE-IN-AWS-
# NAME : Bharanika A S
# REGISTER NUMBER : 212224040048
# Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS.

# Procedure
a) Steps to Create a first S3 Bucket:

Step 1: Sign in to the AWS Management Console Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service In the console, type S3 in the search bar and select S3 to open the service dashboard. 
Step 3: Create Bucket Click the Create bucket button. 
Step 4: Configure Bucket Settings

• Bucket name: Choose a globally unique name. • AWS Region: Select the region where you want to store your data.

Step 5: Object Ownership Choose between: ▪ ACLs disabled (recommended) – Bucket owner has full control. ▪ ACLs enabled – Control access via access control lists.

Step 6: Block Public Access Settings By default, all public access is blocked. Leave it as-is unless you need public access.
Step 7: Bucket Versioning (optional) Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional) Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional) Add tags, configure logging, etc. Step 10: Create the Bucket Click Create bucket at the bottom of the page.

b) i. Steps to launch an EC2 Instance

Go to the EC2 Dashboard in AWS Console.

Click on “Launch Instance”.

Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).

Select an instance type (e.g., t2.micro for Free Tier).

Create or choose a key pair for SSH access.

Configure network settings (use default VPC/subnet).

Configure storage (default root volume is fine).

Review the settings and click “Launch Instance”.

Wait for the instance to enter the running state.

c) Step 3: Connect to Your Instance

• Linux: Use SSH command with your .pem key. • Windows: Use RDP with decrypted admin password.

d) Steps to Clean Up (Terminate the Instance)

Go to EC2 Instances.
Select your instance → Instance State → Terminate.
# Snap Shots:
# Snap Shot 1: Simple Storage Service (S3):

<img width="1857" height="1156" alt="Screenshot 2026-12-02 085826" src="https://github.com/user-attachments/assets/bff8fc53-8269-46b5-a8e9-8c3830ddc7f1" />
<img width="1901" height="757" alt="Screenshot 2026-12-02 085922" src="https://github.com/user-attachments/assets/476abdb4-4b02-4751-b192-e39de53d7617" />

# Snap Shot 2: EC2 (Elastic Compute Cloud) – Instance
<img width="1903" height="1016" alt="Screenshot 2026-12-02 090603" src="https://github.com/user-attachments/assets/5b69ab0c-c18d-4d53-b67e-c944ba63a695" />
<img width="1827" height="876" alt="Screenshot 2026-12-02 090950" src="https://github.com/user-attachments/assets/3e0cb3aa-25cb-497a-9a39-65693af60670" />

<img width="1887" height="778" alt="Screenshot 2026-12-02 090643" src="https://github.com/user-attachments/assets/b28729f4-975a-406f-b313-196f34156cd5" />

# Snap Shot 3:  Stopping EC2 (Elastic Compute Cloud) – Instance

<img width="1907" height="770" alt="Screenshot 2026-12-02 091103" src="https://github.com/user-attachments/assets/c74fe25e-13bd-4c98-aa78-ed10529e0131" />


# Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS
