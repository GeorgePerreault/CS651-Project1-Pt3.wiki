1. An S3 Bucket was created and unchecked "Block all public access" option
![image](https://github.com/user-attachments/assets/8ee10208-6fc8-4bd7-9b3c-b9ef295c0905)

2. Enabled Static website hosting for the bucket, by going to the "Properties" tab, "Enable" Static website hosting, and choosing our sites index.html file
![image](https://github.com/user-attachments/assets/cf27a291-ee23-4e71-87b3-b88c36dd4aa4)

3. Uploaded the website files to the bucket
![image](https://github.com/user-attachments/assets/549a1337-d6a5-4f52-a8a6-b645b582639c)

4. Made the files public under the bucket policy
![image](https://github.com/user-attachments/assets/b203ab06-32d1-4ea7-8a02-7b62bf18d774)

5. Found the URL for the website from the bucket website endpoint
![image](https://github.com/user-attachments/assets/43b349e7-96c6-45cb-84be-446a6b1629da)

Website Link: http://project1bucketforcs651.s3-website-us-east-1.amazonaws.com
![image](https://github.com/user-attachments/assets/21d1c71b-a7e1-46f4-bdf2-7b69d39033e4)
Youtube Link: https://youtu.be/JD1ub108p5s


The costs involved would be:

Storage: $0.023 per GB per month,
Data Transfer: $0.09 per GB,
GET Requests: $0.0004 per 1000 requests


AWS S3 Setup for Mac:

YouTube Link = https://www.youtube.com/watch?v=ZgD3jEvvef8

Website:  http://abcdefgpwang.s3-website-us-east-1.amazonaws.com/

1. Create an S3 Bucket:

![Screenshot 2025-03-05 at 3 38 21 PM](https://github.com/user-attachments/assets/6268aa40-7c0a-42e2-9878-8d7bda47e609)

2. Upload Website Files

![Screenshot 2025-03-05 at 3 43 15 PM](https://github.com/user-attachments/assets/d16bf1a9-6336-49e7-a1ce-651bd8fd9ce4)

3. Enable Static Website Hosting

![Screenshot 2025-03-05 at 3 47 38 PM](https://github.com/user-attachments/assets/7f156313-f998-4a88-b8e7-11d39f846631)

4. Set Bucket Policy (Public Access)

![Screenshot 2025-03-05 at 6 32 21 PM](https://github.com/user-attachments/assets/cbd8bc70-17b5-4709-bcc8-fd21b19deb92)


5. Test Website


![Screenshot 2025-03-05 at 6 34 18 PM](https://github.com/user-attachments/assets/ce2fdf8f-01aa-4a19-a77d-69c6cf90a3bf)

![Screenshot 2025-03-05 at 6 34 52 PM](https://github.com/user-attachments/assets/a84ebbcf-ab13-4161-ae09-88e153184685)





AWS S3 Setup for Mac:

YouTube Link = https://www.youtube.com/watch?v=ZgD3jEvvef8

1. Create an S3 Bucket:

![Screenshot 2025-03-05 at 3 38 21 PM](https://github.com/user-attachments/assets/2ef84b31-9afd-40cc-ac84-3c961447a808)


2. Upload Website Files

![Screenshot 2025-03-05 at 3 43 15 PM](https://github.com/user-attachments/assets/496c0623-6d7a-41d6-8ace-6660fc481863)

3. Enable Static Website Hosting

![Screenshot 2025-03-05 at 3 46 31 PM](https://github.com/user-attachments/assets/e5a68030-12ba-45ef-824c-10d4035ffdc0)

![Screenshot 2025-03-05 at 3 47 38 PM](https://github.com/user-attachments/assets/ed8d5c81-2f5e-4da4-8634-ed87f24a8ff0)

4. Set Bucket Policy (Public Access)

![Screenshot 2025-03-05 at 6 32 21 PM](https://github.com/user-attachments/assets/883233de-ec98-4588-b35b-15ea2c09a010)

5. Test Your Website

![Screenshot 2025-03-05 at 6 34 18 PM](https://github.com/user-attachments/assets/fadc227b-e987-4229-8a1a-56c61f770454)

![Screenshot 2025-03-05 at 6 34 52 PM](https://github.com/user-attachments/assets/4eeed3c2-3c46-4398-8b95-650c15f1f358)



Special Issue 1 – What happens when an instance stops running?

Data Loss on Stop

Key Issue:
When you stop an EC2 instance, the data on the root volume (Ephemeral Storage) may be lost if it's an instance store volume.

Solution - Create AMI Backup:
Before stopping, create an Amazon Machine Image (AMI).
AMI captures:
System configuration
Installed software
Data on the root volume (if using EBS, data is retained)
Steps to Create AMI
Go to EC2 Console → Instances.
Select the instance.
Actions → Create Image.
Name your AMI and configure storage options.
Create the AMI.
Reinstating Instance
When you want to restore, launch a new EC2 instance using the saved AMI.
It will be an exact copy of the original system.
Cost Considerations
Storing AMIs incurs S3 storage costs.
Standard storage rates apply (around $0.023/GB per month).
Additional snapshot storage costs apply for incremental backups.
Special Issue 2 – What happens when you reboot the instance?
Key Issue:
When you reboot an EC2 instance, the public IP address changes.
This breaks any previously shared URLs.
Solution 1 - Use Elastic IP (EIP)
Elastic IP is a static IPv4 address you can assign to an instance.
Even after reboot or stop/start cycles, the Elastic IP remains the same.
Steps to Assign Elastic IP
Go to EC2 Console → Elastic IPs.
Allocate a new Elastic IP.
Associate it with your EC2 instance.
Cost Considerations
Elastic IP is free if assigned to a running instance.
If you reserve but do not associate it, AWS charges approximately $0.005 per hour.
Solution 2 - Use Domain Name + Dynamic DNS
Another option is to link your EC2 instance to a custom domain name using Route 53.
When IP changes, you can manually update the DNS record to point to the new IP.
Less convenient than Elastic IP, but a valid approach if you want to use your own domain.


