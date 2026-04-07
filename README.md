# AWS Windows VM Deployment & Remote Access

## Project Overview
Setting Up and Accessing a Windows Server Instance on AWS Using Windows RDP.

## Technologies Used
* **Cloud Provider:** Amazon Web Services (AWS)
* **Service:** EC2 (Elastic Compute Cloud)
* **Instance Type:** t3.micro (Free Tier)
* **Operating System:** Windows Server 2022 Base
* **Protocol:** RDP (Port 3389)

## Steps Taken
1. **Infrastructure Setup:** Launched an EC2 instance using the AWS Management Console.
2. **Security Configuration:** Configured Security Groups to allow inbound RDP traffic from my specific IP.
3. **Key Management:** Generated a `.pem` key pair to decrypt the Administrator password.
4. **Remote Access:** Used the native Windows Remote Desktop Connection tool to access the server.
5. **Post-Deployment:** Successfully verified internet connectivity and system specs within the VM.

## Proof of Work
