markdown



\# Policies



| File | Applied to | Purpose |

|------|-----------|---------|

| s3-https-only-policy.json | S3 bucket | Deny any request not using HTTPS |

| ec2-trust-policy.json | EC2-SSM-ROLE | Allow EC2 service to assume the role |

| kms-key-policy.json | KMS key (project1-key) | Separate key admin and key user permissions |



The role also uses the AWS managed policy AmazonSSMManagedInstanceCore (no custom JSON).

Account IDs are replaced with ACCOUNT\_ID.

