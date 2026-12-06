# 🚀 Cloud-Native Notification Service — Event-Driven Microservice & GitOps on AWS EKS

## 📌 Overview

An enterprise-grade, event-driven **Notification Microservice** built with **Java 17 & Spring Boot**, decoupled asynchronously via **Apache Kafka (KRaft mode)** and persisted in **PostgreSQL**. 

The platform demonstrates a complete cloud-native **CI/CD & GitOps workflow** on **AWS EKS**:
- **Passwordless CI:** GitHub Actions authenticates to AWS via **OIDC** (zero static IAM keys), optimizes builds via **path-based filtering**, and pushes immutable images to **Amazon ECR** (governed by lifecycle retention policies).
- **Automated GitOps CD:** **Argo CD** runs inside the EKS cluster, continuously reconciling declarative Kubernetes manifests (`manifests/aws/`) to deliver zero-touch rollouts.
- **Full-Stack Observability:** Instrumented with **Spring Boot Actuator**, **Prometheus** (`ServiceMonitor`), **Alertmanager**, and **Grafana**.

---

## ⚙️ Tech Stack

- **Backend & Messaging:** Java 21, Spring Boot 3.x, Spring Data JPA (Hibernate 6), Apache Kafka (KRaft Mode — Zookeeper-free)
- **Database:** PostgreSQL 16
- **Cloud & Orchestration:** AWS EKS (Multi-Node Cluster), AWS LoadBalancer, Amazon ECR (with Lifecycle Policies), AWS IAM (OIDC Federation)
- **CI/CD & GitOps:** GitHub Actions (`dorny/paths-filter`, OIDC), Argo CD
- **Observability & Alerting:** Prometheus, Grafana, Alertmanager, Spring Boot Actuator

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph Client["External Client"]
        User["REST Client / Postman"]
    end

    subgraph CICD["CI/CD & GitOps Pipeline"]
        Dev["Developer Push (main)"] --> GHA["GitHub Actions\n(Path Filter: src/**, pom.xml)"]
        GHA -- "OIDC Token\n(sts:AssumeRoleWithWebIdentity)" --> IAM["AWS IAM Role\n(GitHubActionsDeployRole)"]
        IAM --> ECR["Amazon ECR\n(Private Registry + Lifecycle Policy)"]
        GHA -- "Update Image Tag\n[skip ci]" --> GitRepo["GitHub Repo\n(manifests/aws/)"]
        ArgoCD["Argo CD Controller\n(In-Cluster GitOps)"] -- "Polls & Syncs" --> GitRepo
    end

    subgraph EKS["AWS EKS Cluster (namespace: notification-namespace)"]
        LB["AWS LoadBalancer Service"]
        
        subgraph AppPods["Spring Boot Pods (notification-deployment)"]
            Init["initContainer\n(pg_isready check)"] --> Producer["REST Controller &\nKafka Producer"]
            Consumer["@KafkaListener\nConsumer"]
        end

        subgraph DataPlane["Internal Stateful Services (ClusterIP)"]
            Kafka["Apache Kafka Broker\n(KRaft Mode | Port 9092)"]
            Postgres["PostgreSQL 16\n(notification_db | Port 5432)"]
        end

        subgraph Observability["Monitoring Stack"]
            Prom["Prometheus\n(ServiceMonitor)"] --> Graf["Grafana Dashboards &\nAlertmanager"]
        end
    end

    User -- "POST / GET" --> LB
    LB --> Producer
    Producer -- "Publish Event" --> Kafka
    Kafka -- "Consume Event" --> Consumer
    Consumer -- "Persist Entity\n(notification_message)" --> Postgres
    ArgoCD -- "Reconciles" --> AppPods
    ArgoCD -- "Reconciles" --> DataPlane
    ECR -. "Pull Image" .-> AppPods
    Prom -- "Scrapes /actuator/prometheus" --> AppPods
```

Legacy Local / Minikube Architecture Reference
🔄 End-to-End Request & Deployment Flow
1. Runtime Event Flow (Asynchronous Decoupling)
a. Client sends a POST request to the AWS LoadBalancer endpoint.
b. Spring Boot Producer validates the payload and publishes an event to the Apache Kafka topic (kafka:9092).
c. Spring Boot @KafkaListener Consumer asynchronously reads the message from Kafka and persists it to PostgreSQL (notification_db.notification_message).
d. Client retrieves persisted notifications via GET requests.

2. Cost-Optimized CI/CD & GitOps Flow
a. Path-Based Change Detection (dorny/paths-filter):
    * Changes to src/****, pom.xml, or Dockerfile trigger Maven tests, Docker build, and push to Amazon ECR.
    * Manifest-only edits (manifests/aws/**) or documentation updates skip Docker builds completely, saving CI compute and ECR storage.
b. Keyless AWS Authentication (OIDC): GitHub Actions assumes GitHubActionsDeployRole via OpenID Connect—eliminating long-lived AWS access keys.
c. ECR Lifecycle Policy: Automatically caps retained images to the 5 most recent builds, purging stale layers to keep storage costs near zero.
d. Argo CD Reconciliation: Detects manifest updates in Git and performs declarative rollouts into notification-namespace.

