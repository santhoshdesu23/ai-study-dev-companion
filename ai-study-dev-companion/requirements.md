AI Study & Dev Lab Companion
1. Introduction

The AI Study & Dev Lab Companion is a cloud-native web application built to support Indian engineering students through AI-powered academic assistance. The platform enables students to upload course materials (syllabus, notes, PDFs), submit code snippets, and interact with an AI assistant that delivers context-aware explanations, debugging support, and personalized practice questions.

The system leverages AWS cloud services to ensure scalability, security, and performance. It uses Retrieval-Augmented Generation (RAG) to provide grounded responses based on user-uploaded materials.

The goal is to reduce time spent searching across fragmented platforms and provide a unified AI companion tailored to each student's coursework.

2. Glossary

Platform: The AI Study & Dev Lab Companion web application

Student: A registered engineering student using the platform

AI_Assistant: AI service powered by Amazon Bedrock

Study_Material: Uploaded syllabus, notes, or PDF documents stored in Amazon S3

Code_Snippet: User-provided source code for analysis or debugging

Practice_Question: AI-generated question derived from uploaded materials

Test_Case: AI-generated input-output validation case for code

Material_Repository: Secure AWS S3 storage bucket

Query: Student question submitted to AI

Grounded_Response: AI answer with citations from uploaded materials

3. Requirements
Requirement 1: Upload and Manage Study Materials

User Story:
As a student, I want to upload my syllabus and notes so that the AI can provide responses grounded in my course content.

Acceptance Criteria

WHEN a student uploads a document, THEN THE Platform SHALL accept files up to 50MB.

WHEN a document is uploaded, THEN THE Platform SHALL store it securely in Amazon S3.

WHEN a document is uploaded, THEN THE Platform SHALL extract and index text content for vector search.

WHEN a student views materials, THEN THE Platform SHALL display filenames, upload date, and processing status.

WHEN a student deletes a document, THEN THE Platform SHALL remove it from storage and vector index.

THE Platform SHALL support PDF, TXT, and DOCX formats.

Requirement 2: Code Snippet Management

User Story:
As a student, I want to paste and store code so I can get AI-based explanation and debugging help.

Acceptance Criteria

WHEN a student pastes code, THEN THE Platform SHALL preserve formatting and indentation.

WHEN a student saves code, THEN THE Platform SHALL store it with timestamp and optional title.

WHEN viewing snippets, THEN THE Platform SHALL display them in searchable format.

THE Platform SHALL support syntax highlighting for C, C++, Java, Python, and JavaScript.

WHEN deleting a snippet, THEN THE Platform SHALL remove it permanently.

Requirement 3: Theory Doubt Resolution (RAG-Based)

User Story:
As a student, I want answers grounded in my uploaded syllabus and notes.

Acceptance Criteria

WHEN a student submits a theory query, THEN THE AI_Assistant SHALL perform vector search on indexed materials.

WHEN generating a response, THEN THE AI_Assistant SHALL cite document name and page reference (if available).

WHEN no relevant content exists, THEN THE AI_Assistant SHALL notify the student and suggest uploading materials.

WHEN a follow-up query is asked, THEN THE AI_Assistant SHALL maintain context.

THE AI_Assistant SHALL respond within 10 seconds under normal system load.

ALL responses SHALL be generated using Amazon Bedrock models.

Requirement 4: Code Explanation and Analysis

User Story:
As a student, I want AI to explain how my code works.

Acceptance Criteria

WHEN code explanation is requested, THEN THE AI_Assistant SHALL provide line-by-line or block-level explanation.

THE AI_Assistant SHALL detect the programming language automatically.

WHEN complex logic exists, THEN time and space complexity SHALL be explained.

WHEN patterns are detected, THEN they SHALL be identified and explained.

THE AI_Assistant SHALL suggest best practices and improvements.

Requirement 5: Code Debugging Assistance

User Story:
As a student, I want AI to help find and fix bugs.

Acceptance Criteria

WHEN code with an error description is submitted, THEN THE AI_Assistant SHALL identify potential bugs.

EACH bug SHALL include severity level and location.

Suggested fixes SHALL include corrected code and explanation.

WHEN no issues are detected, THEN test cases SHALL be suggested.

Requirement 6: Personalized Practice Question Generation

User Story:
As a student, I want practice questions based on my uploaded material.

Acceptance Criteria

Questions SHALL be generated using uploaded Study_Material context.

Generated questions SHALL include basic, intermediate, and advanced difficulty.

EACH question SHALL include answer and explanation.

WHEN topic is specified, THEN questions SHALL focus on that topic.

THE Platform SHALL generate between 5–20 questions per request.

Requirement 7: Test Case Generation

User Story:
As a student, I want AI-generated test cases for validating my code.

Acceptance Criteria

AI SHALL analyze code functionality before generating test cases.

Test cases SHALL include normal, edge, and boundary conditions.

EACH test case SHALL contain input, expected output, and description.

AT LEAST 5 test cases SHALL be generated per request.

Requirement 8: User Authentication and Data Privacy (AWS-Based)

User Story:
As a student, I want my academic work to remain private and secure.

Acceptance Criteria

Authentication SHALL be managed using Amazon Cognito.

Passwords SHALL be securely hashed and encrypted.

Uploaded documents SHALL be stored in secure S3 buckets.

Students SHALL only access their own materials.

Sessions SHALL expire automatically after configured duration.

Requirement 9: Conversation History and Context

User Story:
As a student, I want to revisit previous AI discussions.

Acceptance Criteria

Conversations SHALL be stored with timestamps.

Conversations SHALL be retrievable in chronological order.

Continuing a conversation SHALL maintain previous context.

Conversation data SHALL be retained for at least 90 days.

Requirement 10: Responsive Interface

User Story:
As a student, I want to access the platform from any device.

Acceptance Criteria

The interface SHALL be responsive across desktop and mobile.

Code blocks SHALL support horizontal scrolling on smaller screens.

File upload SHALL work on both desktop and mobile browsers.

Platform SHALL function on Chrome, Firefox, Safari, and Edge.

4. Scalability & Future Scope

The system SHALL be designed to support:

University-wide deployments

Multi-language regional support

Integration with Learning Management Systems (LMS)

Faculty analytics dashboards

Expansion to other academic disciplines

The AWS-based architecture ensures horizontal scalability and high availability.