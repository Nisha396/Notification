# 🚀 Cloud-Native Notification Service — Event-Driven Microservice & GitOps on AWS EKS

## 📌 Overview

An enterprise-grade, event-driven **Notification Microservice** built with **Java 21 & Spring Boot**, decoupled asynchronously via **Apache Kafka (KRaft mode)** and persisted in **PostgreSQL**. 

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

🔧 Key Features Implemented

✅ Event-Driven Architecture: Asynchronous producer/consumer decoupling with Apache Kafka in KRaft mode (no Zookeeper overhead)

✅ Passwordless Cloud CI/CD: GitHub Actions OIDC federation with AWS IAM + Amazon ECR

✅ Cost-Aware Pipeline: Path-filtered CI builds + automated ECR image expiration rules

✅ GitOps Continuous Delivery: Self-healing Argo CD deployments targeting manifests/aws/

✅ Resilient Pod Startup: Kubernetes initContainers (pg_isready) preventing premature JVM crashes while stateful dependencies initialize

✅ Externalized Configuration: 12-Factor environment overrides (SPRING_PROFILES_ACTIVE, SPRING_DATASOURCE_*, SPRING_KAFKA_BOOTSTRAP_SERVERS) via ConfigMaps & Secrets

✅ Full Observability & Alerting: Prometheus ServiceMonitor, custom PromQL panels in Grafana, and Alertmanager downtime rules

☸️ Kubernetes Resources (manifests/aws/)

| Resource | Purpose |
| :--- | :--- |
| **`Deployment` (`notification-deployment`)** | Runs Spring Boot pods with `initContainers`, liveness/readiness probes, and resource limits |
| **`Service` (`LoadBalancer`)** | Exposes the Spring Boot REST API externally on AWS |
| **`Deployment` & `Service` (`ClusterIP`)** | Hosts internal **PostgreSQL 16** (`postgres:5432`) and **Apache Kafka KRaft** (`kafka:9092`) |
| **`ConfigMap` & `Secret`** | Injects non-sensitive endpoints and database credentials securely |
| **`HorizontalPodAutoscaler`** | Scales Spring Boot replicas dynamically based on CPU utilization |
| **`ServiceMonitor` & `PrometheusRule`** | Configures Prometheus scraping (`/actuator/prometheus`) and downtime alerts |

**Production Architecture Note**: Containerized Kafka (single-node KRaft) and PostgreSQL are deployed inside EKS via ClusterIP services for cost-effective cloud validation. In a high-availability production workload, these swap cleanly to Amazon MSK and Amazon RDS (Multi-AZ) via environment variables with zero Java code changes.

📊 Monitoring & Alerting Setup

**Metrics Endpoint**: /actuator/prometheus scraped automatically via ServiceMonitor.

**Alerting**: Configured PrometheusRule + Alertmanager to fire alerts on pod downtime and handle scale-to-zero edge cases.

Sample PromQL Queries

**Application Health**

min(up{namespace="notification-namespace", job="notification-service"})

**Request Rate (RPS**)

rate(http_server_requests_seconds_count{namespace="notification-namespace", pod=~"notification-deployment-.*"}[1m])

**Container CPU Usage**

sum by (pod)(
  rate(container_cpu_usage_seconds_total{
    namespace="notification-namespace",
    pod=~"notification-deployment-.*"
  }[1m])
)

**JVM Memory Usage**

sum(jvm_memory_used_bytes{namespace="notification-namespace"})

🛠️ Setup & Verification Commands

1. **Connect kubectl to AWS EKS**

aws eks update-kubeconfig --region us-west-2 --name notification-eks

2. **Install Argo CD (In-Cluster GitOps)**

kubectl create namespace argocd

kubectl apply -n argocd --server-side --force-conflicts -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)

3. **Verify Pods, Services & End-to-End Persistence**

# Check running pods in application namespace

kubectl get pods -n notification-namespace

# Verify PostgreSQL table and persisted Kafka messages

kubectl exec -it deployment/postgres -n notification-namespace -- psql -U prod_admin_nisha -d notification_db -c "SELECT * FROM notification_message;"

# check kafka console logs

kubectl exec -it deployment/kafka -n notification-namespace -- /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka:9092 --topic notification-topic --from-beginning --timeout-ms 5000

🔍 Real-World Engineering Challenges & Resolutions

☁️ Phase 2: AWS EKS, Kafka KRaft & GitOps Migration

🔴 1. Kafka KRaft Broker Shutdown Loop in EKS

