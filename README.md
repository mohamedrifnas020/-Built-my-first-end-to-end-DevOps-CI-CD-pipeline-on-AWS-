# -Built-my-first-end-to-end-DevOps-CI-CD-pipeline-on-AWS-
# 🚀 Full-Stack DevOps Todo Application

A production-ready **Todo application** demonstrating modern **DevOps practices**, **containerization**, and **CI/CD automation** on AWS cloud infrastructure.

---

## 📋 Overview

This project showcases a complete DevOps pipeline with:

- **🐳 Docker Containerization** - Microservices architecture with frontend & backend
- **🔄 CI/CD Pipeline** - Automated build, test, and deployment with GitHub Actions
- **📦 Container Registry** - Docker Hub for image management
- **☁️ Cloud Deployment** - AWS EC2 instance with automated deployment
- **⚙️ Infrastructure as Code** - Docker Compose for reproducible deployments

### Live Demo
🌐 **Application:** [http://16.112.161.150:3000](http://16.112.161.150:3000)

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     GitHub Repository                        │
│  Code Push → GitHub Actions Triggers Workflow               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   GitHub Actions CI/CD                       │
│  ✓ Build Docker Images (Backend & Frontend)                 │
│  ✓ Push to Docker Hub Registry                              │
│  ✓ SSH into EC2 Instance                                    │
│  ✓ Deploy with Docker Compose                               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   Docker Hub Registry                         │
│  todo-app-backend:latest                                    │
│  todo-app-frontend:latest                                   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              AWS EC2 (16.112.161.150)                        │
│  ┌────────────────────────────────────────┐                │
│  │   Docker Compose Orchestration         │                │
│  │   ├── todo-backend (Port 5000)        │                │
│  │   ├── todo-frontend (Port 3000)       │                │
│  │   └── SQLite Database                 │                │
│  └────────────────────────────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### **Frontend**
- **React.js** - UI framework
- **Nginx** - Web server (production)
- **Docker** - Containerization

### **Backend**
- **Node.js + Express** - API server
- **SQLite** - Database
- **Docker** - Containerization

### **DevOps & Cloud**
- **Docker** - Container platform
- **Docker Compose** - Multi-container orchestration
- **GitHub Actions** - CI/CD automation
- **Docker Hub** - Container registry
- **AWS EC2** - Cloud infrastructure
- **Ubuntu 26.04 LTS** - Operating system

---

## 📦 Project Structure

```
todo-app/
├── .github/
│   └── workflows/
│       └── deploy.yml                 # CI/CD Pipeline Configuration
├── backend/
│   ├── server.js                      # Express API Server
│   ├── package.json
│   ├── dockerfile.backend             # Backend container image
│   └── todos.db                       # SQLite database
├── frontend/
│   ├── src/
│   │   ├── App.js                     # React main component
│   │   └── index.js
│   ├── package.json
│   └── dockerfile.frontend            # Frontend container image
├── docker-compose.yml                 # Container orchestration
└── README.md
```

---

## 🚀 Quick Start

### **Prerequisites**
- Docker & Docker Compose installed
- Git configured
- AWS EC2 instance (or any Linux server)

### **Local Development**

```bash
# Clone the repository
git clone https://github.com/mohamedrifnas020/todo-app.git
cd todo-app

# Start containers
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:5000/api
```

### **Production Deployment (AWS EC2)**

```bash
# SSH into EC2 instance
ssh -i your-key.pem ubuntu@your-ec2-ip

# Clone and navigate
git clone https://github.com/mohamedrifnas020/todo-app.git
cd todo-app

# Start containers with Docker Compose
docker-compose up -d

# Verify deployment
docker-compose ps
```

---

## 🔄 CI/CD Pipeline Workflow

### **Automated Pipeline Stages**

Every push to the `main` branch triggers:

1. **🏗️ Build Stage (1m 11s)**
   - Checkout source code
   - Set up Docker Build context
   - Build backend Docker image
   - Build frontend Docker image (with API_URL build arg)

2. **📤 Push Stage (30s)**
   - Authenticate with Docker Hub
   - Push backend image: `rifnasdocker/todo-app-backend:latest`
   - Push frontend image: `rifnasdocker/todo-app-frontend:latest`
   - Tag with commit SHA for versioning

3. **🚀 Deploy Stage (34s)**
   - SSH into AWS EC2 instance
   - Pull latest images from Docker Hub
   - Stop old containers
   - Start new containers with `docker compose up -d`
   - Verify deployment status

4. **✅ Notification Stage (2s)**
   - Confirm successful deployment

**Total Pipeline Duration:** ~2 minutes

### **Workflow File Configuration**

```yaml
# .github/workflows/deploy.yml
name: Build and Deploy to Docker Hub

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - Build Docker images
      - Push to Docker Hub registry
      
  deploy-to-ec2:
    needs: build-and-push
    steps:
      - SSH into EC2
      - Pull images & restart containers
```

---

## 🔐 Security & Environment Variables

### **GitHub Secrets (CI/CD)**
- `DOCKER_USERNAME` - Docker Hub username
- `DOCKER_PASSWORD` - Docker Hub access token
- `EC2_HOST` - EC2 instance IP address
- `EC2_USERNAME` - EC2 SSH username (ubuntu)
- `EC2_PRIVATE_KEY` - EC2 SSH private key

### **Docker Compose Environment**
```yaml
environment:
  REACT_APP_API_URL: http://16.112.161.150:5000/api
  PORT: 5000
```

---

## 📊 Key Features Implemented

### ✅ **Docker & Containerization**
- Multi-stage Docker builds for optimized images
- Separate Dockerfiles for backend & frontend
- Nginx reverse proxy for production frontend

### ✅ **Docker Compose Orchestration**
- Multi-container orchestration
- Service dependency management
- Volume persistence for database
- Port mapping and networking

### ✅ **GitHub Actions CI/CD**
- Automated testing on code push
- Automated Docker image building
- Automated registry push (Docker Hub)
- Automated EC2 deployment
- Commit SHA versioning

### ✅ **AWS Cloud Infrastructure**
- EC2 t3.small instance (Ubuntu 26.04)
- Security group configuration (ports 3000, 5000, 80)
- SSH key-based authentication
- Scalable and reproducible infrastructure

### ✅ **Infrastructure as Code**
- Docker Compose defines all infrastructure
- Reproducible deployments across environments
- Version control for infrastructure

---

## 📈 Deployment Metrics

| Metric | Value |
|--------|-------|
| Build Time | 1m 11s |
| Push Time | 30s |
| Deployment Time | 34s |
| Total Pipeline Time | ~2m 15s |
| Docker Image Size (Frontend) | 21.1 MB |
| Docker Image Size (Backend) | 154 MB |
| EC2 Instance Type | t3.small |
| EC2 Region | ap-south-2 (Asia Pacific) |

---

## 🔍 Monitoring & Debugging

### **Check Pipeline Status**
```bash
# View GitHub Actions
https://github.com/mohamedrifnas020/todo-app/actions
```

### **Monitor Docker Hub**
```bash
# View pushed images
https://hub.docker.com/r/rifnasdocker/todo-app-frontend
https://hub.docker.com/r/rifnasdocker/todo-app-backend
```

### **Verify EC2 Deployment**
```bash
# SSH into instance
ssh -i key.pem ubuntu@16.112.161.150

# Check running containers
docker compose ps

# View container logs
docker compose logs -f frontend
docker compose logs -f backend

# Check image versions
docker images | grep todo
```

---

## 🎯 DevOps Learning Outcomes

This project demonstrates:

1. ✅ **Container Orchestration** - Managing multiple containers with Docker Compose
2. ✅ **CI/CD Automation** - Fully automated build and deployment pipeline
3. ✅ **Infrastructure as Code** - Reproducible infrastructure definitions
4. ✅ **Cloud Deployment** - AWS EC2 instance management
5. ✅ **Container Registry** - Docker Hub image management
6. ✅ **Secret Management** - GitHub Secrets for secure credential storage
7. ✅ **SSH Deployment** - Remote server automation via SSH
8. ✅ **Version Control** - Git-based workflow with commit tagging

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit changes (`git commit -m "Add feature"`)
4. Push to branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📝 License

This project is open source and available under the **MIT License**.

---

## 👤 Author

**Mohamed Rifnas** - DevOps Engineer & Full Stack Developer

- GitHub: [@mohamedrifnas020](https://github.com/mohamedrifnas020)
- Docker Hub: [@rifnasdocker](https://hub.docker.com/u/rifnasdocker)

---

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on [GitHub](https://github.com/mohamedrifnas020/todo-app/issues)
- Check existing documentation
- Review CI/CD pipeline logs

---

## 🎓 Learning Resources

- [Docker Documentation](https://docs.docker.com/)
- [GitHub Actions Guide](https://docs.github.com/en/actions)
- [AWS EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

---

**⭐ If this project helped you learn DevOps & CI/CD, please star the repository!**

---

*Last Updated: July 3, 2026*
*Pipeline Status: ✅ All Workflows Passing*

