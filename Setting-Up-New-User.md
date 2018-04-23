1. Create user in the [Cognito User Pool](https://console.aws.amazon.com/cognito/users/?region=us-east-1#/pool/us-east-1_2cpDG6O0l/details?_k=iu2ffs)
2. Create new [EC2 Instance](https://console.aws.amazon.com/ec2/v2/home?region=us-east-1) from the WxPress AMI. Name it after the new user email!
3. Attach IAM role to instance. 
4. Create new bucket for the public site. Optional: set up Route53 for domain routing.
5. SSH into EC2 Instance to set up the url and bucket in the wordpress plugin.
6. Create Dynamo DB record with the instance id, user id, bucket name, ect.