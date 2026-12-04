# aws-vpc-public-private-network
Two-tier AWS VPC built by hand: public and private subnets across two AZs, internet Gateway, NAT gateway, route tables and security groups.
## Tools used
-VPC (subnets,route table,internetgateway,NatGateway,Security group)
-EC2
-SSh

## What i deployed
1. Created a VPC
2. Created 4 subnets (two private and two Public subnets)
3. Created and attached an Internet Gateway
4. Made the public subnets public
5. Created the NAT gateway and private routing.
6. Created security Groups (one private and  one public security groups)
7. Launched two test servers (one private-test server and one public-test server)
8. Tested the network.
9. cleaned up all resources.

   ## What i learned
   1. "Public subnet" is just a routing rule. A subnet is public only because its route table points to an internet gateway.
   2. Security groups reference other security groups, letting only the public servers group reach the private one is cleaner than juggling IPs 
