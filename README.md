### Semester 3 Month 2 Assignment  

This repository contains the required assets and information for the CloudLaunch project, demonstrating a secure and well-structured AWS cloud environment. The project involves two main tasks: hosting a static website securely on Amazon S3 and designing a private VPC network layout for future services.

-----

### Task 1: Static Website Hosting & IAM

For the CloudLaunch website, I've used Amazon S3 to host a simple, public static site. Access to the site is read-only for anonymous users, while a dedicated IAM user manages private company documents in separate S3 buckets with strict access controls.

  * **CloudLaunch S3 Static Site URL**:
    (benazirelayo.com- i'll update this tomorrow)

  * **CloudFront URL**:
    (benazirelayo.com- i'll update this tomorrow)

  * **IAM User Policy Document**:
    The `cloudlaunch-user` was created with a custom IAM policy attached to it. This policy provides specific, least-privilege permissions, allowing the user to:

      * List all S3 buckets in the account.
      * List and get objects from the `cloudlaunch-site-bucket`.
      * List, get, and put objects in the `cloudlaunch-private-bucket`.
      * List only the `cloudlaunch-visible-only-bucket` without accessing its contents.
      * View all VPC components.

    Here is the JSON policy document:

    ```json
    {
      "Version": "2025-10-17",
      "Statement": [
        {
          "Sid": "ListAllBuckets",
          "Effect": "Allow",
          "Action": "s3:ListAllMyBuckets",
          "Resource": "arn:aws:s3:::*"
        },
        {
          "Sid": "ListSpecificBuckets",
          "Effect": "Allow",
          "Action": "s3:ListBucket",
          "Resource": [
            "arn:aws:s3:::cloudlaunch-site-bucket",
            "arn:aws:s3:::cloudlaunch-private-bucket",
            "arn:aws:s3:::cloudlaunch-visible-only-bucket"
          ]
        },
        {
          "Sid": "PrivateBucketAccess",
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::cloudlaunch-private-bucket/*"
        },
        {
          "Sid": "WebsiteBucketAccess",
          "Effect": "Allow",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::cloudlaunch-site-bucket/*"
        },
        {
          "Sid": "VPCDashboardReadOnly",
          "Effect": "Allow",
          "Action": "ec2:Describe*",
          "Resource": "*"
        }
      ]
    }
    ```

-----

### Task 2: VPC Design

A Virtual Private Cloud (VPC) was designed and provisioned to provide a secure and logically isolated network environment for future CloudLaunch services. No paid resources like EC2 instances or NAT Gateways were launched, keeping the project within the AWS Free Tier.

  * **VPC Name**: `cloudlaunch-vpc`
  * **CIDR Block**: `10.0.0.0/16`
  * **Subnets**:
      * **Public Subnet** (`10.0.1.0/24`): Intended for public-facing services like load balancers. It has a route to the Internet Gateway.
      * **Application Subnet** (`10.0.2.0/24`): Intended for private app servers. It has no direct route to the internet.
      * **Database Subnet** (`10.0.3.0/28`): Intended for private database instances. It also has no direct route to the internet.
  * **Internet Gateway (IGW)**: I named it `cloudlaunch-igw` and attached to the VPC to enable internet connectivity for the public subnet.
  * **Route Tables**:
      * `cloudlaunch-public-rt`: Associated with the public subnet and routes all internet-bound traffic (`0.0.0.0/0`) to the IGW.
      * `cloudlaunch-app-rt`: Associated with the application subnet; it is private with no route to the IGW.
      * `cloudlaunch-db-rt`: Associated with the database subnet; it is private with no route to the IGW.
  * **Security Groups**:
      * `cloudlaunch-app-sg`: Allows HTTP traffic (port 80) only from within the VPC.
      * `cloudlaunch-db-sg`: Allows MySQL traffic (port 3306) only from the application security group, ensuring only application servers can access the database.

-----

### Credentials

To evaluate the project, please use the following details:

  * **AWS Console URL**: `https://(3664350703992).signin.aws.amazon.com/console`
  * **AWS Account ID/Alias**: (3664350703992)
  * **User Credentials**:
      * **Username**: `cloudlaunch-user`
      * **Access Key ID**: (664350703992)
      * **Secret Access Key**: (664350703992)
