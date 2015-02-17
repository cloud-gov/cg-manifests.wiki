Cloudformation will create the following:
- VPC
- "bosh" security group
- 2 Private and 2 Public Subnets (one per Availability Zone)
- 2 NATs (one per Availability Zone)
- 1 Jumpbox (to run bosh from)
- 1 ELB (the main router elb)
- 1 RDS (for all your Postgres needs)