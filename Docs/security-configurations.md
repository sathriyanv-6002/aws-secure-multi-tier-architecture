**Security Configurations**



1\. Network Security

▸ Custom VPC with public and private subnet segmentation.

▸ Internet Gateway for public network connectivity.

▸ Route tables for traffic routing.

▸ Security Groups for instance-level traffic control.

▸ Network ACLs for subnet-level traffic filtering.



**2. Identity and Access Management**

▸ IAM roles and policies for controlled AWS resource access.

▸ Least-privilege permission design.

▸ Service-specific permissions for AWS resource interactions.



3\. Storage Security

▸ Amazon S3 Block Public Access enabled.

▸ S3 bucket versioning enabled.

▸ Server-Side Encryption using AWS KMS (SSE-KMS).

▸ KMS key rotation configuration.



**4. Audit and Configuration Visibility**

▸ AWS CloudTrail management event logging.

▸ AWS Config resource configuration recording.



**5. Monitoring**

▸ Amazon CloudWatch logs and alarms for monitoring AWS resources.



**6. Secure Instance Management**

▸ AWS Systems Manager Session Manager for remote instance access.

▸ VPC interface endpoints for SSM, SSMMessages, and EC2Messages.



**Security Approach**



The project follows a defense-in depth approach by combining network-level controls, identity permissions, encryption, audit logging, monitoring, and secure instance management.



**Note:** Actual configuration values and enabled controls should be validated against the corresponding AWS screenshots before publishing.

