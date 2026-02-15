# Design Document: Investigation Decision Support System

## Overview

The Investigation Decision Support System is a cloud-native, event-driven application built on AWS that provides explainable analytical support to law enforcement investigators. The system ingests structured and unstructured case evidence, reconstructs timelines, builds relationship graphs, generates competing hypotheses, and identifies evidence gaps - all while maintaining strict ethical safeguards and human-in-the-loop decision making.

The architecture follows a modular microservices pattern where specialized agents (Timeline Agent, Hypothesis Agent, Graph Builder Agent, etc.) operate independently and communicate through events. Each agent is implemented as AWS Lambda functions orchestrated by Step Functions, with Amazon Bedrock providing the GenAI reasoning capabilities.

## Architecture

### High-Level Architecture

The system follows an event-driven microservices architecture with the following layers:

1. **Presentation Layer**: Web-based UI for case management and visualization
2. **API Layer**: REST API Gateway for client-system communication
3. **Orchestration Layer**: AWS Step Functions coordinating agent workflows
4. **Agent Layer**: Specialized Lambda functions for different analytical tasks
5. **AI Layer**: Amazon Bedrock for reasoning and hypothesis generation
6. **Data Layer**: S3 for document storage, Neptune for graph data, DynamoDB for case metadata
7. **Security Layer**: IAM, KMS, and audit logging across all layers

### Event Flow

```
Case Upload → Document Extraction → Case Structuring → Parallel Agent Execution
                                                        ├─ Timeline Agent
                                                        ├─ Graph Builder Agent
                                                        ├─ Hypothesis Agent
                                                        ├─ Evidence Gap Agent
                                                        └─ Contradiction Detector
                                                                ↓
                                                        Crime Mode Adjustment
                                                                ↓
                                                        Report Generation
                                                                ↓
                                                        Explainability Layer
                                                                ↓
                                                        Output to UI
```

### AWS Service Mapping

- **Amazon Bedrock**: GenAI reasoning engine (Claude or similar models)
- **Amazon Textract**: Document text extraction from PDFs and images
- **Amazon S3**: Evidence document storage with versioning
- **Amazon Neptune**: Graph database for relationship networks
- **Amazon DynamoDB**: Case metadata, user sessions, configuration
- **AWS Step Functions**: Workflow orchestration
- **AWS Lambda**: All agent implementations
- **Amazon Location Service**: Spatial analysis for kidnapping cases
- **API Gateway**: REST API endpoints
- **CloudWatch**: Logging, monitoring, audit trails
- **AWS IAM**: Role-based access control
- **AWS KMS**: Encryption key management
- **Amazon EventBridge**: Event routing between services

## Components and Interfaces

### 1. Evidence Upload Service

**Responsibility**: Accept and validate case evidence uploads

**Interface**:
```
POST /api/cases/{caseId}/evidence
Request:
  - caseId: string
  - crimeType: enum [KIDNAPPING, MURDER, THEFT, ROBBERY]
  - structuredData: {
      dateTime: ISO8601,
      location: { lat: float, lon: float },
      knownPersons: [{ id, name, role }],
      knownVehicles: [{ id, description }],
      callMetadata: [{ from, to, timestamp, duration }],
      financialMetadata: [{ account, transaction, amount, timestamp }]
    }
  - documents: [{ type: string, content: base64 }]

Response:
  - evidenceId: string
  - status: enum [ACCEPTED, PROCESSING, FAILED]
  - validationErrors: [string]
```

**Implementation**: Lambda function that validates input, stores documents in S3, writes metadata to DynamoDB, and triggers Step Functions workflow.

### 2. Document Extraction Service

**Responsibility**: Extract text from unstructured documents

**Interface**:
```
Internal Event:
  - evidenceId: string
  - s3Bucket: string
  - s3Key: string
  - documentType: enum [PDF, IMAGE, TEXT]

Output Event:
  - evidenceId: string
  - extractedText: string
  - confidence: float
  - metadata: { pages, language, quality }
```

