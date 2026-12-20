# AWS s3 Lab
Date : December 8, 2026
School kept me busy, but I'm back to sharing my learning journey!

 I just worked through AWS Module 6 on storage and got hands-on with Amazon S3: (Simple Storage Service)—an object storage service built for high durability and scalability where data lives as objects (data, metadata, and a unique key) inside buckets rather than a traditional file system.

- Created my first S3 bucket in the Europe (Stockholm) region
- Made a folder inside it and uploaded an image (Standard storage class)
- Checked the Permissions tab and saw that Block all public access is ON by default, so my bucket stays private unless I choose otherwise
  

![Bucket created](01-bucket-created.jpg)
![Folder upload](02-folder-upload.jpg)
![Block public access on](03-block-public-access.jpg)
![No bucket policy](04-no-bucket-policy.jpg)


 What stands out to me as someone building toward cloud security:
• Public access should be an intentional exception, not an accident—Block Public Access acts as a strong guardrail against misconfigured bucket policies or ACLs.
• Good security goes beyond just keeping a bucket private: least-privilege IAM and bucket policies, encryption in transit (HTTPS/TLS) and at rest, and logging/auditing (like CloudTrail and AWS Config) all work together.
 Alongside AWS, I'm also learning on Hack The Box in parallel, building my cybersecurity skills one step at a time.

Next up: continuing through the AWS modules and keeping up with HTB.
https://www.linkedin.com/in/oloruntokun-gideon-79394043a
