# Investigation Decision Support System - Architecture Diagram

## High-Level System Architecture

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[Web UI<br/>Case Management & Visualization]
    end
    
    subgraph "API Layer"
        APIGW[API Gateway<br/>REST Endpoints]
    end
    
    subgraph "Orchestration Layer"
        SF[AWS Step Functions<br/>Workflow Orchestration]
        EB[EventBridge<br/>Event Routing]
    end
    
    subgraph "Agent Layer - Lambda Functions"
        EUS[Evidence Upload<br/>Service]
        DES[Document Extraction<br/>Service]
        CSS[Case Structuring<br/>Service]
        TA[Timeline<br/>Agent]
        GBA[Graph Builder<br/>Agent]
        HA[Hypothesis<br/>Agent]
        EGA[Evidence Gap<br/>Agent]
        CD[Contradiction<br/>Detector]
        LPS[Location Probability<br/>Service]
        RGS[Report Generation<br/>Service]
        ES[Explainability<br/>Service]
        AS[Audit<br/>Service]
    end
    
    subgraph "AI Layer"
        BEDROCK[Amazon Bedrock<br/>GenAI Reasoning]
        TEXTRACT[Amazon Textract<br/>Document Extraction]
        LOCATION[Amazon Location Service<br/>Spatial Analysis]
    end
    
    subgraph "Data Layer"
        S3[Amazon S3<br/>Evidence Storage]
        NEPTUNE[Amazon Neptune<br/>Relationship Graph]
        DDB[Amazon DynamoDB<br/>Case Metadata & Config]
    end
    
    subgraph "Security & Monitoring"
        IAM[AWS IAM<br/>Access Control]
        KMS[AWS KMS<br/>Encryption]
        CW[CloudWatch<br/>Logging & Monitoring]
    end
    
    UI --> APIGW
    APIGW --> SF
    SF --> EB
    
    EB --> EUS
    EB --> DES
    EB --> CSS
    EB --> TA
    EB --> GBA
    EB --> HA
    EB --> EGA
    EB --> CD
    EB --> LPS
    EB --> RGS
    EB --> ES
    
    EUS --> S3
    EUS --> DDB
    DES --> TEXTRACT
    DES --> S3
    CSS --> BEDROCK
    TA --> DDB
    GBA --> NEPTUNE
    HA --> BEDROCK
    HA --> DDB
    EGA --> DDB
    CD --> BEDROCK
    LPS --> LOCATION
    LPS --> BEDROCK
    RGS --> DDB
    RGS --> NEPTUNE
    ES --> CW
    
    EUS -.-> AS
    DES -.-> AS
    CSS -.-> AS
    TA -.-> AS
    GBA -.-> AS
    HA -.-> AS
    EGA -.-> AS
    CD -.-> AS
    LPS -.-> AS
    RGS -.-> AS
    
    AS --> CW
    AS --> S3
    
    IAM -.-> APIGW
    IAM -.-> EUS
    IAM -.-> DES
    IAM -.-> CSS
    KMS -.-> S3
    KMS -.-> DDB
    
    style UI fill:#e1f5ff
    style BEDROCK fill:#ff9999
    style TEXTRACT fill:#ff9999
    style LOCATION fill:#ff9999
    style S3 fill:#99ff99
    style NEPTUNE fill:#99ff99
    style DDB fill:#99ff99
    style IAM fill:#ffff99
    style KMS fill:#ffff99
    style CW fill:#ffff99
