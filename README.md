# AWS Multi-Tier Application Deployment

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900) ![Linux](https://img.shields.io/badge/Linux-Server-FCC624) ![Java](https://img.shields.io/badge/Java-21-ED8B00) ![Maven](https://img.shields.io/badge/Maven-Build-C71A36) ![Status](https://img.shields.io/badge/Deployment-Completed-success)

## Project overview

This hands-on project demonstrates the deployment of an existing multi-tier Java web application on Amazon Web Services (AWS). The application was migrated from a local virtual-machine architecture to EC2-based infrastructure using a lift-and-shift approach. The deployment combines load balancing, TLS termination, private DNS, artifact storage, security groups and application-tier Auto Scaling.

**Completed:** 10 December 2026 | **Region:** `us-east-1` (Northern Virginia)

> This is a temporary learning environment, not a permanently hosted production service. Screenshots preserve deployment evidence independently of live infrastructure availability.

## Architecture

![AWS architecture reference](architecture/aws-cloud-architecture.webp)

*Reference architecture from the original tutorial. The initial deployment used four EC2 instances; the application tier was subsequently configured for Auto Scaling.*

- Public DNS maps the application hostname to the Application Load Balancer (ALB).
- The ALB accepts HTTP/HTTPS requests and forwards them to Tomcat on TCP port 8080.
- Tomcat communicates with MySQL, Memcached and RabbitMQ using private DNS names.
- Amazon S3 stores the Maven-built WAR artifact; the deployment design uses IAM authorization to retrieve it on EC2.
- An Auto Scaling Group (ASG) manages application-tier capacity.

## Technology stack

| Technology | Responsibility |
|---|---|
| Amazon EC2 | Application and backend compute |
| Elastic Load Balancing | Application Load Balancer and target group |
| EC2 Auto Scaling | Application instance lifecycle and capacity |
| Amazon Route 53 | Private DNS records |
| Amazon S3 | WAR artifact storage |
| AWS IAM | Artifact access authorization |
| AWS Certificate Manager (ACM) | TLS certificate |
| Security groups | Tier-to-tier network access |
| Linux, Bash | Server administration and provisioning |
| Java 21, Apache Tomcat 10 | Application runtime |
| MySQL, Memcached, RabbitMQ | Database, cache and messaging |
| Apache Maven, AWS CLI | Build and artifact transfer workflow |

## Implementation

### 1. Access and security groups

The deployment workflow starts with an EC2 key pair for SSH access and separate security groups for the load balancer, application and backend tiers. The launch template references an EC2 key pair; the key creation screen is not included.

| Security group | Inbound protocol / port | Source |
|---|---|---|
| Load balancer | TCP 80, 443 | Public IPv4 and IPv6 |
| Application | TCP 8080 | Load balancer security group |
| Application | TCP 8080, 22 | Administrator IPv4 /32 |
| Backend | TCP 3306, 11211, 5672 | Application security group |
| Backend | TCP 22 | Administrator IPv4 /32 |
| Backend | All traffic | Backend security group (self-reference) |
| Backend | All traffic | Application security group |

<details><summary>Load balancer security group</summary>

![Load balancer security group](screenshots/01-load-balancer-security-group.webp)

</details>

<details><summary>Application security group</summary>

![Application security group](screenshots/02-application-security-group.webp)

</details>

<details><summary>Backend security group</summary>

![Backend security group](screenshots/03-backend-security-group.webp)

</details>

**Security improvement:** The backend's all-traffic rule from the application group makes the individual service-port rules redundant. For a hardened deployment, remove that broad rule, restrict backend-to-backend traffic to required connections, and remove direct administrative access to port 8080 when no longer needed.

### 2. Provision EC2 instances and configure services

The deployment workflow uses Bash user-data scripts to initialize the servers. Four `t3.micro` instances were initially running in `us-east-1d`.

| Instance | Service | Service port |
|---|---|---|
| VProfile-App01 | Apache Tomcat | 8080 |
| VProfile-DB01 | MySQL | 3306 |
| VProfile-MC01 | Memcached | 11211 |
| VProfile-RMQ01 | RabbitMQ | 5672 |

All four instances passed 3/3 EC2 status checks in the captured console view. These checks establish instance health, not individual service health.

![Running EC2 instances](screenshots/04-ec2-instances.webp)

The backend setup workflow installs and initializes MySQL, Memcached and RabbitMQ and prepares the database and application connection settings. Separate backend service-status logs and provisioning scripts are not included in this evidence set.

### 3. Configure private DNS

Route 53 A records map service names to private EC2 addresses within the `vprofile.in` namespace. This allows the application to use hostnames instead of hard-coded IP addresses.

| Record | Type | Destination |
|---|---|---|
| app01.vprofile.in | A | Application instance |
| db01.vprofile.in | A | MySQL instance |
| mc01.vprofile.in | A | Memcached instance |
| rmq01.vprofile.in | A | RabbitMQ instance |

![Route 53 records](screenshots/05-route53-records.webp)

### 4. Build the application with Maven

The Java source is packaged as a WAR file for deployment on Tomcat. Maven reported `BUILD SUCCESS` in 10.139 seconds.

![Successful Maven build](screenshots/06-maven-build.png)

### 5. Store the artifact in Amazon S3 and configure access

![Artifact deployment reference](architecture/s3-artifact-deployment.webp)

The artifact deployment workflow uses the AWS CLI to upload the locally built WAR file to S3 and an EC2 IAM role to authorize retrieval. The bucket screenshot confirms that `vprofile-v2.war` (79.4 MB as displayed) was uploaded. The exact IAM role and policy are not evidenced by a separate screenshot; the intended access is limited to the required artifact.

![S3 artifact](screenshots/07-s3-artifact.webp)

### 6. Deploy the application on Tomcat

The deployment workflow retrieves the WAR from S3 and deploys it into the Tomcat web applications directory. The captured terminal output confirms Apache Tomcat 10 was enabled and active, running on Java 21.

```bash
systemctl status tomcat10
```

![Tomcat service status](screenshots/08-tomcat-status.webp)

The artifact download command was not captured separately. The application screenshots below demonstrate the resulting running application.

### 7. Configure the Application Load Balancer

The ALB provides the public entry point and forwards requests to `VProfile-TG`, the application target group. Both captured listeners forward 100% of their traffic to this target group.

| Listener | Action |
|---|---|
| HTTP :80 | Forward to application target group |
| HTTPS :443 | Terminate TLS and forward to application target group |

![ALB listeners](screenshots/09-alb-listeners.webp)

The tutorial architecture uses HTTP port 8080 between the ALB and Tomcat. Target registration and target health are not separately evidenced. A production improvement would be redirecting HTTP to HTTPS rather than forwarding both listeners directly.

### 8. Configure TLS and public DNS

AWS Certificate Manager issued a wildcard certificate that was marked as in use. The HTTPS listener shows the wildcard certificate attached.

![ACM issued certificate](screenshots/10-acm-certificate.webp)

The public DNS step maps the application hostname to the ALB DNS endpoint through the external DNS provider (GoDaddy in the tutorial architecture). A separate public DNS record screenshot and browser certificate verification were not supplied.

### 9. Configure application Auto Scaling

The application tier uses `VProfile-ASG` with the `VProfile-App-Template` launch template and `t3.micro` instances.

| Setting | Value |
|---|---|
| Minimum capacity | 1 |
| Desired capacity | 1 |
| Maximum capacity | 4 |
| Instance type | t3.micro |

![Auto Scaling configuration](screenshots/11-auto-scaling.webp)

The captured ASG status is **Updating capacity**. The screenshot demonstrates configuration, not successful scale-out or scale-in. Scaling policy, final instance health and load testing are not evidenced.

## Deployment verification

The application was successfully deployed and accessed, as reported by the project implementer. The following screenshots show the login interface and authenticated application dashboard.

### Application login

![Application login](screenshots/12-application-login.webp)

### Application dashboard

![Application dashboard](screenshots/13-application-dashboard.webp)

| Verification | Result |
|---|---|
| EC2 status checks | 3/3 passed on all four initial instances |
| Maven build | Successful |
| S3 artifact upload | Confirmed |
| Tomcat service | Active and enabled |
| TLS certificate | Issued and in use |
| ALB listeners | HTTP and HTTPS configured |
| Application UI and authenticated dashboard | Demonstrated |
| ASG configuration | Captured; capacity updating |

## Cost management and resource cleanup

The infrastructure was created for hands-on learning and is not intended to remain online indefinitely. After capturing deployment evidence, remove the Auto Scaling Group before terminating its instances to prevent automatic replacements. Review and remove unneeded load balancers, target groups, EC2 instances, EBS volumes and snapshots, custom AMIs, S3 artifacts, Route 53 hosted zones and unused public IPv4 resources. Review AWS Billing for remaining charges. Cleanup completion has not been independently documented in the supplied screenshots.

## Key learning outcomes

- Deploying a multi-tier Java application on AWS EC2.
- Configuring security group references and private service discovery.
- Building and distributing application artifacts with Maven and S3.
- Configuring load balancing, TLS and DNS integration.
- Configuring application-tier scaling and understanding resource lifecycle costs.
- Distinguishing infrastructure configuration from verified service behavior.

## Future improvements

Apply least-privilege network and IAM policies, redirect HTTP to HTTPS, use private subnets for backend workloads where appropriate, automate provisioning with infrastructure as code, and add monitoring, scaling tests and backup procedures. These are proposed improvements, not completed features.

## Acknowledgements

This project was implemented as a hands-on learning exercise following a VProfile DevOps tutorial. Credit for the original application and reference architecture diagrams belongs to HKH Infotech and the original tutorial creators. The deployment screenshots document this implementation.
