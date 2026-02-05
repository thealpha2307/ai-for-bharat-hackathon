# Design Document: Post-Prescription Risk Monitoring System

## Overview

The Post-Prescription Risk Monitoring System is a comprehensive AI-powered healthcare solution designed specifically for the Indian healthcare ecosystem. The system continuously monitors patients after medication prescription to detect adverse drug reactions (ADRs), drug-drug interactions, abnormal symptoms, and high-risk patterns across patient populations.

The architecture follows a microservices approach with cloud-native deployment, supporting multi-language interfaces, offline-first mobile applications, and seamless integration with existing Indian healthcare infrastructure including HMIS, e-Sanjeevani, and hospital management systems.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Patient Interface Layer"
        MA[Mobile App]
        WA[Web App]
        SMS[SMS Gateway]
    end
    
    subgraph "API Gateway Layer"
        AG[API Gateway]
        AUTH[Authentication Service]
        RATE[Rate Limiter]
    end
    
    subgraph "Core Services Layer"
        ADR[ADR Detection Service]
        INT[Interaction Analysis Service]
        SYM[Symptom Tracking Service]
        ALERT[Alert Management Service]
        ML[ML Model Service]
        LANG[Language Processing Service]
    end
    
    subgraph "Integration Layer"
        HMIS[HMIS Connector]
        ESAN[e-Sanjeevani Connector]
        HMS[Hospital Management Connector]
        PHARM[Pharmacy System Connector]
    end
    
    subgraph "Data Layer"
        PRIM[Primary Database]
        CACHE[Redis Cache]
        ML_STORE[ML Model Store]
        AUDIT[Audit Database]
    end
    
    subgraph "External Systems"
        GOV[Government Healthcare Systems]
        EMERG[Emergency Services]
        REG[Regulatory Systems]
    end
    
    MA --> AG
    WA --> AG
    SMS --> AG
    
    AG --> AUTH
    AG --> RATE
    AG --> ADR
    AG --> INT
    AG --> SYM
    AG --> ALERT
    
    ADR --> ML
    INT --> ML
    SYM --> LANG
    ALERT --> SMS
    
    ADR --> PRIM
    INT --> PRIM
    SYM --> PRIM
    ALERT --> AUDIT
    
    HMIS --> PRIM
    ESAN --> PRIM
    HMS --> PRIM
    PHARM --> PRIM
    
    ALERT --> EMERG
    ALERT --> REG
```

### Deployment Architecture

The system supports multiple deployment models:
- **Cloud-Native**: Full deployment on AWS/Azure/GCP with auto-scaling
- **Hybrid**: Core services in cloud with on-premise integration adapters
- **On-Premise**: Complete deployment within hospital infrastructure
- **Edge Computing**: Distributed deployment for rural healthcare centers

## Components and Interfaces

### 1. Mobile Application (Patient Interface)

**Technology Stack**: React Native with offline-first architecture
**Key Features**:
- Multi-language UI supporting 10 Indian languages
- Voice input for symptom reporting
- Offline data storage with sync capabilities
- Push notifications and SMS fallback
- Biometric authentication support

**Core Interfaces**:
```typescript
interface SymptomReport {
  patientId: string;
  symptoms: Symptom[];
  severity: SeverityLevel;
  timestamp: Date;
  language: SupportedLanguage;
  voiceRecording?: AudioBlob;
}

interface Symptom {
  description: string;
  localizedDescription: Map<SupportedLanguage, string>;
  severity: number; // 1-10 scale
  duration: Duration;
  triggers?: string[];
}
```

### 2. ADR Detection Service

**Technology Stack**: Python with scikit-learn, TensorFlow, and BERT for NLP
**Key Features**:
- Real-time symptom analysis against medication profiles
- Machine learning models trained on Indian population data
- Integration with global ADR databases (WHO-UMC, FDA FAERS)
- Confidence scoring and uncertainty quantification

**Core Interfaces**:
```python
class ADRDetector:
    def analyze_symptoms(self, patient_data: PatientData, 
                        symptoms: List[Symptom]) -> ADRAssessment:
        """Analyze symptoms for potential adverse drug reactions"""
        pass
    
    def update_model(self, feedback: ProviderFeedback) -> None:
        """Update ML models based on healthcare provider feedback"""
        pass
