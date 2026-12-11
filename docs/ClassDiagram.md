# CloudCanvas – Class Diagram

This class diagram models the core domain entities, visual infrastructure modeling graph, validation engine, Terraform generation/CLI execution layer, AI assistant, and Checkov-based security analysis defined in [CloudCanvas-SRS -v1.md](file:///c:/Users/star/Documents/Obsidian%20Vault/Cloud%20Canvas%20docs/CloudCanvas-SRS%20-v1.md) and [cloud canvas use case.md](file:///c:/Users/star/Documents/Obsidian%20Vault/Cloud%20Canvas%20docs/cloud%20canvas%20use%20case.md).

## Domain & System Class Diagram

```mermaid
classDiagram
    direction TB

    %% ========================
    %% Enumerations
    %% ========================
    class UserRole {
        <<enumeration>>
        END_USER
        ADMIN
    }

    class ResourceCategory {
        <<enumeration>>
        NETWORKING
        COMPUTE
        DATABASE
        STORAGE
        SECURITY
    }

    class RelationshipType {
        <<enumeration>>
        CONTAINS
        DEPENDS_ON
        ATTACHED_TO
        ROUTES_TO
    }

    class IssueSeverity {
        <<enumeration>>
        ERROR
        WARNING
        INFO
    }

    class SecuritySeverity {
        <<enumeration>>
        CRITICAL
        HIGH
        MEDIUM
        LOW
    }

    %% ========================
    %% User, Auth & Projects
    %% ========================
    class User {
        +UUID userId
        +String username
        +String email
        +String passwordHash
        +UserRole role
        +DateTime createdAt
        +Boolean isActive
        +register(username, email, password) Boolean
        +login(email, password) String
        +deleteAccount() Boolean
    }

    class AuthService {
        +registerUser(dto) User
        +authenticate(email, password) AuthToken
        +authorizeProjectAccess(user, project, action) Boolean
        +deleteAccount(userId) Boolean
    }

    class Project {
        +UUID projectId
        +UUID ownerId
        +String name
        +String description
        +Boolean isPublic
        +DateTime createdAt
        +DateTime updatedAt
        +create() void
        +update(name, description) void
        +delete() void
        +clone(newOwnerId) Project
        +saveDesign(model) void
        +loadDesign() InfrastructureModel
    }

    class ProjectTemplate {
        +UUID templateId
        +String name
        +String category
        +String architectureType
        +String description
        +String baseModelJson
        +instantiateProject(ownerId, projectName) Project
    }

    %% ========================
    %% Visual Designer & Model
    %% ========================
    class ResourceCatalogItem {
        +UUID catalogId
        +String resourceType
        +ResourceCategory category
        +String displayName
        +String iconUrl
        +Map~String, Any~ defaultProperties
        +String schemaDefinition
        +search(query, category) List~ResourceCatalogItem~
    }

    class InfrastructureModel {
        +UUID modelId
        +UUID projectId
        +Int version
        +String diagramJson
        +DateTime updatedAt
        +addNode(node) void
        +removeNode(nodeId) void
        +connectResources(sourceId, targetId, type) ResourceConnection
        +toDependencyGraph() List~ResourceNode~
        +serialize() String
        +deserialize(json) void
    }

    class ResourceNode {
        <<abstract>>
        +UUID nodeId
        +UUID modelId
        +String resourceType
        +String name
        +Float positionX
        +Float positionY
        +Map~String, Any~ properties
        +updateProperties(props) void
        +validateConfig()* List~ValidationIssue~
    }

    class VpcResource {
        +String cidrBlock
        +Boolean enableDnsHostnames
        +Boolean enableDnsSupport
        +validateConfig() List~ValidationIssue~
    }

    class SubnetResource {
        +String cidrBlock
        +String availabilityZone
        +Boolean mapPublicIpOnLaunch
        +validateConfig() List~ValidationIssue~
    }

    class Ec2Resource {
        +String instanceType
        +String amiId
        +String keyName
        +validateConfig() List~ValidationIssue~
    }

    class SecurityGroupResource {
        +String description
        +List~String~ ingressRules
        +List~String~ egressRules
        +validateConfig() List~ValidationIssue~
    }

    class RdsResource {
        +String engine
        +String instanceClass
        +Int allocatedStorage
        +Boolean publiclyAccessible
        +Boolean storageEncrypted
        +validateConfig() List~ValidationIssue~
    }

    class S3Resource {
        +String bucketName
        +Boolean encryptionEnabled
        +Boolean versioningEnabled
        +Boolean blockPublicAccess
        +validateConfig() List~ValidationIssue~
    }

    class ResourceConnection {
        +UUID connectionId
        +UUID modelId
        +UUID sourceNodeId
        +UUID targetNodeId
        +RelationshipType relationshipType
        +validateConnection() Boolean
        +resolveTerraformRef() String
    }

    %% ========================
    %% Validation Engine
    %% ========================
    class ValidationEngine {
        +validateDesign(model) ValidationResult
        +validateConnections(model) List~ValidationIssue~
        +validateDependencies(model) List~ValidationIssue~
    }

    class ValidationResult {
        +UUID resultId
        +Boolean isValid
        +DateTime validatedAt
        +List~ValidationIssue~ issues
        +hasErrors() Boolean
    }

    class ValidationIssue {
        +UUID issueId
        +UUID nodeId
        +IssueSeverity severity
        +String code
        +String message
    }

    %% ========================
    %% Terraform Generator & CLI
    %% ========================
    class TerraformTemplate {
        +UUID templateId
        +String resourceType
        +String hclTemplate
        +String variablesSchema
        +String outputsSchema
        +render(properties, references) String
    }

    class TerraformGenerator {
        +generate(model) TerraformBundle
        +mapResources(nodes) List~String~
        +resolveReferences(connections) Map~String, String~
        +generateVariables(model) String
        +generateOutputs(model) String
    }

    class TerraformBundle {
        +UUID bundleId
        +UUID projectId
        +String mainTf
        +String variablesTf
        +String outputsTf
        +DateTime generatedAt
        +exportZip() Byte[]
    }

    class TerraformRunner {
        +runInit(bundle) ExecutionResult
        +runValidate(bundle) ExecutionResult
        +runPlan(bundle, awsCredentials) ExecutionResult
    }

    class ExecutionResult {
        +UUID executionId
        +String command
        +Boolean success
        +Int exitCode
        +String outputLog
        +String planSummary
        +DateTime executedAt
    }

    %% ========================
    %% AI Assistant & Security
    %% ========================
    class AIService {
        +generateDiagramFromPrompt(promptText) InfrastructureModel
        +recommendImprovements(model) List~String~
        +explainFindings(report) String
    }

    class AIPromptSession {
        +UUID sessionId
        +UUID userId
        +UUID projectId
        +String promptText
        +String suggestedModelJson
        +DateTime createdAt
    }

    class SecurityAnalyzer {
        +scanDesign(model) SecurityScanReport
        +scanWithCheckov(bundle) SecurityScanReport
        +calculateScore(findings) Int
    }

    class SecurityScanReport {
        +UUID reportId
        +UUID projectId
        +Int securityScore
        +Int passedChecks
        +Int failedChecks
        +DateTime scannedAt
        +List~SecurityFinding~ findings
    }

    class SecurityFinding {
        +UUID findingId
        +String checkovCheckId
        +String resourceName
        +SecuritySeverity severity
        +String description
        +String remediation
    }

    %% ========================
    %% Relationships
    %% ========================
    User "1" --> "0..*" Project : owns / views / clones
    User --> UserRole : has
    AuthService ..> User : authenticates
    AuthService ..> Project : authorizes

    Project "0..*" --> "0..1" ProjectTemplate : created from
    Project "1" *-- "1" InfrastructureModel : contains
    Project "1" *-- "0..*" TerraformBundle : generates
    Project "1" *-- "0..*" SecurityScanReport : has
    Project "1" *-- "0..*" AIPromptSession : logs

    InfrastructureModel "1" *-- "0..*" ResourceNode : contains
    InfrastructureModel "1" *-- "0..*" ResourceConnection : connects
    ResourceNode ..> ResourceCatalogItem : instantiated from
    ResourceCatalogItem --> ResourceCategory : belongs to
    ResourceConnection --> RelationshipType : typed as

    ResourceNode <|-- VpcResource
    ResourceNode <|-- SubnetResource
    ResourceNode <|-- Ec2Resource
    ResourceNode <|-- SecurityGroupResource
    ResourceNode <|-- RdsResource
    ResourceNode <|-- S3Resource

    ValidationEngine ..> InfrastructureModel : validates
    ValidationEngine --> ValidationResult : produces
    ValidationResult "1" *-- "0..*" ValidationIssue : contains
    ValidationIssue --> IssueSeverity : severity

    TerraformGenerator ..> InfrastructureModel : reads
    TerraformGenerator "1" o-- "1..*" TerraformTemplate : uses
    TerraformGenerator --> TerraformBundle : produces

    TerraformRunner ..> TerraformBundle : executes CLI on
    TerraformRunner --> ExecutionResult : produces

    AIService ..> InfrastructureModel : generates / analyzes
    AIService "1" --> "0..*" AIPromptSession : records
    AIService ..> SecurityScanReport : explains

    SecurityAnalyzer ..> InfrastructureModel : inspects
    SecurityAnalyzer ..> TerraformBundle : runs Checkov on
    SecurityAnalyzer --> SecurityScanReport : produces
    SecurityScanReport "1" *-- "0..*" SecurityFinding : details
    SecurityFinding --> SecuritySeverity : severity
```

## Class Responsibilities Summary

| Layer | Key Classes | SRS Mapping |
|---|---|---|
| **Identity & Access** | `User`, `AuthService`, `UserRole` | `FR-01`, `FR-02`, `FR-03`, `NFR-01` |
| **Projects & Templates** | `Project`, `ProjectTemplate` | `FR-04`, `FR-05`, `FR-06`, `FR-13` |
| **Visual Modeling** | `ResourceCatalogItem`, `InfrastructureModel`, `ResourceNode`, AWS Resource subclasses, `ResourceConnection` | `FR-07` – `FR-12` |
| **Validation** | `ValidationEngine`, `ValidationResult`, `ValidationIssue` | `FR-14`, `NFR-04` |
| **Terraform Generation & Execution** | `TerraformTemplate`, `TerraformGenerator`, `TerraformBundle`, `TerraformRunner`, `ExecutionResult` | `FR-15` – `FR-18`, `NFR-05` |
| **AI & Security (Checkov)** | `AIService`, `AIPromptSession`, `SecurityAnalyzer`, `SecurityScanReport`, `SecurityFinding` | `FR-19`, `FR-20`, `NFR-03` |
