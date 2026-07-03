# -Built-my-first-end-to-end-DevOps-CI-CD-pipeline-on-AWS-
# Dockerized Full Stack Deployment with GitHub Actions & AWS EC2

## Project Overview

This project demonstrates a complete DevOps workflow for deploying a containerized application using Docker, GitHub Actions, Docker Hub, and AWS EC2.

The objective was to automate the deployment pipeline from code commit to production deployment without manual intervention.

---

## DevOps Architecture

Developer
      │
      ▼
GitHub Repository
      │
      ▼
GitHub Actions
(Build & Push Images)
      │
      ▼
Docker Hub
      │
      ▼
AWS EC2
(Docker Compose)
      │
      ▼
Running Application

---

## Technologies

- Docker
- Docker Compose
- GitHub Actions
- Docker Hub
- AWS EC2
- Ubuntu
- Linux
- CI/CD
- Nginx

---

## CI/CD Pipeline

✔ Push code to GitHub

↓

✔ GitHub Actions starts automatically

↓

✔ Backend Docker image built

↓

✔ Frontend Docker image built

↓

✔ Images pushed to Docker Hub

↓

✔ EC2 pulls latest images

↓

✔ Docker Compose recreates containers

↓

✔ Application updated automatically

---

## Features

- Automated CI/CD
- Containerized Deployment
- Docker Hub Integration
- AWS EC2 Deployment
- GitHub Actions Workflow
- Zero manual image transfer
- Production-ready deployment workflow

---

## Screenshots

(Add your screenshots here)

- GitHub Actions Success
- Docker Hub Images
- EC2 Instance
- Running Containers
- Running Application

---

## Learning Outcomes

- Docker image creation
- Multi-stage Docker builds
- Docker Compose
- GitHub Actions CI/CD
- Docker Hub Registry
- AWS EC2 Deployment
- Automated Production Deployment
