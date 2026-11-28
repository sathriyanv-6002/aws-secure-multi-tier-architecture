**AWS Cost Management and Cleanup**



**1. Cost Management**



AWS resources may incur charges depending on usage, configuration, and region.



The following precautions were considered during project implementation:



▸ Monitored AWS usage through the AWS Billing Dashboard.

▸ Reviewed resource configurations to avoid unnecessary services.

▸ Avoided keeping unused compute resources running.

▸ Considered potential charges from VPC endpoints, storage, logging, and monitoring services.



**2. Resource Cleanup Checklist**



After completing the project, review and clean up resources that are no longer required.



▸ \[ ] Terminate unused EC2 instances.

▸ \[ ] Delete unused VPC interface endpoints.

▸ \[ ] Remove unused Elastic IP addresses, if any.

▸ \[ ] Delete unused S3 objects and buckets after confirming backups are not required.

▸ \[ ] Review CloudWatch log groups and retention settings.

▸ \[ ] Stop or delete CloudTrail trails if they are no longer needed.

▸ \[ ] Review AWS Config recorder and delivery settings.

▸ \[ ] Review unused KMS keys and associated resources carefully.

▸ \[ ] Check VPC resources, including subnets, route tables, and security groups.



**3. Important Notes**



▸ Stopping an EC2 instance does not eliminate every possible charge.

▸ VPC interface endpoints, S3 storage, CloudWatch logs, and other resources may incur charges.

▸ KMS keys and CloudTrail storage may also have associated costs.

▸ Check the AWS Billing Dashboard after cleanup to verify remaining usage and charges.



**4. Conclusion**



Cost awareness and resource cleanup are important parts of AWS cloud security and infrastructure management. Always verify resource dependencies before deleting AWS resources.



