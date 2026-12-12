# Three-Tier Application Deployment on AWS EKS with Jenkins CI/CD

A production-style DevOps project that deploys a three-tier web application (frontend, backend, database) on **Amazon EKS** using **Docker**, **Amazon ECR**, **Kubernetes**, and a **Jenkins** CI/CD pipeline.

> Based on [TWSThreeTierAppChallenge](https://github.com/LondheShubham153/TWSThreeTierAppChallenge) by LondheShubham153. The application code originates from that project; the deployment setup and pipelines in this repository are my own work.

---

## Architecture

Developer --> GitHub --> Jenkins --> Docker Build --> Amazon ECR
                                                         |
                                                         v
                          +--------------- Amazon EKS Cluster ---------------+
                          |                                                   |
   User --> Ingress/LB -->|  Frontend Pod  -->  Backend Pod  -->  Database    |
                          |  (React)            (Node.js API)     (MongoDB)   |
                          +---------------------------------------------------+


---


**Three tiers:**

| Tier  | Role | Kubernetes Resources |
|------|------|----------------------|
| Frontend | User interface | Deployment, Service |
| Backend | REST API / business logic | Deployment, Service |
| Database | Persistent data storage | Deployment/StatefulSet, Service, PV/PVC, Secret |

---

## Tech Stack

- **Cloud:** AWS (EKS, ECR, EC2, IAM, VPC, ELB)
- **Containers:** Docker
- **Orchestration:** Kubernetes (kubectl, eksctl)
- **CI/CD:** Jenkins (declarative pipeline)
- **Version Control:** Git, GitHub
- **Application:** React frontend, Node.js backend, MongoDB database

---

## Project Structure


├── frontend/                 # Frontend source + Dockerfile
├── backend/                  # Backend source + Dockerfile
├── Kubernetes-Manifests-file/
│   ├── Database/             # DB deployment, service, secret, PV/PVC
│   ├── Backend/              # Backend deployment and service
│   ├── Frontend/             # Frontend deployment and service
│   └── ingress.yaml          # Ingress rules
├── Jenkinsfile               # CI/CD pipeline definition
└── README.md

---

## Future Improvements

- Provision infrastructure with Terraform
- Add monitoring with Prometheus and Grafana
- Add HTTPS with cert-manager and a custom domain via Route 53
- Add image vulnerability scanning (Trivy) to the pipeline
- Move to GitOps with Argo CD

---

## Author

**Madhura Hukkire**
GitHub: [@MadhuraHukkire](https://github.com/MadhuraHukkire)
