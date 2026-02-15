# Design Document: ShikshaFlow

## Overview

ShikshaFlow is a voice-first AI tutoring platform built on AWS serverless architecture. The system processes uploaded textbook images through a safety pipeline, extracts text using OCR, and delivers interactive tutoring sessions using conversational AI with synchronized visual highlighting.

The architecture follows a microservices pattern with clear separation between:
- **Frontend Layer**: Next.js PWA for web and mobile
- **Safety Layer**: Content moderation using AWS AI services
- **Processing Layer**: OCR and content analysis
- **AI Layer**: Conversational tutoring with Amazon Bedrock
- **Voice Layer**: Speech-to-text and text-to-speech
- **Storage Layer**: DynamoDB for data, S3 for images

Key design decisions:
1. **Sentence-level highlighting** instead of word-level for performance and simplicity
2. **Formula regions as images** with bounding boxes rather than LaTeX conversion
3. **Streaming responses** from Bedrock for low-latency conversational feel
4. **Stateless session management** with DynamoDB for scalability
5. **24-hour S3 lifecycle** for privacy and cost optimization

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        PWA[Next.js PWA]
        UI[React UI Components]
    end
    
    subgraph "API Gateway Layer"
        APIGW[API Gateway REST]
        WS[WebSocket API]
    end
    
    subgraph "Lambda Functions"
        AUTH[Auth Handler]
        UPLOAD[Upload Handler]
        SAFETY[Safety Scanner]
        OCR[OCR Processor]
        TUTOR[Tutor Engine]
        VOICE[Voice Handler]
    end
    
    subgraph "AWS AI Services"
        REK[Rekognition]
        COMP[Comprehend]
        BEDROCK[Bedrock Claude 3]
        POLLY[Polly TTS]
        TRANS[Transcribe STT]
        TEXTRACT[Textract OCR]
    end
    
    subgraph "Storage"
        S3[S3 Images]
        DDB[DynamoDB]
    end
    
    PWA --> APIGW
    PWA --> WS
    APIGW --> AUTH
    APIGW --> UPLOAD
    UPLOAD --> SAFETY
    SAFETY --> REK
    SAFETY --> COMP
    SAFETY --> OCR
    OCR --> TEXTRACT
    WS --> TUTOR
    WS --> VOICE
    TUTOR --> BEDROCK
    VOICE --> POLLY
    VOICE --> TRANS
    AUTH --> DDB
    UPLOAD --> S3
    SAFETY --> DDB
    OCR --> DDB
    TUTOR --> DDB
```

### Data Flow

1. **Authentication Flow**: User → API Gateway → Auth Lambda → DynamoDB → JWT Token
2. **Upload Flow**: Image → API Gateway → Upload Lambda → S3 → Safety Lambda → Rekognition/Comprehend → OCR Lambda → Textract → DynamoDB
3. **Tutoring Flow**: WebSocket → Tutor Lambda → Bedrock (streaming) → Voice Lambda → Polly → WebSocket → Frontend
4. **Voice Input Flow**: Audio → WebSocket → Voice Lambda → Transcribe → Tutor Lambda → Bedrock

## Components and Interfaces

### 1. Authentication Service

**Purpose**: Handle user authentication and account management

**Interface**:
```typescript
interface AuthService {
  // Authenticate user with Google OAuth
  authenticateGoogle(idToken: string): Promise<AuthResult>
  
  // Authenticate user with email/password
  authenticateEmail(email: string, password: string): Promise<AuthResult>
  
  // Merge accounts with same email
  mergeAccounts(userId1: string, userId2: string): Promise<void>
  
  // Get user profile
  getUserProfile(userId: string): Promise<UserProfile>
}

interface AuthResult {
  userId: string
  jwtToken: string
  refreshToken: string
}

interface UserProfile {
  userId: string
  email: string
  authMethod: 'google' | 'email'
  preferredLanguage: string
  warningCount: number
  accountStatus: 'active' | 'suspended'
  createdAt: string
}
```

**Implementation Notes**:
- Use AWS Cognito for OAuth integration and user pool management
- Store user profiles in DynamoDB with email as GSI for account merging
- JWT tokens expire after 1 hour, refresh tokens after 30 days
- **Email Notifications**: Use Amazon SES (Simple Email Service) to send suspension notifications when Warning_Count reaches 5

### 2. Safety Shield Service

**Purpose**: Scan uploaded content for policy violations

**Interface**:
```typescript
interface SafetyShieldService {
  // Scan image for inappropriate visual content
  scanImage(imageKey: string): Promise<SafetyResult>
  
  // Scan text for inappropriate language
  scanText(text: string): Promise<SafetyResult>
  
  // Log violation
  logViolation(userId: string, violationType: string, contentHash: string): Promise<void>
  
  // Check if user should be suspended
  checkSuspensionStatus(userId: string): Promise<boolean>
}