```

## Detailed Workflow Sequence

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API as API Gateway
    participant SF as Step Functions
    participant EUS as Evidence Upload
    participant S3
    participant DES as Document Extraction
    participant Textract
    participant CSS as Case Structuring
    participant Bedrock
    participant TA as Timeline Agent
    participant GBA as Graph Builder
    participant Neptune
    participant HA as Hypothesis Agent
    participant EGA as Evidence Gap Agent
    participant CD as Contradiction Detector
    participant LPS as Location Service
    participant RGS as Report Generator
    participant ES as Explainability
    participant DDB as DynamoDB
    participant Audit
    
    User->>UI: Upload Case Evidence
    UI->>API: POST /cases/{id}/evidence
    API->>SF: Trigger Workflow
    SF->>EUS: Process Upload
    EUS->>S3: Store Documents
    EUS->>DDB: Store Metadata
    EUS->>Audit: Log Action
    
    SF->>DES: Extract Documents
    DES->>S3: Retrieve Documents
    DES->>Textract: Extract Text
    Textract-->>DES: Extracted Text
    DES->>DDB: Store Extracted Text
    DES->>Audit: Log Extraction
    
    SF->>CSS: Structure Case Data
    CSS->>DDB: Retrieve Data
    CSS->>Bedrock: Extract Entities
    Bedrock-->>CSS: Entities & Relations
    CSS->>DDB: Store Structured Data
    CSS->>Audit: Log Structuring
    
    par Parallel Agent Execution
        SF->>TA: Build Timeline
        TA->>DDB: Store Timeline
        TA->>Audit: Log Timeline
        
        SF->>GBA: Build Graph
        GBA->>Neptune: Create Graph
        GBA->>Audit: Log Graph
        
        SF->>HA: Generate Hypotheses
        HA->>Bedrock: Reason About Case
        Bedrock-->>HA: Hypotheses
        HA->>DDB: Store Hypotheses
        HA->>Audit: Log Hypotheses
        
        SF->>EGA: Analyze Gaps
        EGA->>DDB: Store Gaps
        EGA->>Audit: Log Gaps
        
        SF->>CD: Detect Contradictions
        CD->>Bedrock: Analyze Statements
        Bedrock-->>CD: Contradictions
        CD->>DDB: Store Contradictions
        CD->>Audit: Log Contradictions
        
        SF->>LPS: Analyze Locations
        LPS->>Bedrock: Spatial Reasoning
        LPS->>DDB: Store Analysis
        LPS->>Audit: Log Analysis
    end
    
    SF->>RGS: Generate Report
    RGS->>DDB: Retrieve All Data
    RGS->>Neptune: Retrieve Graph
    RGS->>ES: Add Explainability
    ES->>Audit: Retrieve Reasoning
    ES-->>RGS: Explanations
    RGS->>DDB: Store Report
    RGS->>Audit: Log Report
    
    SF-->>API: Workflow Complete
    API-->>UI: Report Ready
    UI-->>User: Display Analysis
```

## Data Flow Architecture

```mermaid
flowchart LR
    subgraph Input
        SD[Structured Data]
        UD[Unstructured Docs]
    end
    
    subgraph Processing
        EXT[Text Extraction]
        STRUCT[Entity Structuring]
        ENRICH[Data Enrichment]
    end
    
    subgraph Analysis
        TL[Timeline<br/>Reconstruction]
        GR[Graph<br/>Construction]
        HYP[Hypothesis<br/>Generation]
        GAP[Gap<br/>Analysis]
        CONT[Contradiction<br/>Detection]
        LOC[Location<br/>Analysis]
    end
    
    subgraph Output
        REP[Comprehensive<br/>Report]
        EXP[Explainability<br/>Layer]
        AUD[Audit<br/>Trail]
    end
    
    SD --> STRUCT
    UD --> EXT
    EXT --> STRUCT
    STRUCT --> ENRICH
    
    ENRICH --> TL
    ENRICH --> GR
    ENRICH --> HYP
    ENRICH --> GAP
    ENRICH --> CONT
    ENRICH --> LOC
    
    TL --> REP
    GR --> REP
    HYP --> REP
    GAP --> REP
    CONT --> REP
    LOC --> REP
    
    REP --> EXP
    EXP --> AUD
    
    style SD fill:#e1f5ff
    style UD fill:#e1f5ff
    style REP fill:#99ff99
    style EXP fill:#ffff99
    style AUD fill:#ffff99
```

## Security Architecture

