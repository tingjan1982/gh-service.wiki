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