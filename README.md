# Country Service: CI/CD pipeline from commit to Kubernetes

A Spring Boot REST API that manages countries, used as the base for a complete CI/CD chain: automated tests, code quality analysis, artifact management, containerization and deployment on Kubernetes.

Academic project, DevOps module, ENSI (Tunisia).

## Pipeline overview

```mermaid
flowchart LR
    A[git push] --> B[Jenkins]
    B --> C[Maven build<br/>19 tests + JaCoCo]
    C --> D[SonarQube]
    D --> E[Nexus]
    B --> F[Docker image]
    F --> G[Docker Hub]
    G --> H[Kubernetes<br/>3 replicas]
```

## Tech stack

| Area | Tools |
|---|---|
| Application | Java 17, Spring Boot 3.5 (Spring Data JPA, Spring Data REST), H2, MySQL |
| Tests and quality | JUnit 5, Mockito, MockMvc, JaCoCo, SonarQube |
| CI/CD | Jenkins, Nexus Repository |
| Containers | Docker, Docker Compose, Docker Hub |
| Deployment and automation | Kubernetes, Ansible, Ansible Vault |

## Jenkins pipelines

| File | What it does |
|---|---|
| `Jenkinsfile` | Build, 19 tests, SonarQube analysis, upload of the JAR and of the JaCoCo and Surefire reports to Nexus |
| `Jenkinsfile.docker` | Build, Docker image pushed to Docker Hub, deployment of the container |
| `Jenkinsfile.kubernetes` | Build, Docker image pushed to Docker Hub, deployment to Kubernetes |

## Secrets

No secret is stored in clear text. Jenkins reads the Docker Hub password from its credentials store, and the Ansible variables are encrypted with Ansible Vault (`vault.yml`).

## API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/getcountries` | List all countries |
| GET | `/getcountries/{id}` | Get a country by id |
| GET | `/getcountries/countryname?name=...` | Get a country by name |
| POST | `/addcountry` | Add a country |
| PUT | `/updatecountry/{id}` | Update a country |
| DELETE | `/deletecountry/{id}` | Delete a country |

The application listens on port 8083 and uses an in-memory H2 database. A MySQL configuration is also provided, commented out, in `application.properties`.

## Run it

```bash
# Build and run the tests
./mvnw clean package

# Two instances with Docker Compose (ports 8091 and 8092)
docker compose up --build

# Kubernetes: 3 replicas behind a NodePort service (port 30007)
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Or build, push and deploy in one go with Ansible
ansible-playbook playbookCICD.yml --ask-vault-pass
```

## Tests

19 tests cover the service layer (Mockito), the REST controller (Mockito and MockMvc) and the application context.
