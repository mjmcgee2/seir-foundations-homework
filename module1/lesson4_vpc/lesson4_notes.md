How I put each EC2 in a different public subnet

When I launched each EC2 instance, I opened Network settings and selected my balerica-vpc, then deliberately selected a different public subnet for each instance. Instance A was placed in balerica-public-a (10.170.1.0/24), Instance B in balerica-public-b (10.170.2.0/24), and Instance C in balerica-public-c (10.170.3.0/24). Those subnets were created in us-east-1a, us-east-1b, and us-east-1c respectively, which placed the three instances in different Availability Zones.



During each EC2 launch, I enabled Auto-assign public IP so the instance received a public IPv4 address and Public IPv4 DNS hostname. Before launching the instances, I attached an Internet Gateway to the VPC and created a public route table with a 0.0.0.0/0 route to the Internet Gateway. I associated all three public subnets with that route table and enabled DNS resolution and DNS hostnames on the VPC. I also created the balerica-web-sg security group inside my VPC and allowed inbound HTTP traffic on port 80 from My IP.



I used the same Amazon Linux 2023 configuration and the class seir\_ec2\_userdata.sh User Data script for each instance. After each instance passed its EC2 status checks, I opened its Public IPv4 DNS hostname over HTTP and verified that the class page displayed the expected private IP address, Availability Zone, and VPC ID. The resulting private addresses were 10.170.1.161 in us-east-1a, 10.170.2.233 in us-east-1b, and 10.170.3.30 in us-east-1c, and all three instances displayed the same VPC ID.



One thing that caused some confusion was locating the Availability Zone information in the EC2 console which was later identified within the VPC subnet information. I verified the placement using the subnet configuration and then confirmed the Availability Zone displayed by the class page. All three instances successfully loaded the class page over port 80, and I captured the required screenshots before terminating the instances.

======================

BAM
BAM 7.1 - Check My VPC
Manual subnet checks:

10.170.1.0/24

Host bits: 32 - 24 = 8
Total addresses: 2^8 = 256
Subnet mask: 255.255.255.0
AWS usable addresses: 256 - 5 = 251
10.170.11.0/24

Host bits: 32 - 24 = 8
Total addresses: 2^8 = 256
Subnet mask: 255.255.255.0
AWS usable addresses: 256 - 5 = 251
The script agreed with both of my manual calculations. My calculations and the script both showed a subnet mask of 255.255.255.0 and 251 AWS usable addresses for each /24 subnet.

Intentional overlap test:

public-a 10.170.1.0/24 OVERLAPS public-b 10.170.1.0/24

I intentionally changed public-b to 10.170.1.0/24 so that it overlapped public-a. The script detected the overlap and failed the plan as expected. I restored public-b to 10.170.2.0/24 and ran the script again, which returned PLAN OK.

========================


BAM 7.2 - Jira Backlog

Space name: SEIR-Net_MichaelMcGee
Space key: SNM

Jira items

Key | Type | Summary | Story points
SNM-1 | Epic | Build us-east-1 VPC (10.170.0.0/16) | -
SNM-2 | Story | As the public tier, I need 3 public subnets in 3 AZs so the web tier is distributed across Availability Zones | 3
SNM-3 | Story | As the private application tier, I need 3 private subnets in 3 AZs so application resources can be distributed across Availability Zones | 3
SNM-4 | Story | As the private data tier, I need 3 private subnets in 3 AZs so data resources can be distributed across Availability Zones | 3
SNM-5 | Task | [Shared] Create balerica-vpc - 10.170.0.0/16 | 1
SNM-6 | Task | [Shared] Create and attach Internet Gateway | 1
SNM-8 | Task | [Public] Create public route table | 1
SNM-9 | Task | [Private1] Create Private 1 route table | 1
SNM-10 | Task | [Private2] Create Private 2 route table | 1
SNM-11 | Task | [Public] Subnet balerica-public-a - 10.170.1.0/24 - us-east-1a | 1
SNM-12 | Task | [Public] Subnet balerica-public-b - 10.170.2.0/24 - us-east-1b | 1
SNM-13 | Task | [Public] Subnet balerica-public-c - 10.170.3.0/24 - us-east-1c | 1
SNM-14 | Task | [Private1] Subnet balerica-private1-a - 10.170.11.0/24 - us-east-1a | 1
SNM-15 | Task | [Private1] Subnet balerica-private1-b - 10.170.12.0/24 - us-east-1b | 1
SNM-16 | Task | [Private1] Subnet balerica-private1-c - 10.170.13.0/24 - us-east-1c | 1
SNM-17 | Task | [Private2] Subnet balerica-private2-a - 10.170.21.0/24 - us-east-1a | 1
SNM-18 | Task | [Private2] Subnet balerica-private2-b - 10.170.22.0/24 - us-east-1b | 1
SNM-19 | Task | [Private2] Subnet balerica-private2-c - 10.170.23.0/24 - us-east-1c | 1
