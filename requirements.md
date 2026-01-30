# Requirements Document

## Introduction

SchemeSathi is an AI-powered government scheme eligibility copilot designed to help Indian citizens discover and apply for government schemes they qualify for. The system uses a guided questionnaire approach combined with RAG (Retrieval-Augmented Generation) over a curated corpus of government schemes to provide personalized eligibility assessments, required documentation lists, and step-by-step application guidance in both Hindi and English.

## Glossary

- **SchemeSathi**: The AI-powered government scheme eligibility copilot system
- **Scheme_Corpus**: Curated collection of 10-20 government schemes with official documentation
- **Questionnaire_Engine**: Component that guides users through structured questions
- **RAG_System**: Retrieval-Augmented Generation system for scheme information retrieval
- **Eligibility_Classifier**: LLM-based component that determines user eligibility status
- **Citation_Engine**: Component that provides source references from official documents
- **User**: Indian citizen seeking information about government schemes
- **PII**: Personally Identifiable Information (not stored long-term)

## Requirements

### Requirement 1: Scheme Discovery and Questionnaire

**User Story:** As a citizen, I want to answer guided questions about my profile, so that I can discover relevant government schemes.

#### Acceptance Criteria

1. WHEN a user accesses the system, THE Questionnaire_Engine SHALL present structured questions about state, age, income, category, and occupation
2. WHEN a user provides mandatory information (state, age, income), THE System SHALL proceed with scheme matching
3. WHEN a user provides optional information (category, occupation), THE System SHALL use it to improve matching accuracy
4. THE Questionnaire_Engine SHALL support both Hindi and English languages
5. WHEN invalid input is provided, THE System SHALL validate and request correction with clear error messages

### Requirement 2: Scheme Corpus Management

**User Story:** As a system administrator, I want to maintain a curated corpus of government schemes, so that users receive accurate and up-to-date information.

#### Acceptance Criteria

1. THE Scheme_Corpus SHALL contain 10-20 carefully selected government schemes with official documentation
2. WHEN scheme information is stored, THE System SHALL preserve original source links and PDF references
3. THE System SHALL maintain scheme eligibility criteria, required documents, and application procedures
4. WHEN scheme data is updated, THE System SHALL maintain version control and source traceability
5. THE Scheme_Corpus SHALL be stored in AWS S3 for reliable access and scalability

### Requirement 3: RAG-Based Information Retrieval

**User Story:** As a user, I want the system to retrieve relevant scheme information based on my profile, so that I receive personalized recommendations.

#### Acceptance Criteria

1. WHEN user profile data is provided, THE RAG_System SHALL retrieve relevant schemes from the corpus
2. THE RAG_System SHALL use vector similarity search to match user profiles with scheme eligibility criteria
3. WHEN retrieving information, THE System SHALL prioritize official government sources over secondary sources
4. THE RAG_System SHALL maintain context relevance scores for retrieved information
5. WHEN no relevant schemes are found, THE System SHALL inform the user and suggest profile refinements

### Requirement 4: Eligibility Classification and Reasoning

**User Story:** As a user, I want to know my eligibility status for schemes with clear explanations, so that I can make informed decisions.

#### Acceptance Criteria

1. WHEN scheme information is retrieved, THE Eligibility_Classifier SHALL determine status as "Eligible", "Not Eligible", or "Possibly Eligible"
2. THE Eligibility_Classifier SHALL provide clear reasoning for each eligibility determination
3. WHEN eligibility is uncertain, THE System SHALL identify missing information required for final determination
4. THE Eligibility_Classifier SHALL use AWS Bedrock for LLM-based reasoning
5. WHEN classification is complete, THE System SHALL explain the decision in user-friendly language

### Requirement 5: Document Requirements and Application Guidance

**User Story:** As an eligible user, I want to know required documents and application steps, so that I can successfully apply for schemes.

#### Acceptance Criteria

1. WHEN a user is eligible for a scheme, THE System SHALL provide a comprehensive checklist of required documents
2. THE System SHALL present step-by-step application guidance with clear instructions
3. WHEN application procedures vary by state or category, THE System SHALL customize guidance accordingly
4. THE System SHALL provide official application links and contact information
5. THE Document_Generator SHALL format requirements in both Hindi and English

### Requirement 6: Source Citations and Trust

**User Story:** As a user, I want to see official sources for all information, so that I can trust the system's recommendations.

#### Acceptance Criteria

1. WHEN information is presented, THE Citation_Engine SHALL provide links to official government sources
2. THE System SHALL reference specific sections of official PDFs and documents
3. WHEN scheme rules are cited, THE System SHALL include page numbers and document versions
4. THE System SHALL clearly distinguish between official information and system-generated guidance
5. WHEN sources are unavailable, THE System SHALL explicitly state information limitations

### Requirement 7: Multilingual Support

**User Story:** As a Hindi-speaking user, I want to interact with the system in my preferred language, so that I can understand the information clearly.

#### Acceptance Criteria

1. THE System SHALL support both Hindi and English user interfaces
2. WHEN language is selected, THE System SHALL maintain consistency throughout the session
3. THE System SHALL translate scheme information while preserving official terminology
4. WHEN technical terms have no direct translation, THE System SHALL provide explanations in parentheses
5. THE Translation_Service SHALL use AWS Translate for consistent language processing

