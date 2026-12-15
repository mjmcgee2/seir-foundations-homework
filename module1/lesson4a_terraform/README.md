SEIR Foundations - Module 1, Lesson 4A
Terraform Foundations - Week 8


Section 6.4 - Terraform Build Evidence
Date (Local)	Time Zone	Region	VPC ID	CIDR	Terraform Version	AWS Provider Version	Apply Result	Screenshots
2026-12-13	America/New_York	eu-west-1	vpc-0bf473b0070f4e57b	10.32.0.0/16	1.17.1	3.76.1	Apply complete! Resources: 1 added, 0 changed, 0 destroyed	screenshots/tf_apply.jpg, screenshots/tf_vpc_console.jpg


Terraform Build Summary:

I used Terraform to create an AWS VPC named app1 in the eu-west-1 (Ireland) region.

The VPC was configured with the CIDR block 10.32.0.0/16.

Terraform successfully created one resource without modifying or destroying any existing resources.

I verified the deployment using terraform state list and terraform state show aws_vpc.app1.

The Terraform state file is stored locally in my class5 working directory.

=========================

Section 7 - Homework Evidence Checklist

Item	File	Done?

| Week 7 - All required work, including BAM_7.1 through BAM_7.7 | ../lesson4_vpc/ | No - BAM_7.3 classmate approval outstanding |
Terraform prerequisite check - All checks passing	screenshots/tf_prereq_check.jpg	Yes
Terraform build - Apply, state list, state show	screenshots/tf_apply.jpg	Yes
VPC app1 in AWS Console, eu-west-1	screenshots/tf_vpc_console.jpg	Yes
Terraform build evidence table (Section 6.4)	README.md	Yes
Notes - What Terraform did	lesson4a_notes.md	Yes

Week 7 Items I Finished This Week
I completed and submitted my Week 7 homework before beginning the Lesson 4A Terraform documentation.

My Week 7 submission included the VPC networking exercises, subnetting practice, Jira backlog, and BAM documentation.

The BAM_7.3 classmate approval limitation was documented in lesson4_notes.md.

No additional Week 7 work was completed during this Lesson 4A documentation session.


Terraform Prerequisite Check
The prerequisite script passed successfully on December 13, 2026.

All checks completed successfully, including AWS CLI installation, AWS CLI configuration, AWS authentication, Terraform installation, the TheoWAF directory, and the .gitignore file.

The screenshot shows that no changes to the .gitignore file were needed.

My VPC ID from Terraform
vpc-0bf473b0070f4e57b

Extra Credit - BAM_8.1
Item	Requirement	Screenshot	Done?
BAM_8.1	Build, verify, and destroy a separate Terraform VPC	screenshots/BAM_8.1.jpg	Yes
