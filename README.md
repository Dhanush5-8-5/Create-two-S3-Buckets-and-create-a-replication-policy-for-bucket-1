# Create-two-S3-Buckets-and-create-a-replication-policy-for-bucket-1
S3 Replication automatically copies objects across Amazon S3 buckets. It can be within the same region (Same-Region Replication – SRR) or across different regions (Cross-Region Replication – CRR). Replication helps ensure data redundancy, compliance, and disaster recovery.
🩣 AWS Lab InSem — S3 Cross-Region Replication
Objective
To create two Amazon S3 buckets and configure cross-region replication (CRR) so that all objects uploaded to bucket-1 are automatically copied to bucket-2.
________________________________________
Tools Used
•	AWS Management Console
•	Amazon S3
•	IAM (for replication role)
•	AWS Free Tier account
________________________________________
Steps Followed
Step 1: Open AWS S3 Service
1.	Sign in to AWS Management Console.
2.	Search for S3 and open the service.
This is where all object storage (buckets and files) are managed.
________________________________________
Step 2: Create Source Bucket (bucket-1)
1.	Click Create bucket.
2.	Name it (example): bbbbb1111111uuuu.
3.	Select Region → e.g., US East (N. Virginia) us-east-1.
4.	Keep all settings default and click Create bucket.
 
________________________________________
Step 3: Create Destination Bucket (bucket-2)
1.	Click Create bucket again.
2.	Name it (example): bbbbbb22222222222uuuuuuuu.
3.	Select a different region (e.g., Asia Pacific (Mumbai) ap-south-1).
4.	Keep other options default → Click Create bucket.
 
________________________________________
Step 4: Enable Versioning on Both Buckets
1.	Open bucket-1 → Properties tab → Bucket versioning → Edit → Enable → Save changes.
2.	Repeat the same for bucket-2.
Versioning is mandatory for S3 replication.
 
________________________________________
Step 5: Create Replication Rule in Source Bucket
1.	Go to bucket-1 → Management tab → Replication rules → Create replication rule.
2.	Name it replicate-to-bucket2.
3.	Choose Entire bucket.
4.	Under Destination, select Choose a bucket in this account → Pick bucket-2.
5.	Leave storage class default.
6.	Choose Create new IAM role (AWS automatically creates permissions).
7.	Click Save rule.
 
________________________________________
Step 6: Verify Replication
1.	Upload a file (e.g., testfile.txt) to bucket-1.
2.	Wait for 1–2 minutes.
3.	Go to bucket-2 → Objects tab.
4.	You should see the same file automatically replicated.
 
________________________________________
Result
 Two S3 buckets created in different regions.
 Cross-region replication configured successfully.
 Objects uploaded to bucket-1 are replicated automatically to bucket-2.
________________________________________
Conclusion
This setup demonstrates S3 Cross-Region Replication (CRR), ensuring data redundancy, high availability, and disaster recovery by automatically copying objects between AWS regions.
________________________________________

