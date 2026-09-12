Welcome to the AWS EC2 Employee Directory project wiki. This wiki documents the deployment, configuration, and troubleshooting steps used to build the project on AWS.

##  EC2 Employee Directory Deployment Guide

## 1. Launch the EC2 Instance
- Open EC2
- Select Amazon Linux 2023
- Select t2.micro
- Configure the VPC and subnet
- Attach the IAM role
- Launch the instance

## 2. Configure the Security Group
Inbound rules:
- HTTP (80) – public web access
- SSH (22) – restricted administrative access

## 3. Install Apache
sudo dnf install -y httpd
sudo systemctl enable --now httpd

## 4. Deploy the Frontend
sudo nano /var/www/html/index.html

Add the Employee Directory HTML/CSS and save the file.

## 5. Verify the Web Server
curl http://localhost

## 6. Access the Application
Open the EC2 instance's public IPv4 address using HTTP.

## 7. Troubleshooting
If the application works with curl but cannot be reached from the browser:
- Verify Apache is running
- Verify Apache is listening on port 80
- Verify the Security Group allows inbound HTTP traffic on port 80

## 8. Cleanup
Terminate the EC2 instance and verify that unnecessary AWS resources are removed.