### Requirement 8: Web Interface and User Experience

**User Story:** As a user, I want an intuitive web interface, so that I can easily navigate and find scheme information.

#### Acceptance Criteria

1. THE Web_Interface SHALL provide a clean, responsive design suitable for mobile and desktop
2. WHEN users navigate the questionnaire, THE System SHALL show progress indicators
3. THE System SHALL display results in a structured format with clear sections for eligibility, documents, and steps
4. WHEN multiple schemes are relevant, THE System SHALL prioritize and rank them by relevance
5. THE Interface SHALL be accessible and follow web accessibility guidelines

### Requirement 9: Privacy and Data Protection

**User Story:** As a user, I want my personal information to be protected, so that my privacy is maintained.

#### Acceptance Criteria

1. THE System SHALL NOT store sensitive PII beyond the current session
2. WHEN user data is processed, THE System SHALL use it only for eligibility determination
3. THE System SHALL clear user data when the session ends
4. WHEN logging is required, THE System SHALL anonymize or pseudonymize personal information
5. THE System SHALL comply with Indian data protection regulations

### Requirement 10: System Performance and Scalability

**User Story:** As a user, I want fast responses from the system, so that I can efficiently discover schemes.

#### Acceptance Criteria

1. WHEN a user submits questionnaire data, THE System SHALL respond within 10 seconds
2. THE RAG_System SHALL retrieve relevant schemes within 5 seconds of query submission
3. THE System SHALL handle concurrent users without performance degradation
4. WHEN system load increases, THE AWS_Infrastructure SHALL scale automatically
5. THE System SHALL maintain 99% uptime during business hours

### Requirement 11: Integration with AWS Services

**User Story:** As a system administrator, I want reliable cloud infrastructure, so that the system operates efficiently and scales as needed.

#### Acceptance Criteria

1. THE System SHALL use AWS Bedrock for LLM-based eligibility reasoning
2. THE Scheme_Corpus SHALL be stored and managed in AWS S3
3. THE API_Layer SHALL be implemented using AWS Lambda and API Gateway
4. WHEN translation is needed, THE System SHALL integrate with AWS Translate
5. THE Vector_Database SHALL use AWS-compatible solutions for scheme retrieval

### Requirement 12: Error Handling and System Reliability

**User Story:** As a user, I want the system to handle errors gracefully, so that I can complete my scheme discovery process.

#### Acceptance Criteria

1. WHEN external services are unavailable, THE System SHALL provide fallback responses with cached information
2. WHEN LLM services fail, THE System SHALL retry with exponential backoff
3. THE System SHALL log errors for debugging while protecting user privacy
4. WHEN partial information is available, THE System SHALL present it with appropriate disclaimers
5. THE Error_Handler SHALL provide user-friendly error messages in the selected language

### Requirement 13: MVP Scope Control

**User Story:** As a project evaluator, I want the system to have a clearly defined MVP scope, so that feasibility within hackathon time is ensured.

#### Acceptance Criteria

1. THE MVP SHALL support only 10–20 curated schemes
2. THE MVP SHALL support only Hindi and English languages
3. THE MVP SHALL implement guided questionnaire only (not open chat mode)
4. THE MVP SHALL not include document OCR or auto form filling
5. THE MVP SHALL demonstrate end-to-end eligibility flow for at least 3 schemes per test profile

### Requirement 14: Structured AI Output Format

**User Story:** As a frontend system, I want AI responses in structured format, so that results can be rendered reliably.

#### Acceptance Criteria

1. THE Eligibility_Classifier SHALL return structured fields:
   - eligibility_status
   - explanation
   - missing_information
   - required_documents
   - application_steps
   - citations
2. THE output SHALL be JSON-compatible
3. THE System SHALL validate output structure before displaying results

### Requirement 15: Guidance Disclaimer

**User Story:** As a user, I want to know system limitations, so that I do not treat results as official approval.

#### Acceptance Criteria

1. THE System SHALL display a disclaimer with every result: "This is AI-assisted guidance based on public sources. Please verify from official portals."
2. THE disclaimer SHALL appear in selected language
3. THE disclaimer SHALL appear before application steps

### Requirement 16: Hackathon Demo Success Criteria

**User Story:** As a hackathon evaluator, I want a clear demo outcome, so that project value is measurable.

#### Acceptance Criteria

1. THE System SHALL demonstrate a complete flow from questionnaire to scheme results
2. THE demo SHALL return at least 3 scheme recommendations
3. EACH recommendation SHALL include documents + steps + citations
4. THE demo SHALL run successfully with sample profiles

### Requirement 17: Low-Literacy Friendly Output

**User Story:** As a user with limited literacy, I want simple language in results, so that I can understand the guidance clearly.

#### Acceptance Criteria

1. THE System SHALL use simple language avoiding legal jargon
2. THE System SHALL provide bullet point summaries for complex information
3. THE System SHALL explain technical terms in parentheses
4. THE System SHALL use short sentences and common vocabulary
5. THE System SHALL prioritize visual formatting over dense text blocks