interface SafetyResult {
  passed: boolean
  violationType?: string
  confidence: number
  moderationLabels?: string[]
}
```

**Implementation Notes**:
- Amazon Rekognition DetectModerationLabels API for image scanning
- Amazon Comprehend DetectToxicContent API for text scanning
- Confidence threshold: 0.7 for violations
- Moderation labels to check: Explicit Nudity, Violence, Hate Symbols, Drugs
- Toxic content categories: PROFANITY, HATE_SPEECH, INSULT, GRAPHIC

### 3. OCR Processing Service

**Purpose**: Extract text and identify regions from textbook images

**Interface**:
```typescript
interface OCRService {
  // Extract text with layout analysis
  extractText(imageKey: string): Promise<OCRResult>
  
  // Identify special regions (diagrams, formulas)
  identifyRegions(blocks: Block[]): Promise<Region[]>
}

interface OCRResult {
  text: string
  blocks: Block[]
  regions: Region[]
  confidence: number
}

interface Block {
  id: string
  blockType: 'LINE' | 'WORD' | 'TABLE' | 'KEY_VALUE_SET'
  text: string
  boundingBox: BoundingBox
  confidence: number
  page: number
}

interface Region {
  regionType: 'TEXT' | 'DIAGRAM' | 'FORMULA' | 'TABLE'
  boundingBox: BoundingBox
  blocks: string[] // Block IDs
  imageS3Key?: string // S3 key for diagram/formula image (stored in regions/ folder)
}

interface BoundingBox {
  left: number
  top: number
  width: number
  height: number
}
```

**Implementation Notes**:
- Use Amazon Textract AnalyzeDocument API with LAYOUT feature
- Classify regions based on block types and spatial analysis
- Formula detection: Look for blocks with high density of special characters (÷, ×, ∑, ∫, etc.)
- Diagram detection: Look for image regions with minimal text blocks
- Extract formula/diagram regions as separate images for AI vision analysis
- Store extracted text in DynamoDB with sentence boundaries for highlighting

### 4. Tutor Engine Service

**Purpose**: Provide conversational AI tutoring with context awareness

**Interface**:
```typescript
interface TutorEngineService {
  // Start new tutoring session
  startSession(userId: string, contentId: string): Promise<SessionResult>
  
  // Process student input (text or transcribed speech)
  processInput(sessionId: string, input: string, language: string): AsyncIterator<TutorResponse>
  
  // Generate pop quiz
  generateQuiz(sessionId: string): Promise<Quiz>
  
  // Evaluate quiz answer
  evaluateAnswer(sessionId: string, questionId: string, answer: string): Promise<Evaluation>
  
  // Handle multi-page sessions
  proceedToNextPage(sessionId: string): Promise<SessionResult>
  
  // Offer session continuation options
  offerContinuationOptions(sessionId: string): Promise<ContinuationOptions>
}

interface SessionResult {
  sessionId: string
  currentSentence: number
  totalSentences: number
  currentPage: number
  totalPages: number
}

interface ContinuationOptions {
  canProceedToNextPage: boolean
  nextPageAvailable: boolean
  options: ('next_page' | 'end_session')[]
}

interface TutorResponse {
  type: 'explanation' | 'question_response' | 'quiz' | 'idle_check'
  text: string
  highlightSentence?: number
  sourceReferences?: string[]
  emotion?: 'neutral' | 'encouraging' | 'humorous'
}

interface Quiz {
  questions: Question[]
}

interface Question {
  questionId: string
  text: string
  type: 'mcq' | 'short_answer'
  options?: string[]
}

interface Evaluation {
  correct: boolean
  explanation: string
  encouragement: string
}
```

**Implementation Notes**:
- Use Amazon Bedrock InvokeModelWithResponseStream for streaming responses
- Model: anthropic.claude-3-sonnet-20240229-v1:0
- System prompt includes: tutoring persona, Indian context awareness, humor guidelines
- Maintain conversation history in DynamoDB (last 10 exchanges)
- Context window: Include extracted text, current sentence, student's comprehension level
- Implement adaptive pacing by tracking question frequency and quiz performance
- Use Claude's vision capabilities for diagram/formula explanation
- **Multi-Page Sessions**: After quiz completion, offer "Next Page" or "End Session" options. If user uploads multiple pages, track currentPage and totalPages in session metadata

**System Prompt Template**:
```
You are ShikshaFlow, a friendly AI tutor for Indian students. Your goal is to make learning engaging and clear.

Guidelines:
- Explain concepts using real-world examples relevant to Indian student life
- Use appropriate humor and interesting facts to maintain engagement
- Adjust your pace based on student questions (more questions = slower pace)
- When explaining diagrams or formulas, describe visual elements clearly
- Provide verified sources when making factual claims
- Be encouraging and supportive
- Use the student's preferred language: {language}
- IMPORTANT: When explaining content, reference the sentence index number [N] you are currently explaining
- IMPORTANT: When responding to questions, include the sentence index [N] being discussed in your highlightSentence field

