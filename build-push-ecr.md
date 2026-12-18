AWS:

IAM role for
 ECR:

1) OIDC provider:

Identity provider - token.actions.githubusercontent.com
Audience - sts.amazonaws.com

2) Role - workflow-role-ECR

permission policy - AmazonEC2ContainerRegistryPowerUser
Turst policy - Github OIDC identity provider(caller identity), subject(github repo)(who can call) and audience(sts) what it is allowed to do.
Inline Permission:


{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "ECRRepositoryManagement",
			"Effect": "Allow",
			"Action": [
				"ecr:CreateRepository",
				"ecr:DescribeRepositories"
			],
			"Resource": "*"
		}
	]
}
string equals: aud
String like: with * for sub

3) Workflow setup for aws cred

Explicitly mention aud as sts.amazonaws.com in aws credential configure steps.

Add this role arn as secret in the github repo.

EKS role permission:

{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Action": "eks:DescribeCluster",
			"Resource": "arn:aws:eks:ap-south-1:209113728656:cluster/eks-dev-cluster"
		}
	]
}

Create access entry for the role and assign policy


aws eks create-access-entry --cluster-name my-cluster --principal-arn arn:aws:iam::209113728656:role/workflow-eks-role --type EC2_LINUX


aws eks create-access-entry \
  --cluster-name eks-dev-cluster \
  --principal-arn arn:aws:iam::209113728656:role/workflow-eks-role \
  --type STANDARD \
  --region ap-south-1