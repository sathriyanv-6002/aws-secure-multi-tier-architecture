**Troubleshooting and Validation**



**1. EC2 Connectivity**

▸ Verified EC2 instance network configuration.

▸ Checked the associated Security Group rules.

▸ Reviewed subnet and route table configuration.



**2. SSM Session Manager**

▸ Verified the EC2 instance management configuration.

▸ Checked the availability of SSM-related VPC interface endpoints:

&#x20; ▸ SSM

&#x20; ▸ SSMMessages

&#x20; ▸ EC2Messages

▸ Used Session Manager for secure instance access.



**3. S3 Security**

▸ Verified S3 Block Public Access settings.

▸ Checked bucket versioning configuration.

▸ Reviewed SSE-KMS encryption settings.



**4. Monitoring and Logging**

▸ Reviewed CloudTrail management event configuration.

▸ Checked AWS Config recording configuration.

▸ Verified CloudWatch logs and alarm configuration.



**5. Validation Summary**

The project configurations were reviewed using the AWS Management Console. Screenshots are organized by AWS service to provide implementation evidence.



**Note:** This document describes configuration checks. It does not claim that specific failures or incidents occurred.