Current content (with sentence indices):
{indexed_text}

Example format:
[1] Newton's third law states that for every action, there is an equal and opposite reaction.
[2] This means that forces always occur in pairs.
[3] When you push against a wall, the wall pushes back with equal force.

Current sentence: {current_sentence}
Student comprehension level: {comprehension_level}
```

### 5. Voice Interface Service

**Purpose**: Handle speech-to-text and text-to-speech with timing synchronization

**Interface**:
```typescript
interface VoiceInterfaceService {
  // Convert speech to text
  transcribeSpeech(audioData: Buffer, language: string): Promise<TranscriptionResult>
  
  // Convert text to speech with sentence marks
  synthesizeSpeech(text: string, language: string): Promise<SpeechResult>
  
  // Get speech marks for synchronization
  getSpeechMarks(text: string, language: string): Promise<SpeechMark[]>
}

interface TranscriptionResult {
  text: string
  confidence: number
  language: string
}

interface SpeechResult {
  audioData: Buffer
  audioFormat: 'mp3' | 'ogg'
  duration: number
  speechMarks: SpeechMark[]
}

interface SpeechMark {
  type: 'sentence' | 'word' | 'ssml'
  time: number // milliseconds
  start: number // character offset
  end: number // character offset
  value: string
}
```

**Implementation Notes**:
- Amazon Transcribe for real-time speech recognition
- Amazon Polly for text-to-speech with neural voices
- Supported languages: hi-IN (Hindi), en-IN (English), ta-IN (Tamil), te-IN (Telugu), bn-IN (Bengali), mr-IN (Marathi), gu-IN (Gujarati), kn-IN (Kannada)
- Use Polly's SynthesizeSpeech with speech-mark-types=['sentence'] for highlighting
- **CRITICAL**: Make two Polly API calls in parallel using Promise.all() to avoid latency:
  1. First call with OutputFormat='json' and SpeechMarkTypes=['sentence'] to get timing
  2. Second call with OutputFormat='mp3' to get audio
  ```typescript
  const [audioResult, marksResult] = await Promise.all([
    polly.synthesizeSpeech({ OutputFormat: 'mp3', Text: text, VoiceId: voiceId }),
    polly.synthesizeSpeech({ OutputFormat: 'json', SpeechMarkTypes: ['sentence'], Text: text, VoiceId: voiceId })
  ]);
  ```
- Cache speech marks in DynamoDB for sentence highlighting synchronization
- Use SSML for natural prosody: `<speak><prosody rate="medium" pitch="medium">{text}</prosody></speak>`

### 6. Session Management Service

**Purpose**: Manage learning session state and context

**Interface**:
```typescript
interface SessionManagementService {
  // Create new session
  createSession(userId: string, contentId: string): Promise<Session>
  
  // Update session state
  updateSession(sessionId: string, updates: Partial<Session>): Promise<void>
  
  // Get session context
  getSessionContext(sessionId: string): Promise<SessionContext>
  
  // End session
  endSession(sessionId: string): Promise<void>
  
  // Handle idle timeout
  checkIdleTimeout(sessionId: string): Promise<boolean>
}

interface Session {
  sessionId: string
  userId: string
  contentId: string
  status: 'active' | 'idle' | 'completed'
  currentSentence: number
  totalSentences: number
  currentPage: number
  totalPages: number
  language: string
  comprehensionLevel: number // 0-100
  questionCount: number
  lastActivityTime: string
  chatTranscript: ChatMessage[]
  createdAt: string
}

interface ChatMessage {
  role: 'student' | 'tutor'
  text: string
  timestamp: string
  sentenceReference?: number
}

interface SessionContext {
  session: Session
  extractedText: string
  regions: Region[]
  userProfile: UserProfile
}
```

**Implementation Notes**:
- Store sessions in DynamoDB with TTL of 24 hours
- Use DynamoDB Streams to trigger idle timeout Lambda after 30 seconds
- Comprehension level calculation: (correct_quiz_answers / total_quiz_questions) * 100
- Question count tracking for adaptive pacing
- Chat transcript limited to last 10 messages for context window management

## Performance & Latency Optimization

To achieve a "zero latency" conversational feel and win the hackathon, ShikshaFlow implements three critical optimization strategies:

### 1. Audio Pre-fetching Strategy

**Problem**: Waiting for Polly to generate audio after AI response creates noticeable silence gaps.

**Solution**: Predictive audio generation while student is listening.

**Implementation**:
```typescript
class AudioPrefetcher {
  private audioBuffer: Map<number, AudioData> = new Map();
  private currentSentence: number = 0;
  
