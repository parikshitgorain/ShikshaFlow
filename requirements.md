# Requirements Document: ShikshaFlow

---

## Part 1: Strategic Overview (Judge-Ready)

### A. The Core Pitch (The "Why")

#### 1. The Problem Gap
**What exact pain point does the static textbook have that we are solving?**

Static textbooks are passive, monotonous, and fail to engage students. They cannot:
- Answer questions in real-time
- Adapt explanations to individual comprehension levels
- Provide interactive assessments with immediate feedback
- Explain content in multiple Indian languages
- Make learning engaging through conversation and real-world examples

Students get bored, lose focus, and struggle to understand complex concepts without a tutor to guide them. ShikshaFlow transforms this passive reading experience into an active, conversational learning session.

#### 2. The Target User
**Who is the specific persona?**

Indian K-12 students (Classes 6-12) studying Science, History, and Mathematics who:
- Find textbooks boring and difficult to understand alone
- Cannot afford private tutors (₹500-2000/hour)
- Need explanations in their regional language
- Want to learn at their own pace with instant doubt resolution
- Require a safe, monitored learning environment compliant with Indian regulations

#### 3. The Solution
**What is ShikshaFlow in one sentence?**

ShikshaFlow is a voice-first AI tutoring platform that transforms uploaded textbook pages into interactive, conversational learning sessions with real-time doubt resolution, karaoke-style highlighting, and multi-language support—all while ensuring safety compliance with Indian IT Rules 2021.

---

### B. The "Tough" Judge Questions (The "How")

#### 4. Differentiation (The "Moat")
**Why can't a student just use standard ChatGPT?**

ShikshaFlow provides three critical capabilities that ChatGPT cannot:

1. **Line-by-Line Visual Synchronization**: Our karaoke-style sentence highlighting (using Amazon Polly speech marks) keeps students visually engaged by highlighting exactly what the AI is explaining in real-time. ChatGPT has no visual sync with textbook content.

2. **Real-Time Voice Interruption with Context Preservation**: Students can "Raise Hand" to interrupt mid-explanation, ask doubts, and the AI resumes from the exact sentence where it paused—maintaining full context. ChatGPT loses context and cannot resume seamlessly.

3. **Indian Vernacular Support with Neural Voices**: Native support for 8 Indian languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, English) with high-quality neural voices optimized for Indian accents. ChatGPT's voice is English-centric and lacks regional language quality.

4. **Safety Shield for Indian Compliance**: Built-in content moderation (Rekognition + Comprehend) with 5-strike warning system ensures compliance with Indian IT Rules 2021 and BNS—critical for parental trust and legal operation in India.

#### 5. Technical Feasibility
**How do we ensure it isn't slow/laggy?**

We achieve sub-1-second response latency through three optimizations:

1. **Audio Pre-fetching**: While the current sentence plays, we generate audio for the next 3 sentences in the background and buffer them. This eliminates silence gaps and creates seamless conversation flow.

2. **Streaming Responses from Bedrock**: We use Amazon Bedrock's `InvokeModelWithResponseStream` API to stream AI responses token-by-token instead of waiting for complete responses, reducing perceived latency by 2x.

3. **Static Audio Caching**: Common phrases like "Correct!", "Good job!", "Does that make sense?" are pre-generated in all 8 languages and cached on CloudFront CDN, delivering <50ms playback vs 500-1000ms from real-time generation.

**Result**: Total interaction latency <1 second, creating a human-like conversational feel.

#### 6. Safety & Ethics
**How do we prevent misuse by students?**

Three-layer safety system:

1. **5-Strike Warning System**: Every policy violation increments a user's warning count. At 5 warnings, the account is automatically suspended. This prevents repeated misuse while giving students a chance to correct behavior.

2. **Rekognition Image Scanning**: Every uploaded image is scanned by Amazon Rekognition's `DetectModerationLabels` API (confidence threshold 0.7) for inappropriate visual content including nudity, violence, hate symbols, and drugs—blocking uploads instantly.

3. **Comprehend Text Scanning**: Extracted text is analyzed by Amazon Comprehend's `DetectToxicContent` API for profanity, hate speech, insults, and graphic content—ensuring textual safety.

4. **3-Year Violation Logging**: All violations are logged with timestamp, type, user ID, and content hash in DynamoDB with 3-year retention for legal compliance with Indian IT Rules 2021.