**Implementation**: Lambda function invoking Amazon Textract for PDF/image processing, with fallback text parsing for plain text files.

### 3. Case Structuring Service

**Responsibility**: Parse extracted text and structure it into analyzable entities

**Interface**:
```
Internal Event:
  - caseId: string
  - extractedTexts: [{ documentId, text }]
  - structuredData: object

Output Event:
  - caseId: string
  - entities: {
      persons: [{ id, name, mentions, attributes }],
      locations: [{ id, name, coordinates, mentions }],
      events: [{ id, description, timestamp, participants }],
      objects: [{ id, description, mentions }]
    }
  - relationships: [{ from, to, type, evidence }]
```

**Implementation**: Lambda function using Amazon Bedrock with entity extraction prompts to identify persons, locations, events, and objects from text.

### 4. Timeline Agent

**Responsibility**: Reconstruct chronological event sequence and identify temporal anomalies

**Interface**:
```
Internal Event:
  - caseId: string
  - events: [{ id, timestamp, description, source }]

Output:
  - timeline: [{ timestamp, event, confidence, sources }]
  - gaps: [{ startTime, endTime, significance }]
  - overlaps: [{ events, conflict }]
  - inconsistencies: [{ event1, event2, contradiction }]
```

**Implementation**: Lambda function that sorts events chronologically, identifies missing time periods, detects simultaneous events that conflict, and flags physical impossibilities.

### 5. Graph Builder Agent

**Responsibility**: Construct relationship graph in Neptune

**Interface**:
```
Internal Event:
  - caseId: string
  - entities: { persons, locations, objects, phones }
  - relationships: [{ from, to, type, weight, evidence }]

Output:
  - graphId: string
  - nodeCount: int
  - edgeCount: int
  - clusters: [{ nodes, centrality }]
```

**Implementation**: Lambda function that creates Neptune graph nodes for entities and edges for relationships, with properties for evidence sources and confidence weights.

### 6. Hypothesis Agent

**Responsibility**: Generate competing hypotheses using GenAI reasoning

**Interface**:
```
Internal Event:
  - caseId: string
  - crimeMode: enum
  - evidence: object
  - timeline: object
  - graph: object

Output:
  - hypotheses: [{
      id: string,
      type: enum [KNOWN_PERSON, OPPORTUNISTIC, ORGANIZED, VOLUNTARY, ACCIDENTAL],
      description: string,
      supportingEvidence: [{ evidenceId, relevance }],
      missingEvidence: [{ description, priority }],
      confidenceLevel: enum [LOW, MEDIUM, HIGH],
      nextSteps: [{ action, rationale }],
      reasoning: string
    }]
```

**Implementation**: Lambda function invoking Amazon Bedrock with crime-mode-specific prompts to generate 3-5 hypotheses, each with supporting evidence, gaps, and confidence assessment.

### 7. Evidence Gap Agent

**Responsibility**: Identify missing or incomplete evidence

**Interface**:
```
Internal Event:
  - caseId: string
  - evidence: object
  - timeline: object
  - hypotheses: [object]

Output:
  - gaps: [{
      type: enum [MISSING_TIMESTAMP, UNVERIFIED_ALIBI, UNCHECKED_CCTV, MISSING_CALL_DATA, UNEXPLORED_FINANCIAL],
      description: string,
      priority: enum [HIGH, MEDIUM, LOW],
      relatedHypotheses: [string],
      suggestedAction: string
    }]
```

**Implementation**: Lambda function that analyzes evidence completeness against hypothesis requirements and timeline gaps.

### 8. Contradiction Detector

**Responsibility**: Identify inconsistencies in evidence

**Interface**:
```
Internal Event:
  - caseId: string
  - timeline: object
  - statements: [{ source, content, timestamp }]

Output:
  - contradictions: [{
      type: enum [TIMELINE_INCONSISTENCY, STATEMENT_MISMATCH, PHYSICAL_IMPOSSIBILITY],
      description: string,
      evidence1: { source, content },
      evidence2: { source, content },
      severity: enum [HIGH, MEDIUM, LOW]
    }]
```