  async playAndPrefetch(sentenceIndex: number, text: string) {
    // Play current sentence
    const audio = await this.getOrGenerateAudio(sentenceIndex, text);
    this.playAudio(audio);
    
    // Immediately start generating next sentence in background
    const nextSentence = this.getNextSentence(sentenceIndex + 1);
    if (nextSentence) {
      this.prefetchAudio(sentenceIndex + 1, nextSentence);
    }
  }
  
  private async prefetchAudio(index: number, text: string) {
    // Generate audio in background and store in buffer
    const audio = await this.generateAudio(text);
    this.audioBuffer.set(index, audio);
  }
  
  private async getOrGenerateAudio(index: number, text: string): Promise<AudioData> {
    // Check buffer first
    if (this.audioBuffer.has(index)) {
      const audio = this.audioBuffer.get(index)!;
      this.audioBuffer.delete(index); // Clear used audio
      return audio;
    }
    // Generate if not in buffer
    return await this.generateAudio(text);
  }
}
```

**Frontend Buffer Management**:
- Maintain audio buffer of minimum 1 upcoming sentence
- Start prefetching when current audio is 70% complete
- Clear buffer on interruptions (student questions)
- Prefetch up to 3 sentences ahead during continuous explanation

**Benefits**:
- Eliminates silence gaps between sentences
- Creates seamless conversational flow
- Reduces perceived latency to near-zero

### 2. Static Audio Caching Strategy

**Problem**: Generating audio for common phrases (e.g., "Correct!", "Good job!") wastes time and money.

**Solution**: Pre-generate common feedback phrases and cache them.

**Common Phrases to Cache**:
```typescript
const CACHED_AUDIO_PHRASES = {
  // Positive feedback
  'CORRECT_01': 'Correct!',
  'CORRECT_02': 'That\'s right!',
  'CORRECT_03': 'Excellent!',
  'GOOD_JOB': 'Good job!',
  'WELL_DONE': 'Well done!',
  
  // Encouragement
  'TRY_AGAIN': 'Let\'s try again',
  'ALMOST': 'You\'re almost there',
  'KEEP_GOING': 'Keep going!',
  
  // Transitions
  'THINKING': 'Let me think about that...',
  'NEXT_TOPIC': 'Moving on to the next topic',
  'LETS_CONTINUE': 'Let\'s continue',
  
  // Questions
  'MAKE_SENSE': 'Does that make sense?',
  'ANY_QUESTIONS': 'Any questions?',
  'UNDERSTAND': 'Do you understand?',
  
  // Idle
  'STILL_THERE': 'Are you still there?',
  'NEED_BREAK': 'Need a break?'
};
```

**Implementation**:

1. **Pre-generation Script**: Generate all cached phrases during deployment
```typescript
async function pregenerateAudioCache() {
  const languages = ['hi-IN', 'en-IN', 'ta-IN', 'te-IN', 'bn-IN', 'mr-IN', 'gu-IN', 'kn-IN'];
  
  for (const lang of languages) {
    for (const [code, text] of Object.entries(CACHED_AUDIO_PHRASES)) {
      const audio = await polly.synthesizeSpeech({
        Text: text,
        VoiceId: getVoiceForLanguage(lang),
        OutputFormat: 'mp3'
      });
      
      // Store in S3 with no expiration
      await s3.putObject({
        Bucket: 'shiksha-flow-audio-cache',
        Key: `static/${lang}/${code}.mp3`,
        Body: audio.AudioStream,
        CacheControl: 'public, max-age=31536000' // 1 year
      });
    }
  }
}
```

2. **AI Response Format**: Claude returns audio codes instead of text for common phrases
```typescript
interface TutorResponse {
  type: 'explanation' | 'question_response' | 'quiz' | 'idle_check'
  text?: string // For dynamic content
  audioCode?: string // For cached phrases (e.g., 'CORRECT_01')
  highlightSentence?: number
  sourceReferences?: string[]
  emotion?: 'neutral' | 'encouraging' | 'humorous'
}
```

3. **Frontend Audio Resolution**:
```typescript
async function playTutorResponse(response: TutorResponse, language: string) {
  if (response.audioCode) {
    // Use cached audio from CDN
    const audioUrl = `https://cdn.shiksha-flow.com/static/${language}/${response.audioCode}.mp3`;
    await playAudio(audioUrl);
  } else if (response.text) {
    // Generate fresh audio for dynamic content
    const audio = await generateAudio(response.text, language);
    await playAudio(audio);
  }
}
```

**Storage Strategy**:
- Store in S3 with CloudFront CDN distribution
- Total size: ~8 languages × 20 phrases × 50KB = ~8MB
- Cost: Negligible compared to real-time generation
- Latency: <50ms from CDN vs 500-1000ms from Polly

**Benefits**:
- 10x faster playback for common phrases
- 90% cost reduction on repetitive audio
- Consistent voice quality for feedback

### 3. Context Window Pruning Strategy

**Problem**: Sending full chat history to Claude increases tokens, cost, and latency.

**Solution**: Intelligent context pruning to keep only relevant information.

**Pruning Rules**:
```typescript
interface PrunedContext {
  currentPageText: string // Always include (indexed sentences)
  recentQA: ChatMessage[] // Last 3 Q&A pairs only
  sessionMetadata: {
    comprehensionLevel: number
    questionCount: number
    currentSentence: number
  }
  visualElements: Region[] // Only diagrams/formulas on current page
}

