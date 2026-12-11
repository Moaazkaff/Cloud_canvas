# CloudCanvas – Sequence Diagrams

These sequence diagrams illustrate the runtime interactions across the CloudCanvas platform based on [CloudCanvas-SRS -v1.md](file:///c:/Users/star/Documents/Obsidian%20Vault/Cloud%20Canvas%20docs/CloudCanvas-SRS%20-v1.md) and [cloud canvas use case.md](file:///c:/Users/star/Documents/Obsidian%20Vault/Cloud%20Canvas%20docs/cloud%20canvas%20use%20case.md).

---

## 1. Visual Design, Validation, Terraform Generation & Execution Plan (`FR-07` – `FR-18`)

This primary flow covers building an infrastructure diagram on the visual canvas, saving the Infrastructure Model, validating design & dependencies, generating Terraform code, running `terraform validate` and `terraform plan`, and downloading the generated bundle.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Visual Canvas (Frontend)
    participant API as Backend API
    participant Model as Infrastructure Model
    participant Val as Validation Engine
    participant Gen as Terraform Generator
    participant TF as Terraform CLI
    participant AWS as AWS Cloud Provider

    %% Visual Design & Save
    User->>UI: Drag & drop resources (VPC, Subnet, EC2, SG, RDS)
    User->>UI: Connect resources & edit properties
    User->>UI: Click "Save Design"
    UI->>API: PUT /projects/{id}/design (nodes, edges, properties)
    API->>Model: Parse & persist InfrastructureModel
    Model-->>API: Model saved (version incremented)
    API-->>UI: 200 OK (Design saved)

    %% Validation & Terraform Generation
    User->>UI: Click "Validate & Generate Terraform"
    UI->>API: POST /projects/{id}/generate
    API->>Val: validateDesign(infrastructureModel)
    Val->>Val: Check resource configs, connection rules & dependencies

    alt Validation Errors Found
        Val-->>API: ValidationResult(isValid=false, errors, warnings)
        API-->>UI: 400 Validation Errors
        UI-->>User: Highlight invalid nodes/edges & show error messages
    else Design Valid
        Val-->>API: ValidationResult(isValid=true, warnings)
        API->>Gen: generate(infrastructureModel)
        Gen->>Gen: Map nodes to templates & resolve Terraform references
        Gen-->>API: TerraformBundle (main.tf, variables.tf, outputs.tf)
        API-->>UI: 200 OK (Generated Terraform code preview)
        UI-->>User: Display Terraform code & enable Download

        %% Terraform Validate & Plan
        User->>UI: Click "Run Validate & Plan"
        UI->>API: POST /projects/{id}/terraform/plan
        API->>TF: terraform init
        TF-->>API: Initialized
        API->>TF: terraform validate
        TF-->>API: Syntax & structure valid (or errors)

        alt Syntax Valid
            API->>TF: terraform plan (using scoped AWS credentials)
            TF->>AWS: Refresh state & compute execution plan
            AWS-->>TF: Resource plan diff (+ add / ~ change / - destroy)
            TF-->>API: Plan output & summary
            API-->>UI: 200 OK (Validation & Execution Plan)
            UI-->>User: Display plan summary
        else Syntax Error
            API-->>UI: 422 Terraform Validate Failure
            UI-->>User: Show Terraform CLI error log
        end

        %% Download
        User->>UI: Click "Download Terraform Code"
        UI->>API: GET /projects/{id}/terraform/download
        API-->>UI: ZIP archive (main.tf, variables.tf, outputs.tf)
        UI-->>User: Save .zip file locally
    end
```

---

## 2. AI Diagram Generation & Checkov Security Analysis (`FR-19`, `FR-20`)

This sequence captures generating an architecture from a natural language prompt via the AI Assistant, as well as scanning generated or uploaded Terraform code using Checkov and presenting actionable security feedback.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Visual Canvas & AI Chat
    participant API as Backend API
    participant AI as AI Service
    participant Sec as Security Analyzer (Checkov)
    participant Model as Infrastructure Model

    %% FR-19: AI Diagram Generation
    rect rgb(235, 245, 255)
        Note over User,Model: AI Diagram Generation from Prompt (FR-19)
        User->>UI: Enter prompt (e.g., "Scalable 3-tier web app on AWS")
        UI->>API: POST /projects/{id}/ai/generate (promptText)
        API->>AI: generateArchitecture(promptText)
        AI-->>API: Suggested nodes, connections & properties (JSON)
        API->>Model: Validate & build InfrastructureModel
        Model-->>API: Structured model ready
        API-->>UI: 200 OK (Suggested InfrastructureModel)
        UI-->>User: Render suggested diagram on canvas for customization
    end

    %% FR-20: Security Analysis & Checkov Scanning
    rect rgb(255, 244, 235)
        Note over User,Model: Security Analysis & Checkov Scanning (FR-20)
        User->>UI: Click "Run Security Scan" (on design or uploaded .tf)
        UI->>API: POST /projects/{id}/security/scan
        API->>Sec: scanTerraformWithCheckov(terraformBundle)
        Sec->>Sec: Execute Checkov rules (SG 0.0.0.0/0, public RDS, S3 encryption)
        Sec-->>API: Checkov findings, passed/failed counts & security score
        API->>AI: explainAndRecommend(findings)
        AI-->>API: Actionable remediation recommendations
        API-->>UI: 200 OK (SecurityScanReport + AI recommendations)
        UI-->>User: Display Security Score, issues & fix suggestions
    end
```

---

## 3. Authentication, Authorization & Project Template Workflow (`FR-01` – `FR-06`)

This sequence illustrates user registration/login, role & ownership authorization (owners can edit/delete; other users can view/clone), and creating a new project from a predefined reference architecture or common template.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Web App (Frontend)
    participant Auth as Auth Service
    participant Proj as Project Service
    participant DB as Database

    %% Login & Authentication
    User->>UI: Enter credentials (email, password)
    UI->>Auth: POST /auth/login
    Auth->>DB: Fetch user record & verify password hash
    DB-->>Auth: User record (userId, role)
    Auth-->>UI: 200 OK (JWT / Session Token)

    %% Project Access & Authorization (FR-02)
    User->>UI: Open target project
    UI->>Proj: GET /projects/{projectId} (with Auth Token)
    Proj->>Auth: authorizeProjectAccess(user, project)
    Auth->>DB: Check project.ownerId vs user.userId

    alt User is Project Owner
        Auth-->>Proj: Access: FULL (View, Edit, Delete)
        Proj-->>UI: 200 OK (Project + Edit Permissions)
        UI-->>User: Open canvas in edit mode
    else Project Owned by Another User
        Auth-->>Proj: Access: READ_ONLY / CLONE
        Proj-->>UI: 200 OK (Project in Read-Only Mode)
        UI-->>User: Show "View Only" + "Clone Project" button
        User->>UI: Click "Clone Project"
        UI->>Proj: POST /projects/{projectId}/clone
        Proj->>DB: Create copy owned by current user
        DB-->>Proj: New Project ID
        Proj-->>UI: 201 Created (Cloned Project)
    end

    %% Create Project from Template (FR-05, FR-06)
    User->>UI: Click "New Project from Template"
    UI->>Proj: GET /templates
    Proj->>DB: Fetch reference architectures & common templates
    DB-->>Proj: Template list (E-commerce, Education, Web App)
    Proj-->>UI: 200 OK (Templates)
    User->>UI: Select template & enter project name
    UI->>Proj: POST /projects (templateId, name)
    Proj->>DB: Instantiate Project + base InfrastructureModel
    DB-->>Proj: Created Project
    Proj-->>UI: 201 Created
    UI-->>User: Load template diagram on Visual Canvas
```
