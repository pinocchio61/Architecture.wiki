This view is an AWS infrastructure in the testing environment.

![](https://raw.githubusercontent.com/wiki/pinocchio61/Architecture/images/AWSPhysicalDeployment.png)

1. The client visits various services from the EC2
2. The EC2 instance initializes "sensitive" parameters in runtime from AWS Secrets Manager
3. The EC2 writes and reads data from DynamoDB
4. The EC2 dispatches transcription jobs to AWS Transcribe

The permissions to programmatically access AWS products are carefully managed by IAM.

The deployment process is as follows:

5. The Push event on GitHub triggers a Deployment job on CodeDeploy
6. CodeDeploy archives the latest codebase to Amazon S3
7. CodeDeploy commands the EC2 to update the codebase
8. EC2 pulls the codebase from S3 and restart all the services
9. CodeDeploy publishes a message to SNS if there is a update failure
10. SNS notifies the developer about the deployment failure