function pruneContext(session: Session): PrunedContext {
  // Get only last 3 Q&A pairs (6 messages)
  const recentQA = session.chatTranscript
    .slice(-6)
    .filter(msg => msg.role === 'student' || msg.role === 'tutor');
  
  // Get only current page content
  const currentPageText = session.extractedText;
  
  // Get only visual elements for current page
  const visualElements = session.regions.filter(r => 
    r.regionType === 'DIAGRAM' || r.regionType === 'FORMULA'
  );
  
  return {
    currentPageText,
    recentQA,
    sessionMetadata: {
      comprehensionLevel: session.comprehensionLevel,
      questionCount: session.questionCount,
      currentSentence: session.currentSentence
    },
    visualElements
  };
}
```

**Token Comparison**:
- **Without pruning**: 2000 tokens (full page + 20 messages + all regions)
- **With pruning**: 800 tokens (full page + 6 messages + current regions)
- **Savings**: 60% token reduction

**Bedrock Request Optimization**:
```typescript
async function invokeTutor(sessionId: string, input: string): AsyncIterator<TutorResponse> {
  const session = await getSession(sessionId);
  const context = pruneContext(session);
  
  const prompt = buildPrompt(context, input);
  
  // Use streaming for low latency
  const stream = await bedrock.invokeModelWithResponseStream({
    modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
    body: JSON.stringify({
      anthropic_version: 'bedrock-2023-05-31',
      max_tokens: 500, // Limit response length for speed
      temperature: 0.7,
      messages: [
        { role: 'user', content: prompt }
      ],
      system: buildSystemPrompt(context)
    })
  });
  
  return parseStreamingResponse(stream);
}
```

**Benefits**:
- 2x faster Claude response time (fewer tokens to process)
- 60% cost reduction on API calls
- Maintains conversation quality with recent context
- Scales better with long sessions

### Performance Metrics

**Target Latencies**:
- Audio playback gap: <100ms (with prefetching)
- Cached phrase playback: <50ms (from CDN)
- Claude response start: <500ms (with pruning)
- Total interaction latency: <1 second (feels instant)

**Cost Optimization**:
- Polly calls reduced by 90% for common phrases
- Bedrock tokens reduced by 60% per request
- S3 storage: Minimal (<10MB for audio cache)
- Overall cost reduction: ~70% compared to naive implementation

## Data Models

### DynamoDB Tables

#### Users Table
```typescript
{
  PK: "USER#{userId}",
  SK: "PROFILE",
  email: string,
  authMethod: "google" | "email",
  preferredLanguage: string,
  warningCount: number,
  accountStatus: "active" | "suspended",
  createdAt: string,
  updatedAt: string,
  
  // GSI for email lookup
  GSI1PK: "EMAIL#{email}",
  GSI1SK: "USER"
}
```

#### Sessions Table
```typescript
{
  PK: "SESSION#{sessionId}",
  SK: "METADATA",
  userId: string,
  contentId: string,
  status: "active" | "idle" | "completed",
  currentSentence: number,
  totalSentences: number,
  currentPage: number,
  totalPages: number,
  language: string,
  comprehensionLevel: number,
  questionCount: number,
  lastActivityTime: string,
  createdAt: string,
  ttl: number, // 24 hours from creation
  
  // GSI for user's sessions
  GSI1PK: "USER#{userId}",
  GSI1SK: "SESSION#{createdAt}"
}

{
  PK: "SESSION#{sessionId}",
  SK: "TRANSCRIPT#{timestamp}",
  role: "student" | "tutor",
  text: string,
  sentenceReference?: number
}

{
  PK: "SESSION#{sessionId}",
  SK: "CONTENT",
  extractedText: string,
  regions: Region[],
  speechMarks: SpeechMark[]
}
```

#### Violations Table
```typescript
{
  PK: "USER#{userId}",
  SK: "VIOLATION#{timestamp}",
  violationType: string,
  contentHash: string,
  moderationLabels: string[],
  confidence: number,
  timestamp: string,
  ttl: number // 3 years for legal compliance
}
```

#### Content Table
```typescript
{
  PK: "CONTENT#{contentId}",
  SK: "METADATA",
  userId: string,
  s3Key: string,
  uploadedAt: string,
  safetyStatus: "pending" | "approved" | "rejected",
  ocrStatus: "pending" | "completed" | "failed",
  ttl: number // 24 hours from upload
}
```

### S3 Bucket Structure

```
shiksha-flow-content/
├── uploads/
│   └── {userId}/
│       └── {contentId}.{ext}  # Original uploaded images
├── regions/
│   └── {contentId}/
│       ├── diagram_{regionId}.png
│       └── formula_{regionId}.png
└── audio-cache/
    └── {sessionId}/
        └── {sentenceHash}.mp3  # Cached Polly audio