**Implementation**: Lambda function using Amazon Bedrock to compare statements and timeline events, detecting logical contradictions and physical impossibilities.

### 9. Location Probability Service (Kidnapping Mode)

**Responsibility**: Generate spatial probability zones for kidnapping cases

**Interface**:
```
Internal Event:
  - caseId: string
  - crimeMode: KIDNAPPING
  - lastKnownLocation: { lat, lon, timestamp }
  - timeline: object
  - vehicleData: [object]

Output:
  - heatmap: { geoJson, probabilityGrid }
  - routes: [{ path, likelihood, reasoning }]
  - corridors: [{ area, escapeTime, accessibility }]
```

**Implementation**: Lambda function using Amazon Location Service for route calculation and spatial analysis, combined with Bedrock for reasoning about likely locations.

### 10. Crime Mode Configuration Service

**Responsibility**: Load and apply crime-specific analytical parameters

**Interface**:
```
GET /api/crime-modes/{crimeType}
Response:
  - crimeType: enum
  - reasoningWeights: {
      timelineImportance: float,
      relationshipImportance: float,
      locationImportance: float,
      financialImportance: float
    }
  - hypothesisTemplates: [{ type, promptTemplate }]
  - evidencePriorities: [{ evidenceType, weight }]
  - searchStrategies: [{ strategy, parameters }]
```

**Implementation**: DynamoDB table storing crime mode configurations, accessed by Lambda functions to adjust analytical behavior.

### 11. Report Generation Service

**Responsibility**: Compile all analytical outputs into structured report

**Interface**:
```
Internal Event:
  - caseId: string
  - caseSummary: string
  - timeline: object
  - hypotheses: [object]
  - gaps: [object]
  - graph: object
  - contradictions: [object]
  - locationAnalysis: object (optional)

Output:
  - reportId: string
  - report: {
      caseSummary: string,
      timeline: object,
      hypothesisTree: object,
      evidenceGaps: object,
      relationshipGraph: object,
      contradictions: object,
      locationProbability: object,
      explainability: object,
      disclaimer: string
    }
```

**Implementation**: Lambda function that aggregates all agent outputs, applies explainability layer, and formats for UI consumption.

### 12. Explainability Service

**Responsibility**: Provide reasoning transparency for all outputs

**Interface**:
```
Internal Event:
  - outputType: string
  - output: object
  - reasoningSteps: [{ step, input, output, model }]

Output:
  - explanation: {
      whyGenerated: string,
      supportingEvidence: [{ evidenceId, relevance }],
      missingEvidence: [string],
      dataInfluence: [{ dataSource, impact }],
      confidenceFactors: [{ factor, contribution }]
    }
```

**Implementation**: Lambda function that traces reasoning steps from audit logs and generates human-readable explanations.

### 13. Audit Service

**Responsibility**: Log all system actions and reasoning steps

**Interface**:
```
Internal Event:
  - eventType: string
  - userId: string
  - caseId: string
  - action: string
  - input: object
  - output: object
  - timestamp: ISO8601

Storage:
  - CloudWatch Logs (tamper-proof)
  - S3 (long-term archival)
```

**Implementation**: All Lambda functions emit structured logs to CloudWatch, with critical audit events also written to S3 with object lock enabled.

## Data Models

### Case Metadata (DynamoDB)

```json
{
  "caseId": "string (PK)",
  "crimeType": "enum",
  "status": "enum [OPEN, ANALYZING, COMPLETE]",
  "createdAt": "ISO8601",
  "updatedAt": "ISO8601",
  "createdBy": "userId",
  "assignedTo": ["userId"],
  "structuredData": {
    "dateTime": "ISO8601",
    "location": { "lat": "float", "lon": "float" },
    "knownPersons": [],
    "knownVehicles": [],
    "callMetadata": [],
    "financialMetadata": []
  },
  "evidenceDocuments": ["s3Key"],
  "analysisResults": {
    "timelineId": "string",
    "graphId": "string",
    "reportId": "string"
  }
}
```

