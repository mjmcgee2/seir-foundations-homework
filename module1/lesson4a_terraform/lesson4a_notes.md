Lesson 4A - Terraform Foundations
=================================

What Terraform did

The terraform init command initializes the Terraform working directory. It downloads the providers necessary to communicate with cloud APIs, initializes the backend where Terraform state is stored, and downloads any modules referenced by the configuration.

It also creates or updates the .terraform.lock.hcl file, which records the selected provider versions.

For this assignment, Terraform downloaded the AWS provider so it could communicate with AWS and create my VPC

-------------------

Terraform plan is the preview step in the Terraform workflow. It shows what Terraform intends to create, modify, or destroy before any changes are committed to AWS.

I consider this an important safety step because it allows me to review the proposed changes before running terraform apply.

In this assignment, the plan showed that Terraform would create one VPC without modifying or destroying any resources.

--------------------

The resource aws_vpc.app1 identifies the VPC managed by Terraform. The aws_vpc portion specifies the AWS resource type, while app1 is the logical name used to reference that resource in Terraform.

--------------------

Terraform stores its state file locally in the working directory when using the default local backend.

The state file is important because it maintains Terraform's record of the real-world resources it manages.

It maps each resource defined in the Terraform configuration to an actual resource ID in AWS.

For this assignment, the state file maps aws_vpc.app1 to the VPC created in my AWS account.

Deleting the state file would cause Terraform to lose its record of the resources it currently manages.

---------------------
Mistakes I Made:

I initially had some confusion about the resource name, AWS region, and CIDR block required for the Terraform VPC exercises.

I was inclined to use my custom CIDR block (10.170.0.0/16), include Balerica in the resource name, and change the AWS region to us-east-1.

After reviewing the homework instructions, I decided to follow the specified configuration rather than introduce my own changes.

This reinforced the importance of understanding the requirements before modifying infrastructure configurations.

---------------------

Commands I Now Know by Heart:

terraform init - Initializes the working directory and downloads required providers.
terraform fmt - Formats Terraform configuration files.
terraform validate - Checks configuration syntax and validity.
terraform plan - Previews proposed infrastructure changes.
terraform apply - Applies the planned changes to AWS.
terraform state list - Lists resources tracked in Terraform state.
terraform state show aws_vpc.app1 - Displays details of the VPC tracked in state.

=======================

BAM - BAM_8.1

My Practice VPC
Resource: aws_vpc.mine
VPC ID: vpc-044dfe56ad490bdd0
CIDR: 10.170.0.0/16
AWS Region: us-east-1
Owner: Chewbacca
Project: seir-bam-8-1
Terraform Default Tags
The Owner = Chewbacca tag was configured in the AWS provider's default_tags block rather than directly in the VPC resource configuration.

Terraform displayed this tag under tags_all when I ran terraform state show aws_vpc.mine.

Why I Used a Separate Folder
I created my practice VPC in the bam8_mine directory, separate from the class5 Terraform configuration.

Each directory maintains its own Terraform state, allowing me to destroy the practice VPC without destroying the class VPC.

Teardown Verification
Terraform showed a plan to destroy one resource.

After reviewing the plan, I ran terraform destroy.

The command completed successfully:

Destroy complete! Resources: 1 destroyed.

I then ran terraform state list and confirmed that no resources remained in the practice state.