```

**S3 Lifecycle Policies**:
- uploads/: Delete after 24 hours
- regions/: Delete after 24 hours
- audio-cache/: Delete after 1 hour

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Account Creation Idempotence
*For any* user email and authentication method (Google or Email), creating an account multiple times with the same email should result in the same account being retrieved, not duplicate accounts created.
**Validates: Requirements 1.1, 1.2**

### Property 2: Account Merging
*For any* email address, if accounts are created via both Google and Email authentication, the system should automatically merge them into a single profile with all data preserved.
**Validates: Requirements 1.3**

### Property 3: New Account Initialization
*For any* newly created user account, the Warning_Count should be initialized to 0 and Account_Status should be set to "active".
**Validates: Requirements 1.4**

### Property 4: User Profile Retrieval
*For any* authenticated user, logging in should retrieve their complete profile including Preferred_Language, Warning_Count, and Account_Status.
**Validates: Requirements 1.5**

### Property 5: File Upload Validation
*For any* uploaded file, the system should accept JPEG, PNG, and HEIC formats up to 10MB and reject all other formats or sizes.
**Validates: Requirements 2.1**

### Property 6: Violation Handling
*For any* content that triggers a safety violation, the system should reject the upload, increment the user's Warning_Count by 1, log the violation with all required fields (Timestamp, Violation_Type, User_ID, content hash), and display a warning message.
**Validates: Requirements 2.4, 8.1, 8.2**

### Property 7: Content Storage with Lifecycle
*For any* content that passes safety scanning, the system should store it in S3 with a 24-hour TTL metadata tag.
**Validates: Requirements 2.5**

### Property 8: OCR Text Extraction
*For any* valid textbook image, the OCR engine should extract text and identify regions for body text, diagrams, and formulas with bounding box information.
**Validates: Requirements 3.1**

### Property 9: Text Correction Persistence
*For any* extracted text that is manually corrected, the corrected version should be stored in the Session entity and used for all subsequent operations in that session.
**Validates: Requirements 3.3, 3.4**

### Property 10: Layout Preservation
*For any* extracted text, the system should preserve spatial layout information including bounding boxes for each text block to enable sentence highlighting.
**Validates: Requirements 3.5**

### Property 11: Sentence Highlighting Synchronization
*For any* AI tutor speech output, the system should generate speech marks indicating sentence boundaries with timing offsets that can be used to highlight the corresponding sentence in the UI.
**Validates: Requirements 4.2**

### Property 12: Conversation Interruption Handling
*For any* student question during AI explanation, the system should pause at the current sentence, address the question, and resume from the same sentence when continuing.
**Validates: Requirements 4.4**

### Property 13: Language Preference Persistence
*For any* user session, if the language is changed during the session, the new language should be saved as Preferred_Language and used as the default for the next session.
**Validates: Requirements 5.4, 5.5**

### Property 14: Source Citation
*For any* AI tutor explanation that makes factual claims, the response should include citations to verified educational sources.
**Validates: Requirements 6.3**

### Property 15: Doubt Resolution Confirmation
*For any* student doubt that is addressed, the AI tutor should ask a confirmation question (e.g., "Does that make sense?") before continuing with the main explanation.
**Validates: Requirements 6.5**

### Property 16: Quiz Generation
*For any* completed content page explanation, the system should generate between 2 and 3 quiz questions based on the content.
**Validates: Requirements 7.1**

### Property 17: Quiz Input Flexibility
*For any* quiz question, the system should accept and process both voice (transcribed) and text responses.
**Validates: Requirements 7.2**

### Property 18: Quiz Feedback Completeness
*For any* quiz answer (correct or incorrect), the AI tutor should provide feedback that includes either positive reinforcement (for correct) or explanation with content reference (for incorrect).
**Validates: Requirements 7.3, 7.4**

### Property 19: Violation Log Retention
*For any* violation log entry, the DynamoDB TTL should be set to 3 years (94608000 seconds) from the violation timestamp.
**Validates: Requirements 8.5**

### Property 20: Session Lifecycle Management
*For any* tutoring session, the system should create a Session entity with Session_ID, User_ID, and Timestamp at start, store Chat_Transcript and Extracted_Text during the session, and mark status as "completed" while preserving the transcript when ended.
**Validates: Requirements 9.1, 9.2, 9.3**

### Property 21: Content Deletion Lifecycle
*For any* uploaded content image, the S3 object should have a lifecycle policy that automatically deletes it 24 hours after upload.
**Validates: Requirements 9.4**

### Property 22: Session Context Preservation
*For any* active session, the system should maintain context data including the last topic discussed (current sentence reference) and student's comprehension level (calculated from quiz performance).
**Validates: Requirements 9.5**

### Property 23: Diagram Region Detection
*For any* textbook image containing diagrams, the OCR engine should identify and mark those regions as visual elements with type "DIAGRAM" and preserve the region as a separate image.
**Validates: Requirements 10.1**

### Property 24: Formula Region Preservation
*For any* textbook image containing mathematical formulas, the system should identify the bounding box of the formula region and preserve the original image data for that region.
**Validates: Requirements 10.3**

### Property 25: Formula Display in Explanation
*For any* AI explanation involving a formula, the response should include the original formula image data and verbal explanation of components.
**Validates: Requirements 10.4**

### Property 26: Visual Element Position Reference
*For any* student question about a diagram or formula, the AI tutor response should include a reference to the specific visual element's position (bounding box coordinates).
**Validates: Requirements 10.5**

### Property 27: Adaptive Pacing Based on Interruptions
*For any* session where the student interrupts with questions more than 3 times in 5 minutes, the AI tutor should reduce the explanation pace (increase pause duration between sentences).
**Validates: Requirements 12.1**

### Property 28: Adaptive Pacing Based on Performance
*For any* session where the student answers quiz questions with >80% accuracy, the AI tutor should maintain or increase the explanation pace.
**Validates: Requirements 12.2**

### Property 29: Explicit Pace Control
*For any* student request to change pace (e.g., "explain slower", "go faster"), the system should adjust the speech rate parameter in Polly SSML accordingly.
**Validates: Requirements 12.3**

### Property 30: Confusion-Based Adaptation
*For any* student question indicating confusion (detected by keywords like "I don't understand", "confused", "what does that mean"), the AI tutor should provide at least one additional example before proceeding.
**Validates: Requirements 12.4**

### Property 31: Pace Preference Persistence
*For any* user, the preferred pace setting (speech rate) should be stored in the user profile and applied to all future sessions.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories

1. **Authentication Errors**
   - Invalid OAuth token → Return 401 with "Authentication failed"
   - Account suspended → Return 403 with "Account suspended due to policy violations"
   - Token expired → Return 401 with "Session expired, please log in again"

2. **Upload Errors**
   - File too large → Return 413 with "File size exceeds 10MB limit"
   - Invalid format → Return 415 with "Unsupported file format. Please upload JPEG, PNG, or HEIC"
   - Safety violation → Return 451 with "Content violates community guidelines" + increment warning count

3. **OCR Errors**
   - Textract failure → Retry up to 3 times with exponential backoff
   - Low confidence (<0.5) → Flag for manual review, allow user to correct
   - No text detected → Return 422 with "No text found in image. Please upload a clearer image"

4. **AI Service Errors**
   - Bedrock throttling → Implement exponential backoff with jitter
   - Bedrock timeout → Return 504 with "AI service temporarily unavailable"
   - Invalid response → Log error, return generic "Unable to process request"

5. **Voice Service Errors**
   - Transcribe failure → Return 422 with "Unable to understand audio. Please try again"
   - Polly failure → Retry once, fallback to text-only response
   - Audio format error → Return 415 with "Unsupported audio format"

6. **Session Errors**
   - Session not found → Return 404 with "Session expired or not found"
   - Session timeout → Trigger idle mode, prompt user
   - Concurrent session limit → Return 429 with "Maximum active sessions reached"

### Error Recovery Strategies

**Retry Logic**:
```typescript
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxRetries - 1) throw error;
      
      const delay = baseDelay * Math.pow(2, attempt) + Math.random() * 1000;
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error('Max retries exceeded');
}
```

**Circuit Breaker Pattern**:
- Track failure rate for external services (Bedrock, Polly, Transcribe)
- Open circuit after 5 consecutive failures
- Half-open after 30 seconds to test recovery
- Close circuit after 3 successful requests

**Graceful Degradation**:
- If Polly fails → Continue with text-only responses
- If Transcribe fails → Prompt user to type instead
- If Bedrock fails → Return cached response or generic error message
- If highlighting fails → Continue without visual synchronization

## Testing Strategy

ShikshaFlow requires a dual testing approach combining unit tests for specific scenarios and property-based tests for comprehensive coverage.

### Unit Testing

Unit tests focus on:
- **Specific examples**: Test concrete scenarios like "user uploads 15MB file" or "5th violation triggers suspension"
- **Edge cases**: Empty text extraction, malformed OAuth tokens, network timeouts
- **Integration points**: DynamoDB queries, S3 uploads, Lambda invocations
- **Error conditions**: Service failures, invalid inputs, timeout scenarios

**Example Unit Tests**:
```typescript
describe('Safety Shield', () => {
  it('should reject file larger than 10MB', async () => {
    const largeFile = generateFile(11 * 1024 * 1024);
    const result = await uploadContent(largeFile);
    expect(result.status).toBe(413);
  });
  
  it('should suspend account on 5th violation', async () => {
    const user = await createUser();
    for (let i = 0; i < 5; i++) {
      await uploadViolatingContent(user.id);
    }
    const profile = await getUserProfile(user.id);
    expect(profile.accountStatus).toBe('suspended');
  });
});
```

### Property-Based Testing

Property tests verify universal properties across randomized inputs. Each property test should:
- Run minimum 100 iterations
- Generate diverse random inputs
- Reference the design document property
- Use appropriate generators for domain types

**Property Testing Library**: Use **fast-check** for TypeScript/JavaScript

**Configuration**:
```typescript
import fc from 'fast-check';