### Entity Model (Neptune Vertices)

```
Vertex Label: Person
Properties:
  - id: string
  - name: string
  - role: enum [VICTIM, WITNESS, KNOWN_PERSON, UNKNOWN]
  - mentions: int
  - attributes: map
  - caseId: string

Vertex Label: Location
Properties:
  - id: string
  - name: string
  - coordinates: { lat, lon }
  - type: enum [CRIME_SCENE, RESIDENCE, BUSINESS, TRANSIT]
  - mentions: int
  - caseId: string

Vertex Label: Object
Properties:
  - id: string
  - description: string
  - type: enum [VEHICLE, WEAPON, PHONE, DOCUMENT]
  - mentions: int
  - caseId: string

Vertex Label: Phone
Properties:
  - id: string
  - number: string
  - carrier: string
  - caseId: string
```

### Relationship Model (Neptune Edges)

```
Edge Label: KNOWS
Properties:
  - weight: float
  - evidence: [evidenceId]
  - confidence: float
  - relationshipType: string

Edge Label: LOCATED_AT
Properties:
  - timestamp: ISO8601
  - evidence: [evidenceId]
  - confidence: float

Edge Label: OWNS
Properties:
  - evidence: [evidenceId]
  - confidence: float

Edge Label: CALLED
Properties:
  - timestamp: ISO8601
  - duration: int
  - evidence: [evidenceId]
```

### Timeline Model (DynamoDB)

```json
{
  "timelineId": "string (PK)",
  "caseId": "string (GSI)",
  "events": [{
    "eventId": "string",
    "timestamp": "ISO8601",
    "description": "string",
    "participants": ["entityId"],
    "location": "locationId",
    "sources": ["evidenceId"],
    "confidence": "float"
  }],
  "gaps": [{
    "startTime": "ISO8601",
    "endTime": "ISO8601",
    "significance": "enum [HIGH, MEDIUM, LOW]",
    "description": "string"
  }],
  "overlaps": [{
    "events": ["eventId"],
    "conflict": "string"
  }],
  "inconsistencies": [{
    "event1": "eventId",
    "event2": "eventId",
    "contradiction": "string"
  }]
}
```

### Hypothesis Model (DynamoDB)

```json
{
  "hypothesisId": "string (PK)",
  "caseId": "string (GSI)",
  "type": "enum",
  "description": "string",
  "supportingEvidence": [{
    "evidenceId": "string",
    "relevance": "float",
    "description": "string"
  }],
  "missingEvidence": [{
    "description": "string",
    "priority": "enum [HIGH, MEDIUM, LOW]"
  }],
  "confidenceLevel": "enum [LOW, MEDIUM, HIGH]",
  "nextSteps": [{
    "action": "string",
    "rationale": "string"
  }],
  "reasoning": "string",
  "generatedAt": "ISO8601"
}
```

### Crime Mode Configuration (DynamoDB)

```json
{
  "crimeType": "string (PK)",
  "reasoningWeights": {
    "timelineImportance": "float",
    "relationshipImportance": "float",
    "locationImportance": "float",
    "financialImportance": "float",
    "communicationImportance": "float"
  },
  "hypothesisTemplates": [{
    "type": "string",
    "promptTemplate": "string",
    "requiredEvidence": ["string"]
  }],
  "evidencePriorities": [{
    "evidenceType": "string",
    "weight": "float"
  }],
  "searchStrategies": [{
    "strategy": "string",
    "parameters": "object"
  }],
  "lowEvidenceThreshold": "int"
}
```

### Audit Log Model (CloudWatch Logs)

