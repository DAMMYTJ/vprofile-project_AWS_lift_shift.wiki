Welcome to the vprofile-project_AWS_lift_shift wiki!
# vProfile Project Wiki

Welcome to the vProfile project wiki! This space is dedicated to guiding you through the setup, deployment, and understanding of the vProfile application—a sophisticated profile management system designed for scalability and security on the AWS cloud. As the creator of this project, I'm here to walk you through every step of the process, sharing insights and best practices for a smooth deployment experience.

## Overview

vProfile is a web application designed to manage user profiles with a range of features including data storage, profile customization, and secure access. Migrating this application to AWS involved a meticulous process of provisioning resources manually to ensure a highly available, secure, and scalable environment.

## Project Repository

All the code and scripts used in this project are available in the [vProfile GitHub repository](https://github.com/DAMMYTJ/vprofile-project). Feel free to clone the repository, explore the code, and use it as a reference for deploying your instance of the vProfile application.

## Getting Started

Before diving into the deployment process, ensure you have an active AWS account. If you haven't signed up yet, please visit [AWS Sign Up](https://aws.amazon.com/marketplace/management/signin) to create your account.

### Key Components

The deployment of vProfile on AWS involves several key components:

- **AWS Certificate Manager (ACM):** For SSL/TLS certificate management.
- **EC2 Instances:** Virtual servers for hosting the application and its components.
- **Security Groups:** Virtual firewalls to control traffic to EC2 instances.
- **S3 Buckets:** Storage for application artifacts and data.
- **Elastic Load Balancer (ELB):** For distributing incoming web traffic across multiple instances.
- **Auto Scaling:** To automatically adjust capacity to maintain steady performance.
- **Route 53:** For DNS management and to map domain names to your instances.

## Deployment Steps

The following steps provide a high-level overview of the deployment process. Detailed instructions are available in the respective directories within the project repository.

1. **Login to AWS Account:** Begin by logging into your AWS account.
2. **Create Certificate for Domain using ACM:** Use ACM to create a certificate for your domain to enable HTTPS.
3. **Create Key Pairs:** Generate key pairs for secure SSH access to your instances.
4. **Create Security Groups:** Set up security groups to define access controls for different components.
5. **Launch EC2 Instances:** Deploy EC2 instances using user data scripts for initial setup.
6. **Configure Route 53:** Set up DNS mapping for your application's domain name.
7. **Build Application Locally:** Compile the application from source code on your local machine.
8. **Upload to S3 Bucket:** Transfer the compiled application to an S3 bucket.
9. **Deploy Application on EC2:** Download the application from S3 to your EC2 instances and finalize setup.
10. **Set Up ELB with HTTPS:** Configure ELB with HTTPS for secure traffic distribution.
11. **Map ELB Endpoint to Domain:** Update your DNS settings to point your domain to the ELB endpoint.
12. **Create Auto Scaling Group:** Ensure application scalability by setting up an auto-scaling group.
13. **Final Verification:** Confirm that the application is accessible and fully operational.

## Contributing

Contributions to the vProfile project are welcome! Whether it's feature requests, bug reports, or code contributions, feel free to open an issue or pull request on the GitHub repository. Let's work together to enhance vProfile and make it even more robust and user-friendly.

## Support

If you encounter any problems during the setup or have any questions regarding the deployment process, please reach out by opening an issue on the GitHub repository. Your feedback is invaluable in improving the project and assisting others in the community.

Thank you for exploring the vProfile project wiki. Happy deploying!