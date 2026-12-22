<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&section=header&text=Jitesh%20More&fontSize=45" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?center=true&vCenter=true&width=500&lines=Infrastructure+%26+Cloud+Operations+Engineer;Learning+AWS+and+DevOps" alt="Infrastructure and Cloud Operations Engineer"/>

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jiteshmore858@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jitesh-more-9b14a9215)

</div>

## About Me
- Infrastructure & Cloud Operations Engineer in Pune, with about 2 years in operations
- Backup (Veeam, Acronis), 24x7 monitoring (SolarWinds), incident management (ServiceNow), Power BI
- Currently preparing for AWS certification and building DevOps projects

## Tech Stack
**Work:** Veeam · Acronis · SolarWinds · ServiceNow · Power BI

**Learning:**

<img src="https://skillicons.dev/icons?i=aws,linux,git,docker,kubernetes,terraform,jenkins,ansible" alt="AWS, Linux, Git, Docker, Kubernetes, Terraform, Jenkins, Ansible"/>

## Featured Project: QuickLoan on AWS

```mermaid
flowchart LR
    U[Users] --> DNS[No-IP Dynamic DNS] --> ALB
    subgraph VPC["VPC 10.10.0.0/16"]
        ALB[Application Load Balancer] --> TG[Target Group]
        TG --> ASG[EC2 Auto Scaling Group<br/>Public subnet 2, AZ-b]
        JUMP[Jump Server<br/>Public subnet 1, AZ-a] -->|SSH| ASG
        ASG --> RDS[(RDS MySQL<br/>Private subnet, AZ-a)]
    end
    ASG --> S3[(S3 images)]
    CW[CloudWatch] --> SNS[SNS notifications]
    ASG -.metrics.-> CW
```

## Coming Next
More AWS DevOps projects.

## GitHub Activity
<img src="https://streak-stats.demolab.com?user=YOUR_USERNAME&theme=tokyonight" alt="GitHub streak"/>
<img src="https://github-readme-activity-graph.vercel.app/graph?username=YOUR_USERNAME&theme=tokyo-night" alt="Activity graph" width="100%"/>
