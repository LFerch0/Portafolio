<div align="center">

# Hi, I'm Fernando 👋

**AWS Cloud & DevOps · Security Automation · Infrastructure as Code**

I automate cloud infrastructure on AWS with a focus on security and operations.<br>
Background in freelance frontend development, delivering production apps for paying clients.

<a href="https://www.linkedin.com/in/luis-fernando-marin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:luisgaviria0329@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

## 🚀 About Me

- ☁️ **Focus:** event-driven automation, security monitoring and incident response on AWS.
- 🛡️ **Latest project:** [Centinela](https://github.com/LFerch0/centinela-aws), automated detection and response for security incidents on AWS.
- 📚 **Studying for:** AWS Certified Solutions Architect – Associate.
- 🎯 **Looking for:** Cloud Support, Cloud Operations or Junior Cloud Engineer roles. Based in Colombia, open to remote.
- 🗣️ **Languages:** Spanish (native) · English (professional)

## 🏅 Certifications

<a href="LINK_CREDLY_CLOUD_PRACTITIONER"><img src="https://img.shields.io/badge/AWS_Certified-Cloud_Practitioner-232F3E?style=for-the-badge" alt="AWS Certified Cloud Practitioner" /></a>
<a href="LINK_CREDLY_AI_PRACTITIONER"><img src="https://img.shields.io/badge/AWS_Certified-AI_Practitioner-232F3E?style=for-the-badge" alt="AWS Certified AI Practitioner" /></a>
<img src="https://img.shields.io/badge/In_progress-Solutions_Architect_Associate-555555?style=for-the-badge" alt="AWS Solutions Architect Associate (in progress)" />

---

## 🛡️ Featured Project: [Centinela](https://github.com/LFerch0/centinela-aws)

**Automated detection and response for insecure changes in an AWS account.**

Centinela watches account activity through CloudTrail. When someone opens SSH to the internet, makes a bucket public or stops logging, it fixes the problem automatically, opens a ticket and sends an alert.

<div align="center">
  <img src="https://github.com/LFerch0/centinela-aws/raw/main/docs/demo.gif" alt="Centinela demo: simulated attack detected and remediated" width="720" />
</div>

**How it works:** `CloudTrail → EventBridge → Lambda (Python) → remediation + DynamoDB ticket + SNS alert`

| Event detected | Response |
|---|---|
| Security group opens SSH (port 22) to `0.0.0.0/0` | Rule removed automatically |
| S3 Block Public Access removed | Block re-enabled automatically |
| CloudTrail logging stopped | Logging restarted automatically |
| New IAM access key created | Ticket opened for human review |
| Root account login · failed console login | Ticket opened for human review |

**Engineering highlights**

- **100% Terraform**, with remote state in S3 created by a separate bootstrap stack.
- **CI/CD with GitHub Actions and OIDC.** No long-lived AWS keys. `terraform plan` runs on every pull request with a read-only role, and `apply` runs from `main` only after manual approval in a protected environment.
- **Safe ticket handling.** Ticket updates use DynamoDB conditional writes, so closing a non-existent ticket fails instead of creating a ghost record.
- **Repeatable demo.** A simulation script creates four insecure configurations and measures how long Centinela takes to fix each one. A cleanup script restores the account afterwards.
- **Built to run within the AWS Free Tier.**

`AWS` `Terraform` `Python` `Lambda` `EventBridge` `CloudTrail` `DynamoDB` `SNS` `IAM` `GitHub Actions`

---

## 💼 Freelance Frontend Experience

Paid projects built for real clients, from requirements to delivery:

- **Inventory management platform.** Designed and built the full UI from scratch: responsive layout, data visualization and navigation. *React · JavaScript · CSS*
- **Book recommendation web app.** Built the complete frontend and the decision flow that guides users to their next book. *React · JavaScript · CSS*
- **Engineering firm website.** Developed key sections and the technical SEO strategy, focused on search visibility and performance. *React · SEO*

---

## 🛠️ Tech Stack

**Cloud, IaC & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Languages & Data**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)

---

<div align="center">

📫 Open to cloud and DevOps roles. Feel free to reach out on <a href="https://www.linkedin.com/in/luis-fernando-marin/">LinkedIn</a> or by <a href="mailto:luisgaviria0329@gmail.com">email</a>.

</div>