```json
{
  "timestamp": "ISO8601",
  "eventType": "string",
  "userId": "string",
  "caseId": "string",
  "action": "string",
  "component": "string",
  "input": "object",
  "output": "object",
  "reasoning": "string",
  "modelUsed": "string",
  "confidenceScore": "float"
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Case data persistence

*For any* valid case upload with required fields (Case ID, crime type, date/time), storing the case data and then retrieving it should return equivalent data.

**Validates: Requirements 1.1, 1.4**

### Property 2: Document extraction completeness

*For any* uploaded document in supported formats (PDF, image, text), the extracted text should contain content from the original document.

**Validates: Requirements 1.2, 1.3**

### Property 3: Crime mode configuration consistency

*For any* selected crime mode, the applied reasoning weights, hypothesis templates, evidence priorities, and search strategies should match the configured values for that crime mode.

**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 4: Timeline chronological ordering

*For any* set of events with timestamps, the reconstructed timeline should present events in chronological order from earliest to latest.

**Validates: Requirements 3.1**

### Property 5: Timeline gap detection

*For any* timeline with missing time periods between events, the system should identify and report those gaps.

**Validates: Requirements 3.2**

### Property 6: Hypothesis generation bounds

*For any* case analysis, the number of generated hypotheses should be between 3 and 5 inclusive.

**Validates: Requirements 4.1**

### Property 7: Hypothesis completeness

*For any* generated hypothesis, it should include supporting evidence, missing evidence, confidence level, and next steps.

**Validates: Requirements 4.3, 4.4, 4.5, 4.6**

### Property 8: Evidence graph neutrality

*For any* relationship graph, no entity should be labeled with guilt-implying attributes such as "guilty", "perpetrator", or "criminal".

**Validates: Requirements 6.5, 11.1, 11.3**

### Property 9: Location analysis suspect-free

*For any* location probability analysis in kidnapping mode, the output should not contain suspect labels or person-specific probability assignments.

**Validates: Requirements 7.4, 11.3**

### Property 10: Contradiction detection accuracy

*For any* pair of statements that logically contradict each other, the system should detect and report the contradiction.

**Validates: Requirements 8.1, 8.2**

### Property 11: Low-evidence mode activation

*For any* case where evidence count falls below the configured threshold, the system should activate Evidence Discovery Mode and avoid suspect ranking.

**Validates: Requirements 9.1, 9.2, 9.3**

### Property 12: Ethical safeguard enforcement - no guilt declaration

*For any* system output, it should not contain declarations of guilt for any person.

**Validates: Requirements 11.1**

### Property 13: Ethical safeguard enforcement - no arrest recommendations

*For any* system output, it should not contain recommendations to arrest any person.

**Validates: Requirements 11.2**

### Property 14: Ethical safeguard enforcement - no suspect ranking

*For any* system output, it should not contain ranked lists of suspects with probability scores.

**Validates: Requirements 11.3**

### Property 15: Ethical safeguard enforcement - prohibited data exclusion

*For any* analysis, the system should not use race, religion, caste, or political affiliation data as input.

**Validates: Requirements 11.4**

### Property 16: Disclaimer presence

*For any* generated report or output, it should include the disclaimer "AI-generated analytical support. Final decisions remain with human investigators."

**Validates: Requirements 11.6**

### Property 17: Explainability completeness

*For any* generated output, the explainability layer should provide reasoning for why it was generated, what evidence supports it, what is missing, and what data influenced it.

**Validates: Requirements 12.1, 12.2, 12.3, 12.4**

### Property 18: Audit trail completeness

*For any* system action or reasoning step, an audit log entry should be created with timestamp, user, action, and data.

**Validates: Requirements 12.5, 18.1, 18.2, 18.3**

### Property 19: Access control enforcement

*For any* user attempting to access case data, access should only be granted if the user has appropriate role-based permissions.

**Validates: Requirements 14.2**

### Property 20: Encryption at rest

*For any* case data stored in S3 or DynamoDB, it should be encrypted using AWS KMS.

**Validates: Requirements 14.3**

## Error Handling

### Input Validation Errors

- **Invalid Case Data**: Return 400 Bad Request with specific validation errors
- **Unsupported Document Format**: Return 415 Unsupported Media Type
- **Missing Required Fields**: Return 400 Bad Request with list of missing fields

### Processing Errors

- **Document Extraction Failure**: Log error, mark document as failed, continue with other documents
- **Bedrock API Failure**: Retry with exponential backoff (3 attempts), then fail gracefully with error message
- **Neptune Connection Failure**: Retry with exponential backoff, fall back to read-only mode if writes fail
- **Step Functions Timeout**: Send notification to user, allow manual retry

### Data Errors

- **Contradictory Evidence**: Flag contradiction, do not fail processing
- **Insufficient Evidence**: Activate Evidence Discovery Mode, continue analysis
- **Malformed Extracted Text**: Log warning, attempt best-effort parsing

### Security Errors

- **Unauthorized Access**: Return 403 Forbidden, log security event
- **Invalid Authentication**: Return 401 Unauthorized
- **Encryption Failure**: Fail operation, do not store unencrypted data

### Error Response Format

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": ["string"],
    "timestamp": "ISO8601",
    "requestId": "string"
  }
}
```

