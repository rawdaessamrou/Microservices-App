# CloudStack — Microservices Web Application

A full-stack microservices application with a Python backend and JavaScript frontend, fully containerized and deployed using modern DevOps practices.

---

##  Overview

CloudStack is a containerized microservices application built to demonstrate end-to-end DevOps workflows — from local development with Docker Compose to automated deployments via GitLab CI/CD and infrastructure provisioning with Ansible.

---

## Architecture

```
├── frontend/            
├── backend/             
├── ansible/             
├── docker-compose.yml   
└── .gitlab-ci.yml       
```

---

##  Getting Started

**Prerequisites:** Docker & Docker Compose, Ansible (for provisioning)

```bash
git clone https://github.com/rawdaessamrou/Microservices-App.git
cd Microservices-App
docker-compose up --build
```

The frontend will be available at `http://localhost:3000` and the backend API at `http://localhost:5000`.

**Provision with Ansible:**

```bash
cd ansible
ansible-playbook -i inventory playbook.yml
```

---

## CI/CD Pipeline

This project uses **GitLab CI/CD** to automate the full delivery process — Docker images are built for each service, automated tests run against the backend, and services are deployed automatically on merge to `main`.

---

