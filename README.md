### Semester 3 Month 2 Assignment  

This repository contains the required assets and information for the CloudLaunch project, demonstrating a secure and well-structured AWS cloud environment. The project involves two main tasks: hosting a static website securely on Amazon S3 and designing a private VPC network layout for future services.

-----

### Task 1: Static Website Hosting & IAM

For the CloudLaunch website, I've used Amazon S3 to host a simple, public static site. Access to the site is read-only for anonymous users, while a dedicated IAM user manages private company documents in separate S3 buckets with strict access controls.

  **CloudLaunch S3 Static Site URL**:
(http://cloudlaunch.site.s3-website.eu-north-1.amazonaws.com)

 ### CloudFront Distribution
As a bonus, I set up an Amazon CloudFront distribution in front of the cloudlaunch.site. This provides a global CDN for faster content delivery and enables HTTPS for secure connections. The distribution is configured to redirect all HTTP requests to HTTPS.
  * **CloudFront URL**: (d1di7yx0pjla1y.cloudfront.net)

  * **IAM User Policy Document**:
    The `benazir.cloudlaunch` user was created with a custom IAM policy attached to it. This policy provides specific, least-privilege permissions, allowing the user to:

      * List all S3 buckets in the account.
      * List and get objects from the `cloudlaunch`.
      * List, get, and put objects in the `cloudlaunch.private` bucket.
      * List only the `cloudlaunch.visibleonly` bucket, without accessing its contents.
      * View all VPC components.

    Here is the JSON policy document:

    ```json
    {
      "Version": "2022-10-17",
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
            "arn:aws:s3:::cloudlaunch.site",
            "arn:aws:s3:::cloudlaunch.private",
            "arn:aws:s3:::cloudlaunch.visibleonly"
          ]
        },
        {
          "Sid": "PrivateBucketAccess",
          "Effect": "Allow",
          "Action": [
            "s3:GetObject",
            "s3:PutObject"
          ],
          "Resource": "arn:aws:s3:::cloudlaunch.private/*"
        },
        {
          "Sid": "WebsiteBucketAccess",
          "Effect": "Allow",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::cloudlaunch.site/*"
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

You can find credentials in the google doc attached to the submission form