```mermaid
graph TB
    subgraph "External Access"
        USER[Users<br/>Investigators, Analysts]
    end
    
    subgraph "Authentication & Authorization"
        COGNITO[Amazon Cognito<br/>User Authentication]
        IAM[AWS IAM<br/>Role-Based Access]
    end
    
    subgraph "API Security"
        APIGW[API Gateway<br/>+ WAF]
        AUTHZ[Authorization Layer]
    end
    
    subgraph "Application Layer"
        LAMBDA[Lambda Functions<br/>Execution Roles]
    end
    
    subgraph "Data Security"
        KMS[AWS KMS<br/>Encryption Keys]
        S3[S3 Buckets<br/>Encrypted at Rest]
        DDB[DynamoDB<br/>Encrypted at Rest]
        NEPTUNE[Neptune<br/>Encrypted at Rest]
    end
    
    subgraph "Audit & Compliance"
        CW[CloudWatch Logs<br/>Tamper-Proof]
        TRAIL[CloudTrail<br/>API Audit]
    end
    
    USER --> COGNITO
    COGNITO --> APIGW
    APIGW --> AUTHZ
    AUTHZ --> IAM
    IAM --> LAMBDA
    
    LAMBDA --> KMS
    KMS --> S3
    KMS --> DDB
    KMS --> NEPTUNE
    
    LAMBDA -.-> CW
    APIGW -.-> TRAIL
    LAMBDA -.-> TRAIL
    
    style COGNITO fill:#ff9999
    style IAM fill:#ff9999
    style KMS fill:#ff9999
    style CW fill:#ffff99
    style TRAIL fill:#ffff99
```

## Crime Mode Configuration Flow

```mermaid
flowchart TD
    START[Case Created] --> SELECT[Select Crime Type]
    SELECT --> KIDNAP{Crime Type?}
    
    KIDNAP -->|Kidnapping| KCONFIG[Load Kidnapping Config]
    KIDNAP -->|Murder| MCONFIG[Load Murder Config]
    KIDNAP -->|Theft| TCONFIG[Load Theft Config]
    KIDNAP -->|Robbery| RCONFIG[Load Robbery Config]
    
    KCONFIG --> APPLY[Apply Configuration]
    MCONFIG --> APPLY
    TCONFIG --> APPLY
    RCONFIG --> APPLY
    
    APPLY --> WEIGHTS[Set Reasoning Weights]
    APPLY --> TEMPLATES[Load Hypothesis Templates]
    APPLY --> PRIORITIES[Set Evidence Priorities]
    APPLY --> STRATEGIES[Configure Search Strategies]
    
    WEIGHTS --> ANALYSIS[Run Analysis]
    TEMPLATES --> ANALYSIS
    PRIORITIES --> ANALYSIS
    STRATEGIES --> ANALYSIS
    
    ANALYSIS --> CHECK{Evidence<br/>Sufficient?}
    CHECK -->|Yes| NORMAL[Normal Mode]
    CHECK -->|No| DISCOVERY[Evidence Discovery Mode]
    
    NORMAL --> RESULTS[Generate Results]
    DISCOVERY --> RESULTS
    
    RESULTS --> END[Output Report]
    
    style KCONFIG fill:#ffcccc
    style MCONFIG fill:#ccffcc
    style TCONFIG fill:#ccccff
    style RCONFIG fill:#ffffcc
    style DISCOVERY fill:#ff9999
```

## Neptune Graph Schema

```mermaid
graph LR
    subgraph Entities
        P1[Person<br/>Victim]
        P2[Person<br/>Witness]
        P3[Person<br/>Known Person]
        L1[Location<br/>Crime Scene]
        L2[Location<br/>Residence]
        O1[Object<br/>Vehicle]
        O2[Object<br/>Phone]
    end
    
    P1 -.LOCATED_AT.-> L1
    P2 -.LOCATED_AT.-> L2
    P3 -.KNOWS.-> P1
    P3 -.KNOWS.-> P2
    P1 -.OWNS.-> O2
    P3 -.OWNS.-> O1
    O2 -.CALLED.-> O2
    P3 -.LOCATED_AT.-> L1
    
    style P1 fill:#ff9999
    style P2 fill:#99ff99
    style P3 fill:#9999ff
    style L1 fill:#ffff99
    style L2 fill:#ffff99
    style O1 fill:#ff99ff
    style O2 fill:#ff99ff
```

