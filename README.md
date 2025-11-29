# Book My Show Clone - DevOps Deployment Project

A comprehensive DevOps project demonstrating the deployment and monitoring of a Book My Show Clone application using modern DevSecOps practices and cloud-native technologies.

## 📋 Project Overview

This project showcases a complete DevOps pipeline for deploying a Book My Show Clone application across multiple environments using containerization, orchestration, and monitoring tools. The pipeline includes automated builds, security scanning, code quality checks, and production deployment on AWS EKS.

## 🛠️ Technologies & Tools

| Category | Tools |
|----------|-------|
| **Source Control** | GitHub |
| **CI/CD Pipeline** | Jenkins |
| **Code Quality** | SonarQube |
| **Security Scanning** | OWASP Dependency Check, Trivy |
| **Containerization** | Docker |
| **Container Registry** | Docker Hub |
| **Orchestration** | Kubernetes (AWS EKS) |
| **Monitoring** | Prometheus, Grafana |

## 🚀 Project Architecture

### Phase 1: Container Deployment
- Source code checkout and analysis
- Code quality and security scanning
- Docker image build and push to registry
- Container deployment with service exposure

### Phase 2: EKS Cluster Deployment
- AWS EKS cluster creation and configuration
- Node group setup with auto-scaling
- Application deployment with Kubernetes manifests
- Service discovery and load balancing
- Monitoring stack integration

## 📁 Project Structure

```
Book-My-Show/
├── bookmyshow-app/         # React application source
├── Jenkinsfile1            # Docker deployment pipeline
├── Jenkinsfile2            # EKS deployment pipeline
├── deployment.yml          # Kubernetes deployment manifest
├── service.yml             # Kubernetes service configuration
├── BMS-Document.txt        # Complete setup documentation
└── README.md               # Project overview
```

## 🔄 CI/CD Pipeline Flow

### Docker Deployment Pipeline
1. **Code Checkout** → Fetch from GitHub
2. **Build** → Create Docker image
3. **Push** → Push to Docker Hub registry
4. **Deploy** → Run in Docker container
5. **Notify** → Send build status email

### EKS Deployment Pipeline
1. **Code Checkout** → Fetch from GitHub
2. **Security Analysis** → Code and dependency scanning
3. **Build** → Create Docker image
4. **Registry Push** → Push to Docker Hub
5. **Deploy to K8s** → Deploy to EKS cluster
6. **Notifications** → Send deployment status

## 📦 Prerequisites

- AWS Account with EKS access
- Docker and Docker Hub account
- kubectl and eksctl CLI tools
- Node.js and npm
- Jenkins server with required plugins
- SonarQube instance
- AWS EC2 instance for Jenkins (t2.medium minimum)

## 🎯 Key Features

- **Dual Deployment Pipelines** - Both Docker and Kubernetes deployment options
- **DevSecOps Approach** - Security integrated at every stage
- **Automated Builds** - Fully automated CI/CD workflows
- **Scalable Architecture** - Kubernetes-based auto-scaling
- **Comprehensive Monitoring** - Real-time metrics and visualization
- **Container Security** - Trivy scanning and OWASP analysis
- **Production Ready** - Industry-standard tools and practices

## 📊 Monitoring & Observability

Complete monitoring setup with:
- **Prometheus** - Metrics collection from applications and infrastructure
- **Grafana** - Visual dashboards and real-time monitoring
- **Alert Configuration** - Automated alerts for anomalies
- **Performance Metrics** - Application and system-level monitoring

## 🔐 Security Features

- Source code analysis and quality gates
- Dependency vulnerability scanning with OWASP
- Container image scanning with Trivy
- IAM roles and policies for AWS access
- Network segmentation with VPC and security groups
- Secret management for sensitive data

## 🚀 Deployment Options

### Option 1: Docker Container Deployment
- Single container deployment
- Suitable for development and testing
- Quick deployment with minimal setup
- Ideal for small-scale applications

### Option 2: EKS Cluster Deployment
- Production-grade Kubernetes deployment
- Auto-scaling and high availability
- Load balancing and service discovery
- Enterprise-ready infrastructure

## 📚 Documentation

Complete setup and deployment instructions available in:
- **BMS-Document.txt** - Step-by-step deployment guide
- **Jenkinsfile configurations** - Pipeline definitions
- **Kubernetes manifests** - Application deployment specs

## 💡 Learning Outcomes

This project covers:
- End-to-end DevOps pipeline implementation
- Docker containerization best practices
- Kubernetes orchestration fundamentals
- CI/CD automation with Jenkins
- Infrastructure as Code principles
- DevSecOps integration
- Cloud deployment on AWS EKS
- Monitoring and observability

## 🤝 Contributing

Contributions are welcome! Feel free to submit pull requests and open issues for improvements.

## 📄 License

This project is provided for educational purposes.

## 📞 Support

For detailed setup instructions, refer to the project documentation files included in the repository.
