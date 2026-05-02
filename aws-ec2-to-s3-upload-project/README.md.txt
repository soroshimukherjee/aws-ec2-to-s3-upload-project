# AWS EC2 to S3 Upload Project

## What I did
I created a text file on an AWS EC2 Ubuntu server and uploaded it to an AWS S3 bucket using the AWS CLI.

## Tools used
- AWS EC2
- AWS S3
- AWS CLI
- Ubuntu Linux

## Steps followed
1. Connected to the EC2 instance
2. Installed the AWS CLI
3. Created a text file on the server
4. Attached an IAM role with S3 access to the EC2 instance
5. Uploaded the file from EC2 to the S3 bucket
6. Verified the uploaded file in S3

## Commands used

```bash
sudo apt update
sudo apt install awscli -y
cd /home/ubuntu
echo "Hello from EC2 to S3" > ec2file.txt
aws s3 cp ec2file.txt s3://soroshi-first-s3-project/
```

## File uploaded
- ec2file.txt

## What I learned
- How EC2 and S3 can work together
- How to use the AWS CLI
- How IAM permissions allow cloud services to interact

## Screenshot

![Project Output](output.png)