#### 7. Cost Sustainability
**Is this affordable to run?**

Yes—we achieve 70% cost reduction through two strategies:

1. **Context Pruning (60% Token Savings)**: Instead of sending full chat history to Claude, we intelligently prune to keep only:
   - Current page text (indexed sentences)
   - Last 3 Q&A pairs (6 messages)
   - Session metadata (comprehension level, current sentence)
   - Current page visual elements only

   **Impact**: 2000 tokens → 800 tokens per request = 60% cost reduction on Bedrock API calls.

2. **Static Audio Caching (90% Polly Savings)**: Pre-generate 20 common feedback phrases in all 8 languages during deployment, store on S3 with CloudFront CDN (1-year cache). Total size: ~8MB.

   **Impact**: 90% reduction in Polly API calls for repetitive phrases.

**Cost per student session**: Estimated ₹2-5 vs ₹500-2000 for a human tutor.

#### 8. The Success Metric
**How do we prove it works?**

Two measurable metrics:

1. **Pop Quiz Accuracy (Comprehension Metric)**: After each page explanation, students take 2-3 auto-generated quiz questions. We track:
   - Comprehension Level = (Correct Answers / Total Questions) × 100
   - **Target**: >70% average comprehension across all students
   - **Validation**: Students who score >70% demonstrate effective learning

2. **Engagement Time (Retention Metric)**: We measure:
   - Average session duration
   - Pages completed per session
   - Return rate (students who start a second session within 7 days)
   - **Target**: >15 minutes average session, >3 pages per session, >60% return rate
   - **Validation**: High engagement indicates students find it valuable vs boring textbooks

**Proof of Impact**: If students consistently score >70% on quizzes and return for multiple sessions, we've solved the boredom problem while ensuring learning effectiveness.

---

## Part 2: Introduction

ShikshaFlow is a voice-first interactive learning platform that acts as a human-like personal tutor. The system uses AI to read uploaded textbook pages and explain them with real-world examples, humor, and adaptive pacing. It supports multiple subjects (Science, History, Math) and provides interactive doubt resolution with safety compliance for Indian educational standards.

---

## Part 3: Glossary

- **ShikshaFlow_System**: The complete AI tutoring platform including frontend, backend, AI services, and safety systems
- **Student**: A user who uploads content and receives tutoring
- **Session**: A single learning interaction from content upload to completion
- **Safety_Shield**: The content moderation system using Amazon Rekognition and Comprehend
- **AI_Tutor**: The conversational AI powered by Amazon Bedrock (Claude 3 Sonnet)
- **Voice_Interface**: The speech-to-text and text-to-speech system using Amazon Transcribe and Polly
- **Content_Page**: A textbook page uploaded by a student
- **Violation**: Content or behavior that breaches Indian IT Rules 2021 or BNS compliance
- **Warning_System**: The 5-strike system for tracking violations
- **OCR_Engine**: Optical Character Recognition system for extracting text from images
- **Highlighting_System**: Visual karaoke-style text highlighting synchronized with AI speech
- **Pop_Quiz**: Interactive assessment questions generated after content explanation
- **Idle_Mode**: System state triggered after 30 seconds of student silence

---

## Part 4: Functional Requirements

### Requirement 1: User Authentication and Account Management

**User Story:** As a student, I want to log in using Google or Email, so that I can access my personalized learning sessions securely.

#### Acceptance Criteria

1. WHEN a student selects Google authentication, THE ShikshaFlow_System SHALL authenticate via OAuth 2.0 and create or retrieve the user account
2. WHEN a student selects Email authentication, THE ShikshaFlow_System SHALL verify the email address and create or retrieve the user account
3. WHEN a student has accounts with both Google and Email using the same email address, THE ShikshaFlow_System SHALL automatically merge the accounts into a single profile
4. WHEN a user account is created, THE ShikshaFlow_System SHALL initialize Warning_Count to 0 and Account_Status to "active"
5. WHEN a student logs in, THE ShikshaFlow_System SHALL retrieve their Preferred_Language, Warning_Count, and Account_Status

### Requirement 2: Content Upload and Safety Scanning

**User Story:** As a student, I want to upload textbook pages safely, so that I can learn from verified educational content.

#### Acceptance Criteria