**Problem**: Kafka pod entered CrashLoopBackOff with BrokerLifecycleManager: Shutting down because we were unable to register with the controller quorum.

**Cause**: KAFKA_CONTROLLER_QUORUM_VOTERS pointed to the Kubernetes Service DNS (1@kafka:9093), which only exposed port 9092 and wasn't routable before pod readiness.

**Solution**: Configured KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 for intra-pod controller registration while keeping KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://kafka:9092 for cross-node Spring Boot discovery.

🔴 2. Hibernate 6 Startup Failure (Unable to determine Dialect without JDBC metadata)

**Problem**: Spring Boot pods failed readiness probes and crashed during startup; PostgreSQL logs showed relation "notification_message" does not exist.

**Cause**: Datasource properties were defined inside application-prod.properties, while the container lacked SPRING_PROFILES_ACTIVE=prod and used POSTGRES_* variable names instead of Spring Boot's relaxed-binding SPRING_DATASOURCE_* keys.

**Solution**: Injected SPRING_PROFILES_ACTIVE=prod along with explicit SPRING_DATASOURCE_URL (jdbc:postgresql://postgres:5432/notification_db) and added a wait-for-postgres initContainer (pg_isready) to eliminate startup race conditions.

🔴 3. Unnecessary Docker Builds & ECR Storage Bloat on Manifest Commits

**Problem**: Updating Kubernetes YAML files triggered full Maven builds and pushed duplicate images to ECR.

**Cause**: CI workflow triggered unconditionally on every push to main.

**Solution**: Implemented dorny/paths-filter to run Docker builds only when src/**, pom.xml, or Dockerfile change, paired with an Amazon ECR Lifecycle Policy capping stored images at 5.

🖥️ Phase 1: Initial Kubernetes & Observability Setup (Minikube)

🔴 4. Argo CD OutOfSync Drift Detection

**Problem**: Application remained OutOfSync despite healthy pods.

**Solution**: Configured ignoreDifferences in the Argo CD Application manifest for dynamically injected environment fields.

🔴 5. Startup Probe Port Mismatch
**Problem**: Pods restarted repeatedly due to startup probe failures.

**Solution**: Aligned container probe port (8080) with Spring Boot's embedded Tomcat server port.

🔴 6. Prometheus ServiceMonitor & Grafana Label Filtering
**Problem**: Metrics missing in Prometheus targets and Grafana CPU panels showing node-level noise.

**Solution**: Matched ServiceMonitor label selectors with Service port names (rather than numeric ports) and refined PromQL queries with explicit namespace and regex (pod=~"notification-deployment-.*") filters.

📸 Deployment & Observability Screenshots

🔹 CI Pipeline Run (GitHub Actions + OIDC + ECR)

**GitHub Actions**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3982283f-ef70-4931-b04b-cd6419c27cdf" />
**OIDC**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/76db612f-4893-490a-a37a-c63979973bc2" />
**ECR**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7c8d0c1-d19e-47ac-ba0f-13360e06d0e5" />

🔹 Argo CD Dashboard (Synced & Healthy)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ffef0945-0415-4d1b-8b2b-3150317a97e0" />

🔹 Kubernetes Pods Running
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9d709d5a-b1eb-4280-b25c-49f4a89382ea" />

🔹EKS Pods Running
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d70eafcf-fd76-45e3-b2e8-37a9721a5795" />

🔹 End-to-End API Validation in Postman
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/88b908b1-e6fe-45f3-af04-1d04b7e5bcdf" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/affd4822-89ca-4e85-b679-008a53e27f5d" />

🔹 Prometheus Targets (UP)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/99657ee6-7a56-45a5-b22e-09f8de5ec6ba" />
 
🔹 Grafana Dashboard
<img width="1920" height="1080" alt="grafana-dashboard" src="https://github.com/user-attachments/assets/ee6ebb25-0909-4172-a9c0-3abde3ee4969" />

🔹 Alerting from Promethus UI
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62cc7aaf-ba4d-4460-a5ef-4674412a39b1" />

📈 Future Enhancements
🔒 Migrate runtime secrets from Kubernetes Secrets to AWS Secrets Manager via External Secrets Operator (ESO)
☁️ Swap in-cluster Kafka & PostgreSQL for managed Amazon MSK and Amazon RDS for multi-AZ production resilience
🌐 Add AWS ALB Ingress Controller with TLS termination (ACM) and custom domain routing

📬 Contact
Built by Nisha Bansal — Senior Java & Cloud-Native Backend Engineer. Feel free to connect for feedback or collaboration!


 



