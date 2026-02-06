# WordPress on AWS - High Availability Deployment

This project demonstrates the deployment of a WordPress website on AWS using a highly available, scalable, and secure architecture spanning multiple availability zones.

## Architecture Overview
![Alt text](/Host_a_WordPress_Website_on_AWS.png)


This deployment utilizes AWS best practices to create a production-ready WordPress hosting environment with the following key features:

- **High Availability**: Multi-AZ deployment across two availability zones
- **Auto Scaling**: Automatic scaling based on demand
- **Security**: Private subnet deployment with multiple security layers
- **Shared Storage**: Amazon EFS for consistent file storage across instances
- **Managed Database**: Amazon RDS for reliable database operations
- **Load Balancing**: Application Load Balancer for traffic distribution

## AWS Resources Used

### Networking
- **VPC**: Custom Virtual Private Cloud with public and private subnets
- **Internet Gateway**: Enables internet connectivity for VPC resources
- **NAT Gateway**: Allows private subnet instances to access the internet
- **Security Groups**: Network-level firewall protection

### Compute
- **EC2 Instances**: Web servers hosting WordPress in private subnets
- **Auto Scaling Group**: Automatically manages EC2 instances for availability and scalability
- **Application Load Balancer**: Distributes incoming traffic across multiple EC2 instances
- **EC2 Instance Connect Endpoint**: Secure SSH access to instances

### Storage & Database
- **Amazon EFS**: Shared file system for WordPress files
- **Amazon RDS**: Managed MySQL database

### Security & Monitoring
- **AWS Certificate Manager**: SSL/TLS certificates for secure communications
- **Amazon SNS**: Notifications for Auto Scaling Group activities
- **Route 53**: DNS management and domain registration

## Architecture Highlights

1. **Multi-AZ Deployment**: Resources distributed across two availability zones for fault tolerance
2. **Public Subnets**: Host the NAT Gateway and Application Load Balancer
3. **Private Subnets**: Web servers isolated from direct internet access for enhanced security
4. **Shared File System**: EFS ensures all EC2 instances access the same WordPress files
5. **Version Control**: Web files stored on GitHub for collaboration and versioning

## Deployment Scripts

### Initial WordPress Installation Script

This script is used for the initial setup of WordPress on an EC2 instance:

```bash
# create to root user
sudo su

# update the software packages on the ec2 instance
sudo yum update -y

# create an html directory
sudo mkdir -p /var/www/html

# environment variable
EFS_DNS_NAME=fs-064e9505819af10a4.efs.us-east-1.amazonaws.com

# mount the efs to the html directory
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport "$EFS_DNS_NAME":/ /var/www/html

# install the apache web server, enable it to start on boot, and then start the server immediately
sudo yum install -y httpd
sudo systemctl enable httpd
sudo systemctl start httpd

# install php 8 along with several necessary extensions for wordpress to run
sudo dnf install -y \
php \
php-cli \
php-cgi \
php-curl \
php-mbstring \
php-gd \
php-mysqlnd \
php-gettext \
php-json \
php-xml \
php-fpm \
php-intl \
php-zip \
php-bcmath \
php-ctype \
php-fileinfo \
php-openssl \
php-pdo \
php-tokenizer

# install the mysql version 8 community repository
sudo wget https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm

# install the mysql server
sudo dnf install -y mysql80-community-release-el9-1.noarch.rpm
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023
sudo dnf repolist enabled | grep "mysql.*-community.*"
sudo dnf install -y mysql-community-server

# start and enable the mysql server
sudo systemctl start mysqld
sudo systemctl enable mysqld

# set permissions
sudo usermod -a -G apache ec2-user
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
sudo find /var/www -type f -exec sudo chmod 0664 {} \;
chown apache:apache -R /var/www/html

# download wordpress files
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/

# create the wp-config.php file
sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php

# edit the wp-config.php file
sudo vi /var/www/html/wp-config.php

# restart the webserver
sudo service httpd restart
```

### Auto Scaling Group Launch Template Script

This script is used in the Auto Scaling Group launch template to automatically configure new instances:

```bash
#!/bin/bash
# update the software packages on the ec2 instance
sudo yum update -y

# install the apache web server, enable it to start on boot, and then start the server immediately
sudo yum install -y httpd
sudo systemctl enable httpd
sudo systemctl start httpd

# install php 8 along with several necessary extensions for wordpress to run
sudo dnf install -y \
php \
php-cli \
php-cgi \
php-curl \
php-mbstring \
php-gd \
php-mysqlnd \
php-gettext \
php-json \
php-xml \
php-fpm \
php-intl \
php-zip \
php-bcmath \
php-ctype \
php-fileinfo \
php-openssl \
php-pdo \
php-tokenizer

# install the mysql version 8 community repository
sudo wget https://dev.mysql.com/get/mysql80-community-release-el9-1.noarch.rpm

# install the mysql server
sudo dnf install -y mysql80-community-release-el9-1.noarch.rpm
sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2023
sudo dnf repolist enabled | grep "mysql.*-community.*"
sudo dnf install -y mysql-community-server

# start and enable the mysql server
sudo systemctl start mysqld
sudo systemctl enable mysqld

# environment variable
EFS_DNS_NAME=fs-02d3268559aa2a318.efs.us-east-1.amazonaws.com

# mount the efs to the html directory
echo "$EFS_DNS_NAME:/ /var/www/html nfs4 nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 0 0" >> /etc/fstab
mount -a

# set permissions
chown apache:apache -R /var/www/html

# restart the webserver
sudo service httpd restart
```

## Prerequisites

- AWS Account
- Domain name (for Route 53 configuration)
- Basic knowledge of AWS services
- SSH key pair for EC2 access

## Important Notes

- **EFS DNS Name**: Update the `EFS_DNS_NAME` variable in both scripts with your EFS file system DNS name
- **Database Configuration**: Configure the `wp-config.php` file with your RDS database endpoint, username, and password
- **Security Groups**: Ensure proper security group rules are configured for communication between resources
- **SSL Certificate**: Request and validate an SSL certificate in AWS Certificate Manager for HTTPS support

## Benefits of This Architecture

- **Scalability**: Auto Scaling Group automatically adjusts capacity based on demand
- **Reliability**: Multi-AZ deployment ensures high availability
- **Security**: Multiple layers including private subnets, security groups, and SSL/TLS
- **Performance**: Application Load Balancer efficiently distributes traffic
- **Cost-Effective**: Pay only for resources used, with auto-scaling optimizing costs
- **Maintainability**: Centralized file storage with EFS and managed database with RDS

## License

This project is open source and available for educational and commercial purposes.

---

For questions or contributions, please refer to the repository's issues and pull request sections.
