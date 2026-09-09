<p align="center">
  <img src="YOUR-CURRENT-LOGO-URL" width="150" alt="Cloud Engineering Lab Logo">
</p>

<h1 align="center">Cloud Engineering Lab</h1>

<p align="center">
  <strong>Build. Learn. Deploy.</strong>
</p>

<p align="center">
  Real-world cloud engineering projects built with Infrastructure as Code.
</p>

---

## Welcome

Cloud Engineering Lab is a project-based learning platform for people who want to learn how cloud infrastructure is actually designed, built, secured and operated.

Instead of learning Terraform commands or cloud services in isolation, every lab starts with a real engineering problem.

We design the architecture, build it with Terraform, test it, troubleshoot it and improve it as the projects become more advanced.

The goal is simple:

> Start by deploying your first web server.  
> Finish by engineering production-grade cloud platforms.

---

## How Cloud Engineering Lab Works

Every project starts with a requirement.

For example:

> "We need to deploy a website in the cloud."

That requirement naturally introduces the technologies needed to solve it:

```text
Requirement
    │
    ▼
Architecture
    │
    ▼
Cloud Infrastructure
    │
    ▼
Terraform
    │
    ▼
Deploy
    │
    ▼
Test
    │
    ▼
Improve
```

You won't learn networking because it's "Chapter 4."

You'll learn networking because the server you're building needs a network.

You won't learn Terraform modules because it's the next Terraform feature.

You'll learn modules when duplicated infrastructure becomes a real engineering problem.

---

## What You'll Learn

Projects progressively cover:

- ☁️ Cloud architecture
- 🏗️ Terraform & Infrastructure as Code
- 🌐 Networking
- 🐧 Linux
- 🔐 Identity & access
- 🛡️ Cloud security
- 🗄️ Storage & databases
- 📦 Containers
- ☸️ Kubernetes
- 🔑 Secrets management
- 🌍 DNS & TLS
- 📊 Monitoring & observability
- 🔄 Git & source control
- ⚙️ CI/CD
- 🧪 Infrastructure testing
- 📜 Policy as Code
- 💰 Cloud cost awareness
- 🚨 Troubleshooting & recovery
- 🌎 High availability & disaster recovery
- 🏢 Enterprise cloud architecture

---

## Cloud Platforms

Cloud Engineering Lab starts with **Microsoft Azure**.

Once the project library is established, the same engineering problems will be implemented across other major cloud platforms.

| Cloud | Status |
|---|---|
| Microsoft Azure | 🛠️ In Development |
| Amazon Web Services | 📅 Planned |
| Google Cloud Platform | 📅 Planned |
| Oracle Cloud Infrastructure | 📅 Planned |
| Alibaba Cloud | 📅 Planned |

The cloud provider may change.

The engineering problem doesn't.

---

## Project Roadmap

Projects increase in difficulty as the platform evolves.

### 🟢 Foundations

Start with a real application and learn the fundamentals by building it.

```text
Deploy a Web Server
        ↓
Scale the Web Tier
        ↓
Configuration-Driven Infrastructure
        ↓
Remove Hard-Coding
        ↓
High Availability
        ↓
Private Infrastructure
        ↓
Managed Databases
        ↓
Secrets Management
```

### 🟡 Infrastructure Engineering

Move from working Terraform to maintainable Terraform.

```text
Standards
    ↓
Reusable Modules
    ↓
Remote State
    ↓
Multiple Environments
    ↓
Production Platforms
```

### 🟠 Automation & Platform Engineering

Infrastructure becomes part of an engineering delivery process.

```text
Git
 ↓
CI
 ↓
Terraform Plan
 ↓
Testing
 ↓
Approval
 ↓
Automated Deployment
```

### 🔴 Security & Operations

Learn how infrastructure is protected and operated after deployment.

```text
Security Scanning
        ↓
Least Privilege
        ↓
Policy as Code
        ↓
Monitoring
        ↓
Drift Detection
        ↓
Recovery
```

### 🟣 Enterprise Cloud Engineering

Finish by solving architecture problems rather than following tutorials.

```text
Hub & Spoke Networking
        ↓
Multi-Subscription Architecture
        ↓
Landing Zones
        ↓
Multi-Region Platforms
        ↓
Disaster Recovery
        ↓
Production Cloud Platform
```

---

## Current Project

### Project 001 — Deploy Your First Web Server

**Cloud:** Microsoft Azure  
**Infrastructure as Code:** Terraform  
**Difficulty:** Beginner  
**Status:** 🛠️ In Development

The requirement:

> Deploy a Linux web server in Azure and make a website available over the internet.

To solve that requirement we'll build:

```text
Internet
   │
   ▼
Public IP
   │
   ▼
Network Security
   │
   ▼
Virtual Network
   │
   ▼
Subnet
   │
   ▼
Linux VM
   │
   ▼
NGINX
```

Along the way we'll naturally learn Terraform, Azure networking, CIDR ranges, Linux, HTTP, SSH, cloud-init, Git and infrastructure lifecycle management.

---

## Every Project Includes

Every Cloud Engineering Lab project aims to include:

- ✅ Real engineering requirement
- ✅ Architecture diagram
- ✅ Production-minded Terraform
- ✅ Source code
- ✅ Step-by-step documentation
- ✅ Engineering explanations
- ✅ Security considerations
- ✅ Cost considerations
- ✅ Testing and verification
- ✅ Troubleshooting
- ✅ Cleanup / decommissioning
- ✅ Companion video

Projects won't just show **how** something works.

They'll explain **why it was designed that way**.

---

## Project Repository

The public `projects` repository contains the Cloud Engineering Lab project library.

Projects use a project-first structure:

```text
projects/
│
├── 001-web-server/
│   ├── README.md
│   ├── architecture/
│   │
│   ├── azure/
│   │   └── terraform/
│   │
│   ├── aws/
│   ├── gcp/
│   ├── oracle/
│   └── alibaba/
│
├── 002-scale-web-tier/
│
└── ...
```

This allows the same engineering requirement to be implemented across multiple cloud providers without turning the curriculum into disconnected provider tutorials.

---

## Multi-Cloud Engineering

As Cloud Engineering Lab grows, selected projects will be rebuilt across multiple cloud providers.

For example:

```text
Project 001 — Deploy a Web Server

├── Microsoft Azure
├── AWS
├── Google Cloud
├── Oracle Cloud
└── Alibaba Cloud
```

This makes it possible to compare how different clouds solve the **same infrastructure problem**.

---

## Follow the Lab

🌐 **cloudengineeringlab.com**

▶️ **YouTube — @CloudEngineeringLab**

---

<p align="center">
  <strong>Build.</strong><br>
  <strong>Learn.</strong><br>
  <strong>Deploy.</strong>
</p>
