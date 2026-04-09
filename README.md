# Project Management MERN

A full-stack, enterprise-grade project management application built with the MERN stack (MongoDB, Express, React, Node.js). This project is designed with scalability and modern DevOps practices in mind, featuring a fully containerized architecture, infrastructure as code (Terraform), and a GitOps deployment pipeline (ArgoCD & Kubernetes).

## 🚀 Tech Stack

### Frontend
- **React 19**
- **Vite** - Next-generation frontend tooling
- **Tailwind CSS v4** - Utility-first CSS framework
- **TypeScript** - For type safety and better developer experience
- **React Router v7** - Declarative routing
- **Axios** - HTTP client

### Backend
- **Node.js & Express** - Efficient, scalable RESTful API
- **TypeScript**
- **MongoDB & Mongoose** - NoSQL database
- **Redis** - In-memory caching for optimal performance
- **JWT** - Secure authentication

### DevOps & Infrastructure
- **Docker & Docker Compose** - Containerization for local development and deployment
- **Kubernetes (Amazon EKS)** - Container orchestration
- **Terraform** - Infrastructure as Code (IaC)
- **ArgoCD** - GitOps continuous delivery
- **Prometheus & Grafana** - Monitoring and observability
- **GitHub Actions** - CI/CD pipelines

## 📁 Project Structure

```text
.
├── client/                 # React frontend application
├── server/                 # Express backend application
├── terraform/              # Infrastructure as Code (AWS EKS, etc.)
├── kubernetes/             # Kubernetes manifests
├── argocd/                 # ArgoCD configuration for GitOps
├── monitoring/             # Prometheus and Grafana setup
├── .github/workflows/      # GitHub Actions CI pipelines
├── docker-compose.yml      # Local development setup
└── DEVOPS.md               # Advanced DevOps documentation
```

## 🛠️ Prerequisites

To run this application locally, you will need:
- [Docker](https://www.docker.com/products/docker-desktop) and Docker Compose
- [Node.js](https://nodejs.org/) (optional, if running outside of Docker)

## 🏎️ Getting Started (Local Development)

The easiest way to run the application locally is using Docker Compose. It will spin up the MongoDB database, Redis cache, backend server, and frontend client.

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd project-management-mern-main
   ```

2. **Configure Environment Variables:**
   Copy the example environment file and fill in your secrets (or leave the defaults for local testing).
   ```bash
   cp .env.example .env
   ```

3. **Start the containers:**
   ```bash
   docker compose up --build -d
   ```

4. **View the application:**
   - Frontend: `http://localhost:80` (or the port specified in your `.env`)
   - Backend API: `http://localhost:5001`
   - MongoDB: `localhost:27017`
   - Redis: `localhost:6379`

5. **View logs:**
   ```bash
   docker compose logs -f
   ```

6. **Stop the containers:**
   ```bash
   docker compose down
   ```

## 📖 Additional Documentation

- For detailed information regarding our CI/CD pipelines, Kubernetes setup, and Infrastructure management, please refer to the [DevOps Documentation](./DEVOPS.md).