// Configure for minimum 100 runs
const config = { numRuns: 100 };
```

**Example Property Tests**:

```typescript
describe('Property Tests', () => {
  // Feature: shiksha-flow, Property 1: Account Creation Idempotence
  it('should create or retrieve same account for duplicate emails', () => {
    fc.assert(
      fc.asyncProperty(
        fc.emailAddress(),
        fc.constantFrom('google', 'email'),
        async (email, authMethod) => {
          const account1 = await createAccount(email, authMethod);
          const account2 = await createAccount(email, authMethod);
          expect(account1.userId).toBe(account2.userId);
        }
      ),
      config
    );
  });
  
  // Feature: shiksha-flow, Property 6: Violation Handling
  it('should increment warning count and log all violations', () => {
    fc.assert(
      fc.asyncProperty(
        userGenerator(),
        violatingContentGenerator(),
        async (user, content) => {
          const initialCount = user.warningCount;
          await uploadContent(user.id, content);
          
          const updatedUser = await getUserProfile(user.id);
          expect(updatedUser.warningCount).toBe(initialCount + 1);
          
          const logs = await getViolationLogs(user.id);
          expect(logs).toHaveLength(initialCount + 1);
          expect(logs[0]).toHaveProperty('timestamp');
          expect(logs[0]).toHaveProperty('violationType');
          expect(logs[0]).toHaveProperty('contentHash');
        }
      ),
      config
    );
  });
  
  // Feature: shiksha-flow, Property 13: Language Preference Persistence
  it('should persist language changes across sessions', () => {
    fc.assert(
      fc.asyncProperty(
        userGenerator(),
        fc.constantFrom('hi-IN', 'en-IN', 'ta-IN', 'te-IN'),
        async (user, newLanguage) => {
          const session1 = await startSession(user.id);
          await switchLanguage(session1.id, newLanguage);
          await endSession(session1.id);
          
          const session2 = await startSession(user.id);
          expect(session2.language).toBe(newLanguage);
        }
      ),
      config
    );
  });
});
```

**Custom Generators**:
```typescript
// Generate random users
const userGenerator = () => fc.record({
  userId: fc.uuid(),
  email: fc.emailAddress(),
  warningCount: fc.integer({ min: 0, max: 4 }),
  preferredLanguage: fc.constantFrom('hi-IN', 'en-IN', 'ta-IN'),
  accountStatus: fc.constant('active')
});