## Deployment Architecture

```mermaid
graph TB
    subgraph "AWS Region"
        subgraph "VPC"
            subgraph "Public Subnets"
                ALB[Application Load Balancer]
                NAT[NAT Gateway]
            end
            
            subgraph "Private Subnets - AZ1"
                LAMBDA1[Lambda Functions]
                NEPTUNE1[Neptune Instance]
            end
            
            subgraph "Private Subnets - AZ2"
                LAMBDA2[Lambda Functions]
                NEPTUNE2[Neptune Instance]
            end
        end
        
        subgraph "Managed Services"
            APIGW[API Gateway]
            S3[S3 Buckets]
            DDB[DynamoDB]
            BEDROCK[Bedrock]
            TEXTRACT[Textract]
            SF[Step Functions]
        end
        
        subgraph "Security Services"
            IAM[IAM]
            KMS[KMS]
            SECRETS[Secrets Manager]
        end
        
        subgraph "Monitoring"
            CW[CloudWatch]
            XRAY[X-Ray]
        end
    end
    
    INTERNET[Internet] --> ALB
    ALB --> APIGW
    APIGW --> SF
    SF --> LAMBDA1
    SF --> LAMBDA2
    
    LAMBDA1 --> S3
    LAMBDA2 --> S3
    LAMBDA1 --> DDB
    LAMBDA2 --> DDB
    LAMBDA1 --> NEPTUNE1
    LAMBDA2 --> NEPTUNE2
    LAMBDA1 --> BEDROCK
    LAMBDA2 --> BEDROCK
    
    LAMBDA1 -.-> CW
    LAMBDA2 -.-> CW
    LAMBDA1 -.-> XRAY
    LAMBDA2 -.-> XRAY
    
    style INTERNET fill:#e1f5ff
    style ALB fill:#ff9999
    style APIGW fill:#ff9999
```

## Ethical Safeguards Architecture

```mermaid
flowchart TD
    INPUT[System Input] --> VALIDATE[Input Validation]
    VALIDATE --> CHECK1{Contains<br/>Prohibited Data?}
    
    CHECK1 -->|Yes| REJECT1[Reject Input]
    CHECK1 -->|No| PROCESS[Process Analysis]
    
    PROCESS --> GENERATE[Generate Output]
    GENERATE --> CHECK2{Output Contains<br/>Guilt Declaration?}
    
    CHECK2 -->|Yes| REJECT2[Block Output]
    CHECK2 -->|No| CHECK3{Output Contains<br/>Arrest Recommendation?}
    
    CHECK3 -->|Yes| REJECT3[Block Output]
    CHECK3 -->|No| CHECK4{Output Contains<br/>Suspect Ranking?}
    
    CHECK4 -->|Yes| REJECT4[Block Output]
    CHECK4 -->|No| DISCLAIMER[Add Disclaimer]
    
    DISCLAIMER --> EXPLAIN[Add Explainability]
    EXPLAIN --> AUDIT[Log to Audit Trail]
    AUDIT --> OUTPUT[Deliver Output]
    
    REJECT1 --> LOG1[Log Violation]
    REJECT2 --> LOG2[Log Violation]
    REJECT3 --> LOG3[Log Violation]
    REJECT4 --> LOG4[Log Violation]
    
    style CHECK1 fill:#ff9999
    style CHECK2 fill:#ff9999
    style CHECK3 fill:#ff9999
    style CHECK4 fill:#ff9999
    style REJECT1 fill:#ffcccc
    style REJECT2 fill:#ffcccc
    style REJECT3 fill:#ffcccc
    style REJECT4 fill:#ffcccc
    style OUTPUT fill:#99ff99
```
