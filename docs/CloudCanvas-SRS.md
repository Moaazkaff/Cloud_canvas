# CloudCanvas – Software Requirements Specification (SRS)

## 1. Project Overview

CloudCanvas is a visual cloud infrastructure design, validation, security analysis, AI-assisted modeling, and automated deployment platform built around Terraform and AWS. Users can visually design cloud architectures on a canvas, convert designs into a structured Infrastructure Model, run validation and security checks, leverage AI assistance, generate and download Terraform configurations, and test/deploy infrastructure on AWS.

### Requirements Map

```mermaid
mindmap
  root((CloudCanvas SRS))
    Functional
      User and Account Management
        FR-01 to FR-03
      Project and Templates
        FR-04 to FR-06
      Visual Designer and Modeling
        FR-07 to FR-13
      Validation and Deployment
        FR-14 to FR-19
      AI and Security Analysis
        FR-20 to FR-22
    Non-Functional
      Security
        NFR-01 to NFR-03
      Reliability
        NFR-04 to NFR-05
      Scalability
        NFR-06
      Maintainability
        NFR-07
      Performance
        NFR-08
      Usability
        NFR-09
```

### Core Workflow

```mermaid
flowchart LR
    A[Design on Canvas] --> B[Infrastructure Model]
    B --> C[Design and Dependency Validation]
    C --> D[Terraform Code Generation]
    D --> E[terraform validate]
    E --> F[terraform plan]
    F --> G[terraform apply on AWS]
    D --> H[Download Terraform Code]
    B --> I[Security Analysis]
    J[AI Assistant] -.-> A
    J -.-> I
```

---

## 2. Stakeholders

```mermaid
flowchart TB
    U[End User] -->|designs and deploys| S[System / Backend and Terraform Engine]
    S -->|requests generation and scanning| AI[AI Service]
    AI -->|diagrams, recommendations, scan results| S
    S -->|validate, plan, apply, destroy| AWS[AWS Cloud Provider]
    ADM[Administrator] -->|manages access and roles| S
```

| Stakeholder | Description |
|---|---|
| End User (Developer / Cloud Beginner / DevOps) | Creates and manages projects, designs visual architectures, configures resources, runs validations/deployments, interacts with the AI assistant, and downloads Terraform code. |
| System / Backend & Terraform Engine | Converts visual designs into an Infrastructure Model, resolves resource dependencies, generates Terraform code, executes validation/planning/deployment workflows, and enforces security/validation rules. |
| AI Service | Generates diagrams/architectures from natural language prompts or uploaded documents, provides recommendations, and performs security validation/scanning on code. |
| AWS Cloud Provider | Target cloud environment where generated Terraform configurations are validated, planned, tested, and provisioned/destroyed. |
| Administrator | Oversees system access, roles, and platform governance. |

---

## 3. Functional Requirements

