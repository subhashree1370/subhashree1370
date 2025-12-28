👋 Hi, I'm Subhashree Nayak

Java Backend Developer | Cloud & Microservices Engineer
📍 Bengaluru, India | 🌍 Open to Relocate

📧 Email: subhashreenayak530@gmail.com

🔗 LinkedIn: https://linkedin.com/in/--subhashree--nayak

🚀 About Me

I am a Java Developer with 4.5+ years of experience building scalable, cloud-native backend systems for banking, wealth management, and financial services platforms.

My expertise spans Java, Spring Boot, Microservices, AWS, Azure, CI/CD automation, and Infrastructure as Code. I have hands-on experience with event-driven architectures, secure API design, and DevOps pipelines, and I actively use GenAI-assisted development tools to improve delivery speed and code quality.

🧠 Core Expertise

Java & Spring Boot backend development

Microservices & REST API design

AWS & Azure cloud-native solutions

CI/CD automation (GitHub Actions, Azure DevOps)

Infrastructure as Code (Terraform)

Asynchronous messaging & monitoring

Secure applications (OAuth2, JWT)

🛠️ Tech Stack

Languages: Java, Python, Shell
Frameworks: Spring, Spring Boot, Spring Security
Cloud: AWS (ECS, EKS, S3, IAM, SQS, SNS, CloudWatch), Azure
DevOps & IaC: Docker, Terraform, GitHub Actions, Azure DevOps
Messaging: IBM MQ, RabbitMQ, AWS SQS
Monitoring: CloudWatch, SNS, Lambda, Grafana, Splunk

📌 Personal Projects
1️⃣ AWS ECS CI/CD with Terraform

🔗 Repository:
👉 https://github.com/subhashree1370/aws-ecs-cicd-terraform

Description
An end-to-end CI/CD solution for deploying containerized backend applications on AWS ECS, with infrastructure fully managed using Terraform.

What It Demonstrates

Infrastructure provisioning using Terraform

Dockerized deployments to AWS ECS

Automated CI/CD with GitHub Actions

Secure IAM and environment-based deployments

Tech Stack
AWS ECS, Terraform, Docker, GitHub Actions, IAM

Architecture
flowchart LR
    Dev[Developer]
    GH[GitHub Repo]
    GA[GitHub Actions CI/CD]
    Docker[Docker Build]
    TF[Terraform]
    ECS[AWS ECS Cluster]
    ECR[AWS ECR]
    AWS[AWS Infrastructure]

    Dev --> GH
    GH --> GA
    GA --> Docker
    Docker --> ECR
    GA --> TF
    TF --> AWS
    ECR --> ECS
    AWS --> ECS

2️⃣ AWS Monitoring & Alerting Automation

🔗 Repository:
👉 https://github.com/subhashree1370/aws-monitoring-alerting-automation

Description
A production-ready monitoring and alerting framework to detect failures, performance degradation, and infrastructure issues in real time.

What It Demonstrates

CloudWatch metrics and alarms

Real-time alerts via Amazon SNS

Lambda-based alert processing / auto-remediation

Monitoring defined as reusable Infrastructure as Code

Tech Stack
AWS CloudWatch, SNS, Lambda, Terraform

Architecture
flowchart LR
    App[Application / AWS Resource]
    CW[CloudWatch Metrics]
    Alarm[CloudWatch Alarm]
    SNS[SNS Topic]
    Lambda[AWS Lambda]
    Ops[Ops / SRE Team]

    App --> CW
    CW --> Alarm
    Alarm --> SNS
    SNS --> Ops
    SNS --> Lambda
    Lambda --> App

3️⃣ Azure DevOps CI/CD – App Service Deployment

🔗 Repository:
👉 https://github.com/subhashree1370/azure-devops-cicd-app-service

Description
A CI/CD pipeline using Azure DevOps to build, containerize, and deploy applications automatically to Azure App Service.

What It Demonstrates

YAML-based Azure DevOps pipelines

Docker-based builds

Automated deployments on code commit

Environment-specific deployment control

Tech Stack
Azure DevOps, Docker, Azure App Service, YAML Pipelines

Pipeline Flow
flowchart LR
    Dev[Developer]
    Repo[Azure Repos / Git Repo]
    ADO[Azure DevOps Pipeline]
    Docker[Docker Build]
    ACR[Container Registry]
    AppSvc[Azure App Service]

    Dev --> Repo
    Repo --> ADO
    ADO --> Docker
    Docker --> ACR
    ACR --> AppSvc

4️⃣ Azure Infrastructure Provisioning with Terraform

🔗 Repository:
👉 https://github.com/subhashree1370/azure-terraform-infrastructure

Description
Infrastructure-as-Code solution for provisioning and managing Azure resources consistently across environments using Terraform, integrated with CI/CD.

What It Demonstrates

Azure resource provisioning via Terraform

Secure Terraform state management

CI/CD-driven infrastructure updates

Drift prevention and compliance

Tech Stack
Azure, Terraform, Azure DevOps Pipelines

Architecture
flowchart LR
    Dev[Developer]
    Repo[Azure Repos]
    ADO[Azure DevOps Pipeline]
    TF[Terraform Plan & Apply]
    State[Remote Terraform State]
    Azure[Azure Resources]

    Dev --> Repo
    Repo --> ADO
    ADO --> TF
    TF --> Azure
    TF --> State

📌 What You’ll Find on My GitHub

Backend & microservices reference implementations

AWS & Azure cloud architectures

CI/CD and Infrastructure-as-Code projects

Production-style, well-documented code
