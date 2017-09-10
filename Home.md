aws cli commands to stand up a jenkins server.

# create the ec2 instance

aws cloudformation create-stack --stack-name (stack-name) --template-body file://jenkins-ec2-instance.yaml --parameters ParameterKey=InstanceType,ParameterValue=t2.micro ParameterKey=KeyName,ParameterValue=jenkins ParameterKey=Environment,ParameterValue=Production --profile shared-ser

# retrieve the instance id of the ec2 instance you just created

aws cloudformation list-stack-resources --stack-name (stack-name) --profile shared-ser

# install ansible on the instance

aws ssm send-command --document-name "AWS-RunShellScript" --parameters commands=["sudo apt-get install ansible -y"] --targets "Key=instanceids,Values=(instance id from list-stack-resources command)" --profile shared-ser

# run ansible playbook to install jenkins team

aws ssm send-command --document-name "AWS-RunAnsiblePlaybook" --instance-ids "(instance id from list-stack-resources command)" --parameters '{"extravars":["SSM=True"],"check":["False"],"playbookurl":["http://s3.us-east-2.amazonaws.com/jenkins-playbook/jenkins-playbook.yml"]}' --timeout-seconds 600 --profile shared-ser