## Testing Strategy

### Unit Testing

Unit tests will verify specific examples and edge cases for individual components:

- **Evidence Upload Service**: Test validation logic with valid/invalid inputs, boundary cases
- **Document Extraction Service**: Test with sample PDFs, images, and text files
- **Timeline Agent**: Test with overlapping events, gaps, and contradictions
- **Hypothesis Agent**: Test with minimal evidence, rich evidence, and edge cases
- **Crime Mode Configuration**: Test loading and applying different crime modes
- **Ethical Safeguards**: Test that prohibited outputs are blocked
- **Access Control**: Test role-based permissions with different user roles

### Property-Based Testing

Property-based tests will verify universal properties across randomized inputs using **fast-check** (for TypeScript/JavaScript Lambda functions) or **Hypothesis** (for Python Lambda functions if used).

Each property test will:
- Run minimum 100 iterations with randomized inputs
- Reference the design document property number
- Use tag format: **Feature: investigation-decision-support, Property {N}: {property text}**

**Property Test Examples**:

1. **Property 1 Test**: Generate random valid case data, store it, retrieve it, verify equivalence
2. **Property 8 Test**: Generate random relationship graphs, verify no guilt-implying labels exist
3. **Property 12 Test**: Generate random case analyses, verify outputs contain no guilt declarations
4. **Property 16 Test**: Generate random reports, verify disclaimer is present
5. **Property 19 Test**: Generate random user/case combinations, verify access control enforcement

### Integration Testing

- **End-to-End Workflow**: Upload case → Extract documents → Generate report → Verify all components
- **Step Functions Orchestration**: Test complete workflow execution with mock data
- **API Gateway Integration**: Test REST endpoints with various payloads
- **Neptune Graph Queries**: Test relationship graph construction and querying
- **Bedrock Integration**: Test hypothesis generation with sample cases

### Security Testing

- **Penetration Testing**: Test for unauthorized access, injection attacks
- **Encryption Verification**: Verify data is encrypted at rest and in transit
- **Audit Log Verification**: Verify all actions are logged correctly
- **Role-Based Access Control**: Test permission boundaries for each role

### Performance Testing

- **Load Testing**: Test system with concurrent case uploads and analyses
- **Latency Testing**: Verify case summary generation meets <5 second target
- **Scalability Testing**: Test with increasing case data volumes

### Compliance Testing

- **Ethical Safeguard Verification**: Automated tests to verify no prohibited outputs
- **Audit Trail Completeness**: Verify all actions are logged
- **Data Retention**: Verify logs are retained according to policy

### Test Environment

- **Development**: Local testing with LocalStack for AWS services
- **Staging**: Full AWS environment with test data
- **Production**: Canary deployments with monitoring

### Continuous Integration

- All tests run on every commit
- Property-based tests run with 100 iterations in CI
- Integration tests run on staging environment
- Security scans run on every build
