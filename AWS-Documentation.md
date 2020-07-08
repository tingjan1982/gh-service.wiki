### Aws RDS Mode

Prerequisite:
* Provision a Postgres RDS instance with public accessible IP.

Start the service with dev profile:

`./gradlew bootRun -Pspring.profiles.active=dev`

or

`sudo docker run --rm -p 8080:8080 -e profile=dev --name gh-service joelin/gh-service`

## Aws Cloud Deployment

We use Amazon ECS to deploy gh-service. To enable this, we need to download the aws cli.  

### Provision ECS via CloudFormation

* Create Stack

`aws cloudformation create-stack --stack-name gh-stack --template-body file://gh-stack.yaml --parameters ParameterKey=VpcId,ParameterValue=vpc-026dbabc10b599de1 ParameterKey=SubnetId,ParameterValue=subnet-06abac4bc1ae65fb6\\,subnet-068f56681310f74ad --capabilities CAPABILITY_NAMED_IAM`

### Create Properties via Parameter Store

* Create Aws credentials using the Aws IAM console to create an user with the following permissions:
    * AmazonECS_FullAccess
    * AmazonSSMFullAccess
    
Upon user creation, you should see access key and secret key, which you will use to configure aws cli. Run this:

`aws cli`

And supply the user access key and secret key, and region, in our case, is using ap-northeast-1 (Tokyo DC).                                    
More details on region can be found [here](https://docs.aws.amazon.com/general/latest/gr/rande.html):     
* Create the required application properties in SSM (Simple Systems Manager) Parameter Store

```
aws ssm put-parameter --name /production/gh-service/dbhost --type "SecureString" --value "geekhub-datastore.c6hjhdh7b1sb.ap-northeast-1.rds.amazonaws.com" 
aws ssm put-parameter --name /production/gh-service/dbuser --type "SecureString" --value "dbadmin" 
aws ssm put-parameter --name /production/gh-service/dbpassword --type "SecureString" --value "%90nw3Uhw" 
```

### Build and Verify Docker Container

* Provision the Docker image

Go to Project root directory and execute the following commands:
```

cp ~/.aws/credentials credentials (this coipes the Aws credentials file to current project directory for late use)

./gradlew docker 

Or to build image manually:

sudo docker build -t joelin/gh-service:latest --build-arg CREDENTIAL_FILE=credentials .  
```
* Verify the service container

`sudo docker run --rm -e profile=stagingjoelin/gh-service`

You should see the service launch with the staging profile and start successfully. 

### Provision the Docker Container with Amazon ECS

* Create a IAM role and assign to ECS task in order to access the parameters previously configured in Parameter Store.
The required permission on the role is AmazonSSMReadOnlyAccess.

* Create ECS. This involves creating the following components:
    * Task Definition
        * assign the created IAM role to ECS task definition.
        * assign a profile in the container definition section. 
    * Cluster
    * Service
    
After completing the steps above, you should have an active gh-service running on Amazon ECS.

### Reference 

Aws Parameter Store:
https://medium.com/@tdi/ssm-parameter-store-for-keeping-secrets-in-a-structured-way-53a25d48166a
https://www.whaletech.co/2017/08/01/Secure-Credentials-for-ECS-Tasks.html
https://aws.amazon.com/blogs/compute/managing-secrets-for-amazon-ecs-applications-using-parameter-store-and-iam-roles-for-tasks/
utility to store parameters as environment variables - https://github.com/Droplr/aws-env

## Reference

## SSH to EC2 Instance

Amazon ECS provisions the Docker containers in EC2. To login to EC2 instance, you need to create key pair and select
it during ECS configuration. You should then be able to download the .pem file necessary to SSH into the EC2 instance.
Remember to change the pem file mode to 600, and expose port 22 in the EC2 configuration.

`ssh -i <pem> ec2-user@<ip>`



