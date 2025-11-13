#####This project explains the process of launching an AWS Linux EC2 instance from a Windows system and accessing it.

1. Launching the AWS EC2 Linux Instance

Logged in to the AWS Management Console and opened the EC2 service.

Created a new EC2 instance using Amazon Linux or Ubuntu.

Selected the t3.micro instance type (free tier).

Created and downloaded a key pair in .ppk format.

Configured the security group to allow SSH access on port 22.

Launched the instance and noted the public IPv4 address.

3. Connecting to the EC2 Instance Using PuTTY

Opened PuTTY.

Entered the hostname:

<public-ip>

Set the port to 22 and connection type to SSH.

Under Connection > SSH > Auth, selected the .ppk key file generated earlier.

Clicked Open to start the SSH session.

Entered in this format

ec2-user

Accepted the server fingerprint when prompted and connected to the EC2 instance.


######## YT link:

https://youtu.be/DSujsbrqgGQ