```

### 3. Drug Interaction Analysis Service

**Technology Stack**: Java Spring Boot with Neo4j graph database
**Key Features**:
- Graph-based drug interaction modeling
- Dosage and timing-aware interaction analysis
- Patient-specific risk factor consideration
- Integration with Indian generic drug databases

**Core Interfaces**:
```java
public interface InteractionAnalyzer {
    InteractionAssessment analyzeInteractions(
        List<Medication> medications, 
        PatientProfile profile
    );
    
    List<InteractionWarning> checkNewMedication(
        Medication newMed, 
        List<Medication> existingMeds
    );
}
```

### 4. Language Processing Service

**Technology Stack**: Python with spaCy, Transformers, and custom Indian language models
**Key Features**:
- Multi-language symptom understanding
- Medical terminology mapping across languages
- Voice-to-text processing for Indian accents
- Sentiment analysis for symptom severity assessment

**Core Interfaces**:
```python
class LanguageProcessor:
    def process_symptom_text(self, text: str, 
                           language: SupportedLanguage) -> ProcessedSymptom:
        """Process symptom description in any supported language"""
        pass
    
    def translate_medical_terms(self, terms: List[str], 
                              target_language: SupportedLanguage) -> Dict[str, str]:
        """Translate medical terms to target language"""
        pass