// Generate violating content
const violatingContentGenerator = () => fc.record({
  imageData: fc.uint8Array({ minLength: 1000, maxLength: 5000 }),
  violationType: fc.constantFrom('explicit', 'violence', 'hate_speech')
});

// Generate valid textbook images
const textbookImageGenerator = () => fc.record({
  imageData: fc.uint8Array({ minLength: 10000, maxLength: 1000000 }),
  format: fc.constantFrom('jpeg', 'png'),
  hasFormulas: fc.boolean(),
  hasDiagrams: fc.boolean()
});
```

### Integration Testing

Integration tests verify end-to-end flows:
- Complete tutoring session from upload to quiz
- Multi-language session with language switching
- Violation detection and account suspension flow
- Session timeout and recovery

### Performance Testing

Performance tests verify:
- Safety scanning completes within target latency (5 seconds)
- OCR processing completes within reasonable time (10 seconds)
- Voice transcription latency (<2 seconds)
- Concurrent session handling (100+ simultaneous users)

**Note**: Performance tests are separate from property tests and run in staging environment.

### Test Coverage Goals

- Unit test coverage: >80% for business logic
- Property test coverage: All 31 correctness properties
- Integration test coverage: All critical user flows
- Error handling coverage: All error categories

### Continuous Testing

- Run unit tests on every commit
- Run property tests on every PR
- Run integration tests nightly
- Run performance tests weekly in staging
