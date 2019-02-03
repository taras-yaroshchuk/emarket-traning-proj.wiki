Main task: register AWS account and start REST service on EC2 instance 

1. Register account on [AWS](https://aws.amazon.com/free)
1. Read about [EC2](https://aws.amazon.com/ec2/)
1. Once you register account, you will be able to launch free AWS EC2 nano instance. Please, start linux instance
1. Copy you local jar to remote EC2 instance
1. SSH to it, start you app (java -jar)
1. Using [POSTMAN](https://www.getpostman.com/), make sure your app is up and running.
1. Update Jenkins job created before: now when you push commit to github, it should build it to .jar file and copy it to remote AWS instance and restart you application

**Expected iteration result: when you push code to github, Jenkins automatically build and deploy it to prodution.**