1. WHEN a student uploads a Content_Page image, THE ShikshaFlow_System SHALL accept common image formats (JPEG, PNG, HEIC) up to 10MB
2. WHEN a Content_Page is uploaded, THE Safety_Shield SHALL scan the image using Amazon Rekognition for inappropriate visual content with a target latency under 5 seconds
3. WHEN a Content_Page is uploaded, THE Safety_Shield SHALL scan extracted text using Amazon Comprehend for inappropriate language with a target latency under 5 seconds
4. IF the Safety_Shield detects a violation, THEN THE ShikshaFlow_System SHALL reject the upload, increment Warning_Count, log the violation, and display a warning message
5. WHEN a Content_Page passes safety scanning, THE ShikshaFlow_System SHALL store it in Amazon S3 with a 24-hour lifecycle policy
6. WHEN a student's Warning_Count reaches 5, THE ShikshaFlow_System SHALL set Account_Status to "suspended" and prevent further uploads

### Requirement 3: Text Extraction and Correction

**User Story:** As a student, I want accurate text extraction from my textbook pages, so that the AI tutor can explain the correct content.

#### Acceptance Criteria

1. WHEN a Content_Page passes safety scanning, THE OCR_Engine SHALL extract text with region identification for body text, diagrams, and formulas
2. WHEN text extraction is complete, THE ShikshaFlow_System SHALL display the extracted text to the student for review
3. WHEN the extracted text contains errors, THE ShikshaFlow_System SHALL allow the student to manually correct the text inline
4. WHEN the student confirms the extracted text, THE ShikshaFlow_System SHALL store the corrected text in the Session entity
5. THE OCR_Engine SHALL preserve spatial layout information for the Highlighting_System to use during explanation

### Requirement 4: Voice-First Interactive Tutoring

**User Story:** As a student, I want to interact with the AI tutor using my voice naturally, so that I can learn hands-free like talking to a real teacher.

#### Acceptance Criteria

1. WHEN a tutoring session begins, THE AI_Tutor SHALL explain the content line-by-line using natural conversational language
2. WHILE the AI_Tutor is speaking, THE Highlighting_System SHALL highlight the current sentence being read to ensure smooth performance
3. WHEN a student speaks during explanation, THE Voice_Interface SHALL transcribe the speech using Amazon Transcribe within 1 second
4. WHEN a student asks a question or expresses doubt, THE AI_Tutor SHALL pause the explanation, address the question with verified sources, and resume from the interruption point
5. WHEN the AI_Tutor generates a response, THE Voice_Interface SHALL convert it to speech using Amazon Polly with natural prosody
6. WHEN 30 seconds of silence occur, THE ShikshaFlow_System SHALL enter Idle_Mode and prompt the student with "Are you still there?"

### Requirement 5: Multi-Language Support

**User Story:** As a student, I want to seamlessly switch between languages during learning, so that I can understand concepts in my preferred language.

#### Acceptance Criteria

1. THE ShikshaFlow_System SHALL support Hindi, English, Tamil, Telugu, Bengali, Marathi, Gujarati, and Kannada
2. WHEN a student first uses the system, THE ShikshaFlow_System SHALL prompt for Preferred_Language selection
3. WHEN a student requests a language switch during a session, THE AI_Tutor SHALL continue the explanation in the new language within 2 seconds
4. WHEN a session ends, THE ShikshaFlow_System SHALL remember the last spoken language as the new Preferred_Language
5. WHEN a new session begins, THE AI_Tutor SHALL use the student's Preferred_Language by default

### Requirement 6: Interactive Doubt Resolution

**User Story:** As a student, I want to ask doubts and get explanations with verified sources, so that I can understand difficult concepts thoroughly.

#### Acceptance Criteria

1. WHEN a student asks a doubt, THE AI_Tutor SHALL analyze the question in context of the current content
2. WHEN providing an explanation, THE AI_Tutor SHALL include real-world examples relevant to Indian context
3. WHEN providing an explanation, THE AI_Tutor SHALL cite verified educational sources when making factual claims
4. WHEN a student asks for clarification, THE AI_Tutor SHALL rephrase the explanation using simpler language or different analogies
5. WHEN a doubt is resolved, THE AI_Tutor SHALL ask "Does that make sense?" before continuing

### Requirement 7: Pop Quiz Generation

**User Story:** As a student, I want to take pop quizzes after each page, so that I can test my understanding and stay engaged.

#### Acceptance Criteria

