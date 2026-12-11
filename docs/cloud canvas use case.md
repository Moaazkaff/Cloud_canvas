1. Access & Project Management
```mermaid
flowchart LR
    %% Actors
    User(["User"])
    Admin(["Administrator"])

    subgraph AccessProj["CloudCanvas — Access & Project Management"]
        direction TB

        subgraph Auth["1. Registration and Login"]
            UC_RegLogin(["Register and Log In"])
            UC_Auth(["Authenticate and Authorize"])
            UC_DelAcc(["Delete Account"])
        end

        subgraph ProjMgmt["2. Project Management"]
            UC_CreateProj(["Create Project"])
            UC_ViewProj(["View Project"])
            UC_ModProj(["Modify / Update Project"])
            UC_DelProj(["Delete Project"])
            UC_ChooseTemp(["Choose Template or Architecture"])
        end
    end

    %% User Associations
    User --> UC_RegLogin
    User --> UC_DelAcc
    User --> UC_CreateProj
    User --> UC_ViewProj
    User --> UC_ModProj
    User --> UC_DelProj
    User --> UC_ChooseTemp

    %% Administrator Associations
    Admin --> UC_Auth
    Admin --> UC_ViewProj
    Admin --> UC_DelAcc

    %% Relationships
    UC_RegLogin -.->|"<<include>>"| UC_Auth
    UC_CreateProj -.->|"<<extend>>"| UC_ChooseTemp
```

2. Visual Designer and Modeling
```mermaid

flowchart LR
    %% Actors
    User(["User"])

    subgraph Designer["CloudCanvas — Visual Designer and Modeling"]
        direction TB
        UC_Search(["Search and Filter Resources"])
        UC_DragDrop(["Drag and Drop Resources"])
        UC_ModTemp(["Modify Resource / Template"])
        UC_SaveLoad(["Save and Load Design and Code"])
    end

    %% User Associations
    User --> UC_Search
    User --> UC_DragDrop
    User --> UC_ModTemp
    User --> UC_SaveLoad

    %% Relationships
    UC_DragDrop -.->|"<<extend>>"| UC_ModTemp
    UC_SaveLoad -.->|"<<include>>"| UC_DragDrop

```

3. Validation, Deployment, AI Assistant & Security
```mermaid
flowchart LR
    %% Actors
    User(["User"])
    TerraformAWS(["Terraform CLI / AWS Cloud Provider"])
    AIService(["AI Service"])

    subgraph ValAISec["CloudCanvas — Validation, Deployment, AI & Security"]
        direction TB

        subgraph ValDeploy["4. Validation and Deployment"]
            UC_ValDesign(["Validate Design"])
            UC_GenCode(["Generate Terraform Code"])
            UC_ValSyntax(["Validate Syntax (terraform validate)"])
            UC_ExecPlan(["Generate Execution Plan (terraform plan)"])
            UC_Download(["Download Generated Code"])
        end

        subgraph AISec["5. AI Assistant and Security"]
            UC_AIDiag(["Generate Diagram from Prompt"])
            UC_SecScan(["Run Security Analysis and Code Scanning"])
        end
    end

    %% User Associations
    User --> UC_ValDesign
    User --> UC_GenCode
    User --> UC_ValSyntax
    User --> UC_ExecPlan
    User --> UC_Download
    User --> UC_AIDiag
    User --> UC_SecScan

    %% Terraform CLI & AWS Cloud Provider Associations
    UC_ValSyntax --> TerraformAWS
    UC_ExecPlan --> TerraformAWS

    %% AI Service Associations
    UC_AIDiag --> AIService
    UC_SecScan --> AIService

    %% Relationships
    UC_GenCode -.->|"<<include>>"| UC_ValDesign
    UC_ExecPlan -.->|"<<include>>"| UC_ValSyntax
    UC_Download -.->|"<<include>>"| UC_GenCode
    UC_SecScan -.->|"<<extend>>"| UC_GenCode

```