```

### 5. Alert Management Service

**Technology Stack**: Node.js with Redis for real-time processing
**Key Features**:
- Multi-channel alert delivery (push, SMS, email, voice calls)
- Priority-based alert routing
- Emergency escalation protocols
- Provider preference management

**Core Interfaces**:
```typescript
interface AlertManager {
  generateAlert(riskAssessment: RiskAssessment): Promise<Alert>;
  deliverAlert(alert: Alert, recipients: Recipient[]): Promise<DeliveryStatus>;
  escalateEmergency(criticalAlert: CriticalAlert): Promise<void>;
}
```

## Data Models

### Patient Data Model

```typescript
interface Patient {
  id: string;
  demographics: {
    age: number;
    gender: Gender;
    weight?: number;
    height?: number;
    location: GeographicLocation;
  };
  medicalHistory: {
    conditions: MedicalCondition[];
    allergies: Allergy[];
    previousADRs: ADRHistory[];
  };
  medications: {
    current: Medication[];
    history: MedicationHistory[];
  };
  preferences: {
    language: SupportedLanguage;
    communicationChannels: CommunicationChannel[];
    emergencyContacts: Contact[];
  };
}
```

### Medication Data Model

```typescript
interface Medication {
  id: string;
  name: string;
  genericName: string;
  brandNames: string[];
  dosage: Dosage;
  frequency: Frequency;
  startDate: Date;
  endDate?: Date;
  prescribedBy: HealthcareProvider;
  indication: string;
  route: AdministrationRoute;
}
```

### Risk Assessment Data Model

```typescript
interface RiskAssessment {
  id: string;
  patientId: string;
  type: RiskType; // ADR, Interaction, Symptom, Pattern
  severity: SeverityLevel;
  confidence: number; // 0-1 scale
  evidence: Evidence[];
  recommendations: Recommendation[];
  timestamp: Date;
  status: AssessmentStatus;
}
```

## Error Handling

### Error Classification

1. **System Errors**: Infrastructure failures, service unavailability
2. **Data Errors**: Invalid input, missing required fields, data corruption
3. **Integration Errors**: External system failures, API timeouts
4. **ML Model Errors**: Model prediction failures, confidence threshold violations
5. **Security Errors**: Authentication failures, authorization violations

### Error Response Strategy

```typescript
interface ErrorResponse {
  errorCode: string;
  message: string;
  localizedMessage: Map<SupportedLanguage, string>;
  severity: ErrorSeverity;
  retryable: boolean;
  supportActions: SupportAction[];
}
```

### Fallback Mechanisms

- **Offline Mode**: Mobile app continues basic functionality without internet
- **SMS Fallback**: Critical alerts delivered via SMS when push notifications fail
- **Manual Override**: Healthcare providers can override system recommendations
- **Graceful Degradation**: System continues with reduced functionality during partial failures

## Testing Strategy

The testing strategy employs a dual approach combining comprehensive unit testing with property-based testing to ensure system reliability and correctness across the diverse Indian healthcare landscape.

### Unit Testing Approach

Unit tests focus on:
- **Language Processing**: Verify correct translation and medical term mapping for each supported language
- **Integration Points**: Test connections with HMIS, e-Sanjeevani, and hospital management systems
- **Edge Cases**: Handle network failures, partial data, and system overload scenarios
- **Security**: Validate authentication, authorization, and data encryption
- **Regulatory Compliance**: Ensure CDSCO reporting formats and audit trail requirements

### Property-Based Testing Configuration

- **Testing Framework**: Hypothesis (Python), fast-check (TypeScript), QuickCheck (Java)
- **Test Iterations**: Minimum 100 iterations per property test
- **Coverage**: Each correctness property implemented as a single property-based test
- **Tagging**: Each test tagged with **Feature: post-prescription-risk-monitoring, Property {number}: {property_text}**

Property tests provide comprehensive input coverage through randomization, validating universal correctness properties across all possible system inputs and configurations.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following correctness properties ensure the system operates reliably across all scenarios and input combinations:

### Property 1: Symptom Analysis Timing
*For any* patient symptom report submitted through the mobile app, the ADR_Detector should complete analysis against prescribed medications within 5 minutes
**Validates: Requirements 1.1**

### Property 2: High-Confidence ADR Alert Delivery
*For any* adverse drug reaction detected with confidence greater than 80%, the Alert_System should notify the prescribing healthcare provider immediately
**Validates: Requirements 1.2**

### Property 3: Drug Safety Signal Detection
*For any* medication where multiple patients report similar adverse reactions, the Risk_Monitor should flag potential drug safety signals
**Validates: Requirements 1.3**

### Property 4: Indian Medication Knowledge Coverage
*For any* medication commonly prescribed in India, the ADR_Detector should maintain adverse reaction knowledge in its database
**Validates: Requirements 1.4**

### Property 5: Model Learning from Provider Feedback
*For any* ADR confirmation provided by a healthcare provider, the Risk_Monitor should update its learning models to improve future detection accuracy
**Validates: Requirements 1.5**

### Property 6: Drug Interaction Analysis Timing
*For any* patient medication list update, the Interaction_Analyzer should complete drug-drug interaction analysis within 2 minutes
**Validates: Requirements 2.1**

### Property 7: High-Risk Interaction Alert Delivery
*For any* high-risk drug interaction identified, the Alert_System should notify both the prescribing provider and patient within 15 minutes
**Validates: Requirements 2.2**

### Property 8: Comprehensive Interaction Analysis
*For any* drug interaction evaluation, the Interaction_Analyzer should consider dosage, timing, and patient-specific factors in risk assessment
**Validates: Requirements 2.3**

### Property 9: Automatic Medication Reassessment
*For any* new medication added to a patient's regimen, the Risk_Monitor should automatically reassess all existing drug combinations
**Validates: Requirements 2.4**

### Property 10: Indian Generic Drug Coverage
*For any* generic medication commonly available in Indian markets, the Interaction_Analyzer should maintain interaction data
**Validates: Requirements 2.5**

### Property 11: Symptom Processing Timing
*For any* symptom report submitted by a patient, the Symptom_Tracker should categorize and severity-score the symptoms within 1 minute
**Validates: Requirements 3.2**

### Property 12: Symptom Pattern Correlation
*For any* abnormal symptom pattern detected, the Risk_Monitor should correlate it with medication history and generate appropriate risk assessments
**Validates: Requirements 3.3**

### Property 13: Multi-Language Voice Input Processing
*For any* voice input for symptom reporting in supported languages, the Mobile_App should accurately process and convert to structured symptom data
**Validates: Requirements 3.4**

### Property 14: Critical Symptom Emergency Escalation
*For any* critical symptoms reported, the Alert_System should immediately escalate to emergency protocols
**Validates: Requirements 3.5**

### Property 15: Population Risk Pattern Analysis
*For any* weekly analysis cycle, the Risk_Monitor should analyze patient data across populations to identify emerging risk patterns
**Validates: Requirements 4.1**

### Property 16: Demographic Risk Pattern Alerting
*For any* high-risk patterns identified in specific demographics or geographic regions, the Alert_System should notify relevant healthcare authorities
**Validates: Requirements 4.2**

### Property 17: Adherence-Outcome Correlation
*For any* medication adherence pattern tracked, the Risk_Monitor should correlate it with adverse outcomes to identify relationships
**Validates: Requirements 4.3**

### Property 18: Adaptive Risk Threshold Adjustment
*For any* seasonal or epidemic-related medication risks that emerge, the Risk_Monitor should adjust risk thresholds accordingly
**Validates: Requirements 4.4**

### Property 19: Regulatory Safety Report Generation
*For any* population-level analysis period, the Risk_Monitor should generate safety reports meeting regulatory compliance requirements
**Validates: Requirements 4.5**

### Property 20: Language Preference Persistence
*For any* language preference selected by a patient, the Mobile_App should persist this setting across all sessions
**Validates: Requirements 5.2**

### Property 21: Multi-Language Symptom Processing
*For any* symptom description submitted in supported languages, the Risk_Monitor should process it and map to standardized medical terminology
**Validates: Requirements 5.3**

### Property 22: Localized Alert Delivery
*For any* alert generated for a patient, the Alert_System should deliver notifications in the patient's preferred language
**Validates: Requirements 5.4**

### Property 23: Medical Term Audio Pronunciation
*For any* medical term in regional languages, the Mobile_App should provide accurate audio pronunciation guides
**Validates: Requirements 5.5**

### Property 24: HMIS Data Synchronization
*For any* patient data changes in HMIS, the Risk_Monitor should synchronize the data correctly
**Validates: Requirements 6.1**

### Property 25: Telemedicine Prescription Import
*For any* prescription data available from e-Sanjeevani or telemedicine platforms, the Risk_Monitor should automatically import medication information
**Validates: Requirements 6.2**

### Property 26: Healthcare Standards Data Export
*For any* data export request, the Risk_Monitor should export data in formats compatible with Indian healthcare standards and regulations
**Validates: Requirements 6.4**

### Property 27: Pharmacy System Integration
*For any* pharmacy system integration available, the Risk_Monitor should automatically track medication dispensing and adherence
**Validates: Requirements 6.5**

### Property 28: Offline Functionality and Sync
*For any* intermittent internet connectivity scenario, the Mobile_App should function offline and sync data when connection is restored
**Validates: Requirements 7.1**

### Property 29: Data Usage Efficiency
*For any* typical usage pattern over a month, the Mobile_App should consume less than 10MB of data
**Validates: Requirements 7.2**

### Property 30: Offline Storage and Sync
*For any* symptom reports created offline, the Mobile_App should store them locally and sync when connectivity is restored
**Validates: Requirements 7.3**

### Property 31: SMS Alert Fallback
*For any* alert when internet connectivity is unavailable, the Mobile_App should deliver alerts via SMS as fallback
**Validates: Requirements 7.5**

### Property 32: Encryption Compliance
*For any* patient data stored or transmitted, the Risk_Monitor should use encryption meeting Indian government security standards
**Validates: Requirements 8.2**

### Property 33: Role-Based Access Control
*For any* healthcare provider access request, the Risk_Monitor should ensure providers can only access their own patients' data
**Validates: Requirements 8.3**

### Property 34: Data De-identification
*For any* data shared for research or population health analysis, the Risk_Monitor should ensure complete de-identification
**Validates: Requirements 8.4**

### Property 35: Audit Trail Maintenance
*For any* data access or modification, the Risk_Monitor should maintain comprehensive audit logs for regulatory compliance
**Validates: Requirements 8.5**

### Property 36: Indian Healthcare Data Training
*For any* AI model training, the Risk_Monitor should use anonymized data from Indian healthcare institutions
**Validates: Requirements 9.1**

### Property 37: Model Performance Validation
*For any* AI model update, the Risk_Monitor should validate performance against Indian population health patterns
**Validates: Requirements 9.2**

### Property 38: Model Accuracy Thresholds
*For any* system operation, the Risk_Monitor should maintain minimum 85% accuracy in ADR detection and 90% accuracy in drug interaction identification
**Validates: Requirements 9.3**

### Property 39: Continuous Model Learning
*For any* healthcare provider feedback received, the Risk_Monitor should continuously learn to improve model performance
**Validates: Requirements 9.4**

### Property 40: Model Performance Monitoring
*For any* model performance degradation below acceptable thresholds, the Risk_Monitor should alert administrators and revert to previous stable versions
**Validates: Requirements 9.5**

### Property 41: Open API Integration
*For any* locally developed healthcare application, the Risk_Monitor should provide functional open APIs for integration
**Validates: Requirements 10.4**

### Property 42: CDSCO Report Generation
*For any* adverse event detected, the Risk_Monitor should generate reports in formats required by CDSCO
**Validates: Requirements 11.1**

### Property 43: Automatic Regulatory Reporting
*For any* serious adverse event detected, the Risk_Monitor should automatically initiate regulatory reporting workflows within 24 hours
**Validates: Requirements 11.2**

### Property 44: Data Retention Compliance
*For any* patient data stored, the Risk_Monitor should maintain data retention policies compliant with Indian healthcare record-keeping requirements
**Validates: Requirements 11.3**

### Property 45: Clinical Decision Audit Trails
*For any* clinical decision or risk assessment made, the Risk_Monitor should support comprehensive audit trails
**Validates: Requirements 11.4**

### Property 46: Regulatory Documentation Provision
*For any* regulatory authority request, the Risk_Monitor should provide comprehensive system documentation and validation reports
**Validates: Requirements 11.5**

### Property 47: Emergency Access Timing
*For any* emergency access request, the Risk_Monitor should provide critical patient information within 30 seconds
**Validates: Requirements 12.1**

### Property 48: Emergency System Integration
*For any* emergency situation, the Risk_Monitor should automatically share relevant medication and allergy information with emergency response systems
**Validates: Requirements 12.2**

### Property 49: Life-Threatening Reaction Emergency Notification
*For any* life-threatening drug reaction detected, the Alert_System should immediately notify emergency services with patient location
**Validates: Requirements 12.3**

### Property 50: Emergency Contact Notification
*For any* critical alert generated, the Risk_Monitor should automatically notify emergency contacts and family members
**Validates: Requirements 12.4**

### Property 51: Emergency Contraindication Warnings
*For any* proposed treatment by emergency healthcare providers, the Risk_Monitor should provide appropriate contraindication warnings
**Validates: Requirements 12.5**
## Error Handling

### Error Classification and Response Strategy

The system implements comprehensive error handling across all components with specific strategies for the Indian healthcare context:

#### 1. Network and Connectivity Errors
- **Offline Mode**: Mobile app continues core functionality without internet
- **SMS Fallback**: Critical alerts delivered via SMS when data connectivity fails
- **Retry Logic**: Exponential backoff for transient network failures
- **Data Sync**: Automatic synchronization when connectivity is restored

#### 2. Integration Errors
- **HMIS Integration Failures**: Graceful degradation with manual data entry options
- **e-Sanjeevani Connectivity Issues**: Cached prescription data with periodic sync attempts
- **Pharmacy System Outages**: Manual medication tracking with automated reconciliation

#### 3. AI/ML Model Errors
- **Low Confidence Predictions**: Human review workflows for uncertain assessments
- **Model Unavailability**: Fallback to rule-based systems for critical functions
- **Performance Degradation**: Automatic rollback to previous stable model versions
- **Training Data Issues**: Data quality validation and anomaly detection

#### 4. Language Processing Errors
- **Translation Failures**: Fallback to English with provider notification
- **Voice Recognition Issues**: Text input alternatives with audio playback verification
- **Regional Dialect Variations**: Confidence scoring with human verification for low-confidence interpretations

#### 5. Security and Privacy Errors
- **Authentication Failures**: Multi-factor authentication with SMS backup
- **Authorization Violations**: Comprehensive audit logging with immediate administrator alerts
- **Data Breach Detection**: Automatic system lockdown with regulatory notification protocols
- **Encryption Failures**: System shutdown with secure data recovery procedures

#### 6. Regulatory Compliance Errors
- **Report Generation Failures**: Manual report creation workflows with automated validation
- **Audit Trail Corruption**: Redundant logging systems with integrity verification
- **Data Retention Violations**: Automated data lifecycle management with compliance monitoring

### Emergency Error Handling

For life-threatening situations, the system implements fail-safe mechanisms:
- **Emergency Override**: Healthcare providers can bypass system restrictions in critical situations
- **Manual Alert Escalation**: Direct communication channels when automated systems fail
- **Backup Communication**: Multiple notification channels (SMS, voice calls, email) for critical alerts
- **System Status Monitoring**: Real-time health checks with automatic failover capabilities

## Testing Strategy

The testing strategy employs a comprehensive dual approach combining targeted unit testing with extensive property-based testing to ensure system reliability across the diverse Indian healthcare landscape.

### Unit Testing Approach

Unit tests focus on specific scenarios and edge cases critical to the Indian healthcare context:

**Language and Localization Testing**:
- Verify correct translation and medical term mapping for each of the 10 supported languages
- Test voice recognition accuracy for Indian accents and regional dialects
- Validate UI rendering for different script systems (Devanagari, Tamil, Telugu, etc.)

**Integration Point Testing**:
- Test connections with HMIS, e-Sanjeevani, and hospital management systems
- Verify data format compatibility with Indian healthcare standards
- Test authentication and authorization with existing healthcare system credentials

**Edge Case and Error Condition Testing**:
- Handle network failures and intermittent connectivity scenarios
- Test system behavior during high load periods (epidemic situations)
- Validate graceful degradation when external systems are unavailable
- Test emergency override scenarios and manual escalation procedures

**Security and Compliance Testing**:
- Validate encryption implementation meets Indian government standards
- Test role-based access controls and data segregation
- Verify audit trail completeness and integrity
- Test data de-identification for research and population health analysis

**Mobile and Offline Testing**:
- Test offline functionality across different Android versions (7.0+)
- Verify data synchronization accuracy after connectivity restoration
- Test SMS fallback delivery and emergency notification systems
- Validate data usage efficiency under various network conditions

### Property-Based Testing Configuration

**Testing Framework Selection**:
- **Python Services**: Hypothesis for AI/ML components and data processing
- **TypeScript/Node.js Services**: fast-check for API and real-time processing
- **Java Services**: QuickCheck for drug interaction analysis and graph processing
- **Mobile App**: Detox with custom property generators for React Native

**Test Configuration**:
- **Minimum Iterations**: 100 iterations per property test to ensure comprehensive coverage
- **Custom Generators**: Indian-specific data generators for medications, languages, and healthcare scenarios
- **Shrinking Strategy**: Minimal failing examples for efficient debugging
- **Parallel Execution**: Distributed testing across multiple environments

**Property Test Implementation**:
Each correctness property is implemented as a single property-based test with the following tagging format:
```
**Feature: post-prescription-risk-monitoring, Property {number}: {property_text}**
```

**Coverage Strategy**:
- **Input Space Coverage**: Generate representative samples of Indian healthcare data
- **Boundary Testing**: Test system limits for patient populations, medication combinations, and alert volumes
- **Temporal Testing**: Verify system behavior across different time periods and seasonal variations
- **Multi-language Testing**: Generate test cases across all supported languages and dialects

### Integration Testing Strategy

**End-to-End Workflow Testing**:
- Complete patient journey from symptom reporting to risk assessment
- Healthcare provider workflow from alert receipt to clinical decision
- Emergency escalation procedures from detection to response
- Regulatory reporting workflows from event detection to authority notification

**Performance Testing**:
- Load testing for population-scale analysis (millions of patients)
- Stress testing for epidemic scenarios with high alert volumes
- Latency testing for real-time components (symptom analysis, interaction checking)
- Scalability testing for geographic expansion across Indian states

**Compliance Testing**:
- Regulatory requirement validation against CDSCO standards
- Privacy law compliance testing for Personal Data Protection Bill
- Healthcare data security testing for government standards
- Audit trail completeness and integrity verification

### Continuous Testing and Monitoring

**Production Monitoring**:
- Real-time model performance monitoring with automatic alerts
- System health monitoring with predictive failure detection
- User experience monitoring across different devices and network conditions
- Compliance monitoring with automated regulatory report validation

**Feedback Loop Integration**:
- Healthcare provider feedback integration into test case generation
- Patient experience data incorporation into usability testing
- Regulatory feedback integration into compliance testing
- Performance data integration into load testing scenarios

This comprehensive testing strategy ensures the system maintains high reliability, accuracy, and compliance standards while serving the diverse needs of the Indian healthcare ecosystem.