| ID | Category | Requirement | Description |
|---|---|---|---|
| FR-01 | 3.1 User & Account Management | User Registration & Login | Users can register for a new account and log in to access the platform. |
| FR-02 | 3.1 User & Account Management | Authentication & Authorization | The system shall authenticate users and enforce role/resource-based authorization for accessing and modifying projects and actions. |
| FR-03 | 3.1 User & Account Management | Account Deletion | Users can permanently delete their account and associated data in accordance with system policies. |
| FR-04 | 3.2 Project & Templates | Project Management | Users can create, view, update, organize, and delete infrastructure projects. |
| FR-05 | 3.2 Project & Templates | System Architecture Selection | Users can select from predefined reference system architectures as a starting point for their design. |
| FR-06 | 3.2 Project & Templates | Common Project Templates | Users can choose from commonly used project templates (such as e-commerce, education, web applications, etc.) and customize them. |
| FR-07 | 3.3 Visual Designer & Modeling | Categorized Resource Catalog | Cloud resources (such as VPC, Subnets, EC2, Security Groups, RDS, S3, etc.) shall be organized into clear categories. |
| FR-08 | 3.3 Visual Designer & Modeling | Resource Search | Users can search and filter available cloud resources in the catalog. |
| FR-09 | 3.3 Visual Designer & Modeling | Drag-and-Drop Canvas | Users can drag cloud resources from the resource panel and drop them onto a visual canvas to build their infrastructure diagram. |
| FR-10 | 3.3 Visual Designer & Modeling | Resource Configuration & Template Modification | Users can configure resource properties and modify resource parameters/templates directly from the visual editor. |
| FR-11 | 3.3 Visual Designer & Modeling | Resource Connections & Relationships | Users can visually connect resources (e.g., web server to database, VPC to subnets and compute instances) to represent relationships and dependencies. |
| FR-12 | 3.3 Visual Designer & Modeling | Infrastructure Model & Graph Representation | The system shall transform the visual diagram (nodes and edges/connections) into a structured Infrastructure Model that captures resources, properties, relationships, and dependencies. |
| FR-13 | 3.3 Visual Designer & Modeling | Save & Load Designs | Users can save their visual designs and Infrastructure Models and reload them later for continued editing. |
| FR-14 | 3.4 Validation & Deployment | Design & Dependency Validation | The system shall validate resource configurations, connection rules, and resource dependencies, reporting errors and warnings before generation/deployment. |
| FR-15 | 3.4 Validation & Deployment | Terraform Code Generation | The system shall map the validated Infrastructure Model and its dependencies into structured Terraform code using templates/modules, variables, and outputs. |
| FR-16 | 3.4 Validation & Deployment | Terraform Syntax Validation (`terraform validate`) | The system shall validate generated Terraform code for syntax and structural correctness. |
| FR-17 | 3.4 Validation & Deployment | Terraform Execution Plan (`terraform plan`) | The system shall generate and display an execution plan showing intended infrastructure changes on AWS. |
| FR-18 | 3.4 Validation & Deployment | Terraform Deployment (`terraform apply`) | Authorized users can provision/apply the infrastructure on AWS and inspect execution status/results (as well as tear down test environments when applicable). |
| FR-19 | 3.4 Validation & Deployment | Download Generated Terraform Code | Users can download the generated Terraform files for local or external use. |
| FR-20 | 3.5 AI Assistant & Security | AI Diagram Generation from Prompt or Document | Users can provide natural language descriptions (via chat) or upload documents to have the AI generate a suggested infrastructure diagram/model. |
| FR-21 | 3.5 AI Assistant & Security | AI Architecture Recommendations | The AI assistant can suggest architectural improvements, patterns, or best practices based on user intent and designs. |
| FR-22 | 3.5 AI Assistant & Security | Security Analysis & Code Scanning | The system (including AI-assisted analysis) shall scan and validate infrastructure designs and user-uploaded or generated code for security misconfigurations and vulnerabilities, providing actionable feedback. |

---

## 4. Non-Functional Requirements

| ID | Category | Requirement | Description |
|---|---|---|---|
| NFR-01 | 4.1 Security | Access & Credential Protection | Sensitive data—including user credentials, authentication tokens, and cloud/AWS credentials—must be securely handled, encrypted in transit and at rest, and never exposed in logs or generated artifacts. |
| NFR-02 | 4.1 Security | Least Privilege | Cloud test/deployment operations and service permissions should follow the principle of least privilege, with clean teardown of temporary test resources and credentials. |
| NFR-03 | 4.1 Security | Secure Code & Infrastructure Posture | The platform must detect insecure configurations (such as overly permissive network access, public databases, or missing encryption) and protect against malicious or malformed uploaded inputs. |
| NFR-04 | 4.2 Reliability | Deterministic Model & Dependency Resolution | Translating visual graphs and relationships into Terraform code must reliably preserve resource dependencies and avoid invalid reference mappings. |
| NFR-05 | 4.2 Reliability | Fault Tolerance & Safe Execution | The system must gracefully handle validation errors, Terraform CLI/AWS execution failures, and AI/external service timeouts without corrupting saved project states. |
| NFR-06 | 4.3 Scalability | Workload & User Growth | The platform architecture should support growing numbers of users, projects, complex infrastructure graphs, and concurrent validation, code generation, or deployment jobs. |
| NFR-07 | 4.4 Maintainability | Modular & Extensible Architecture | System components (visual editor, infrastructure model, validation engine, Terraform templates/modules, generator, security analyzer, and AI assistant) should be modular and loosely coupled so new cloud resources, rules, and templates can be added with minimal friction. |
| NFR-08 | 4.5 Performance | Responsive Interaction & Timely Processing | The visual canvas should provide smooth drag-and-drop and editing responsiveness, while model conversion, validation, code generation, and Terraform plan/apply operations execute within acceptable time bounds with clear progress/status feedback. |
| NFR-09 | 4.6 Usability | Intuitive Visual Workflow | The interface should enable users—including those with limited Terraform or AWS experience—to visually compose, understand, validate, and fix infrastructure designs with clear labels, error messages, and guided templates. |