1. WHEN the AI_Tutor completes explaining a Content_Page, THE ShikshaFlow_System SHALL generate 2-3 quiz questions based on the content
2. WHEN a Pop_Quiz question is presented, THE ShikshaFlow_System SHALL accept voice or text responses
3. WHEN a student answers correctly, THE AI_Tutor SHALL provide positive reinforcement with brief explanation
4. WHEN a student answers incorrectly, THE AI_Tutor SHALL explain the correct answer and reference the relevant content section
5. WHEN the Pop_Quiz is complete, THE ShikshaFlow_System SHALL offer to proceed to the next page or end the session

### Requirement 8: Safety Compliance and Violation Logging

**User Story:** As a platform administrator, I want comprehensive violation logging, so that we maintain legal compliance with Indian IT Rules 2021 and BNS.

#### Acceptance Criteria

1. WHEN a violation is detected, THE ShikshaFlow_System SHALL log the Timestamp, Violation_Type, User_ID, and content hash to the Violation_Log
2. WHEN a violation occurs, THE Warning_System SHALL increment the user's Warning_Count and display the current count
3. WHEN a user's Warning_Count reaches 5, THE ShikshaFlow_System SHALL suspend the account and send a notification email
4. WHEN an account is suspended, THE ShikshaFlow_System SHALL prevent login and display "Account suspended due to policy violations"
5. THE ShikshaFlow_System SHALL retain Violation_Log entries for 3 years for legal compliance

### Requirement 9: Session Management and Data Lifecycle

**User Story:** As a student, I want my session data managed efficiently, so that my privacy is protected while maintaining learning continuity.

#### Acceptance Criteria

1. WHEN a tutoring session begins, THE ShikshaFlow_System SHALL create a Session entity with Session_ID, User_ID, and Timestamp
2. WHILE a session is active, THE ShikshaFlow_System SHALL store the Chat_Transcript and Extracted_Text in the Session entity
3. WHEN a session ends, THE ShikshaFlow_System SHALL mark the session as complete and preserve the transcript
4. WHEN 24 hours elapse after upload, THE ShikshaFlow_System SHALL automatically delete the Content_Page image from S3
5. THE ShikshaFlow_System SHALL maintain session context including last topic discussed and student's comprehension level

### Requirement 10: Hybrid Content Processing

**User Story:** As a student, I want the AI to handle both text and visual elements like diagrams and formulas, so that I get complete explanations.

#### Acceptance Criteria

1. WHEN the OCR_Engine detects a diagram region, THE ShikshaFlow_System SHALL mark it as a visual element requiring description
2. WHEN explaining a diagram, THE AI_Tutor SHALL describe the visual elements verbally and explain their significance
3. WHEN the OCR_Engine detects mathematical formulas, THE ShikshaFlow_System SHALL identify the bounding box of the formula region and preserve the original image
4. WHEN explaining a formula, THE AI_Tutor SHALL display the original formula image and verbally explain each component using proper mathematical terminology
5. WHEN a student asks about a diagram or formula, THE AI_Tutor SHALL reference the specific visual element by its position on the page

### Requirement 11: Real-World Examples and Humor

**User Story:** As a student, I want engaging explanations with real-world examples and appropriate humor, so that learning feels less boring.

#### Acceptance Criteria

1. WHEN explaining abstract concepts, THE AI_Tutor SHALL provide at least one real-world example relevant to Indian student life
2. WHEN appropriate for the content, THE AI_Tutor SHALL include light humor or interesting facts to maintain engagement
3. WHEN using humor, THE AI_Tutor SHALL ensure it is age-appropriate and culturally sensitive
4. WHEN providing examples, THE AI_Tutor SHALL relate them to everyday experiences familiar to Indian students
5. THE AI_Tutor SHALL maintain a friendly, encouraging tone throughout the session

### Requirement 12: Adaptive Pacing

**User Story:** As a student, I want the AI to adjust its teaching speed based on my understanding, so that I can learn at my own pace.

#### Acceptance Criteria

1. WHEN a student frequently interrupts with doubts, THE AI_Tutor SHALL slow down the explanation pace
2. WHEN a student answers quiz questions correctly, THE AI_Tutor SHALL maintain or increase the explanation pace
3. WHEN a student requests "explain slower" or "go faster", THE AI_Tutor SHALL adjust the speech rate accordingly
4. WHEN a student shows confusion through questions, THE AI_Tutor SHALL provide additional examples before proceeding
5. THE ShikshaFlow_System SHALL remember the student's preferred pace across sessions
