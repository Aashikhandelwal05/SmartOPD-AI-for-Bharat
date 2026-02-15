# SmartOPD – AI-Powered Patient Journey Assistant
## Design Document

## System Overview

SmartOPD is a cloud-based AI system that bridges communication gaps in Indian government hospital OPDs. The system captures doctor-patient conversations, translates them in real-time across multiple Indian languages, simplifies medical terminology, and delivers actionable guidance to patients via WhatsApp.

The system operates across three phases of the patient journey:
- **Pre-Visit**: Sends test preparation instructions and appointment reminders
- **During Visit**: Provides real-time translation during consultations
- **Post-Visit**: Delivers medication instructions and follow-up guidance

## Architecture Design

### System Components

```
┌─────────────────┐         ┌──────────────────┐
│  Doctor Device  │         │  Patient Device  │
│ (Tablet/Mobile) │         │    (WhatsApp)    │
└────────┬────────┘         └────────┬─────────┘
         │                           │
         │                           │
    ┌────▼───────────────────────────▼────┐
    │       AWS API Gateway               │
    └────────────┬────────────────────────┘
                 │
    ┌────────────▼────────────────────────┐
    │       AWS Lambda Functions          │
    │  (Orchestration & Business Logic)   │
    └─┬──────┬──────┬──────┬──────┬──────┘
      │      │      │      │      │
      │      │      │      │      │
┌─────▼──┐ ┌▼─────┐ ┌▼────▼───┐ ┌▼──────────┐
│  AWS   │ │ AWS  │ │ Amazon  │ │ WhatsApp  │
│Transcribe│ │Translate│ │ Bedrock │ │Business API│
│(Speech │ │(Multi-│ │  (AI    │ │(Messaging)│
│to Text)│ │lingual│ │Simplify)│ │           │
└────────┘ └──────┘ └─────────┘ └───────────┘
```

### Component Descriptions

**Doctor/Staff Interface**
- Mobile or tablet application for doctors
- Captures audio during consultation
- Displays translated patient responses
- Sends instructions to backend

**Patient Interface**
- WhatsApp-based messaging
- Receives messages in local language
- Voice and text input support
- No app installation required

**AWS API Gateway**
- Entry point for all API requests
- Routes requests to appropriate Lambda functions
- Handles authentication and rate limiting

**AWS Lambda Functions**
- Serverless compute for business logic
- Orchestrates workflow between services
- Processes and routes data
- Manages state and error handling

**AWS Transcribe**
- Converts doctor's speech to text
- Supports multiple Indian languages
- Real-time streaming transcription

**AWS Translate**
- Translates between Indian languages
- Supports Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, etc.
- Bidirectional translation (doctor ↔ patient)

**Amazon Bedrock**
- AI-powered text simplification
- Converts medical jargon to simple language
- Generates patient-friendly instructions
- Contextual understanding of medical terms

**WhatsApp Business API**
- Delivers messages to patients
- Supports text and voice messages
- High reach in Indian population
- Reliable message delivery

## Workflow Design

### Before Visit Workflow

```
1. Patient books appointment (hospital system)
   ↓
2. SmartOPD receives appointment details
   ↓
3. System identifies required tests/preparations
   ↓
4. Amazon Bedrock generates simple instructions
   ↓
5. AWS Translate converts to patient's language
   ↓
6. WhatsApp API sends message to patient
   ↓
7. Patient receives preparation guidance
```

**Example**: Patient booked for blood test → Receives "कृपया खाली पेट आएं। सुबह कुछ न खाएं।" (Please come empty stomach. Don't eat in morning.)

### During Visit Workflow

```
1. Doctor speaks during consultation
   ↓
2. Audio captured by tablet/mobile
   ↓
3. AWS Transcribe converts speech to text
   ↓
4. AWS Translate converts to patient's language
   ↓
5. Translated text displayed on screen
   ↓
6. Patient responds (voice/text)
   ↓
7. Response translated back to doctor's language
   ↓
8. Real-time conversation continues
```

**Example**: Doctor says "Take this medicine twice daily" → Patient sees "இந்த மருந்தை நாளொன்றுக்கு இரண்டு முறை எடுத்துக் கொள்ளுங்கள்" (Tamil)

### After Visit Workflow

```
1. Consultation ends
   ↓
2. Doctor inputs prescription and instructions
   ↓
3. Amazon Bedrock simplifies medical terms
   ↓
4. AWS Translate converts to patient's language
   ↓
5. System generates structured message:
   - Medication schedule
   - Dietary instructions
   - Follow-up date
   - Warning signs to watch
   ↓
6. WhatsApp API delivers to patient
   ↓
7. Patient can ask clarification questions
   ↓
8. AI responds with simple answers
```

## Technology Stack

### Cloud Platform
- **AWS** - Primary cloud infrastructure

### AI/ML Services
- **AWS Transcribe** - Speech-to-text conversion with Indian language support
- **AWS Translate** - Neural machine translation for 10+ Indian languages
- **Amazon Bedrock** - Foundation models for text simplification and conversational AI

### Compute & API
- **AWS Lambda** - Serverless functions for business logic
- **AWS API Gateway** - RESTful API management and routing

### Messaging
- **WhatsApp Business API** - Patient communication channel

### Storage (Minimal)
- **Amazon DynamoDB** - Temporary session data and message logs
- **Amazon S3** - Audio file temporary storage (auto-deleted)

### Monitoring
- **Amazon CloudWatch** - Logging and monitoring
- **AWS X-Ray** - Distributed tracing

## Data Flow

### Real-Time Translation Flow

```
Audio Input (Doctor)
    ↓
[AWS Transcribe]
    ↓
Text (English/Hindi)
    ↓
[AWS Translate]
    ↓
Text (Patient's Language)
    ↓
[Display to Patient]
```

### AI Simplification Flow

```
Medical Prescription
    ↓
[Amazon Bedrock - Prompt Engineering]
"Simplify this for a patient with basic literacy"
    ↓
Simplified Instructions
    ↓
[AWS Translate]
    ↓
Local Language Output
    ↓
[WhatsApp Business API]
    ↓
Patient Receives Message
```

### Example Data Transformation

**Input**: "Administer 500mg Metformin twice daily, post-prandial"

**After Bedrock Simplification**: "Take 1 tablet of diabetes medicine 2 times per day, after eating food"

**After Translation (Hindi)**: "भोजन के बाद दिन में 2 बार डायबिटीज की 1 गोली लें"

## Security and Privacy Considerations

### Data Protection
- No long-term storage of medical conversations
- Audio files deleted immediately after transcription
- Session data retained only for 24 hours
- Patient identifiers anonymized in logs

### Encryption
- End-to-end encryption for WhatsApp messages
- TLS/SSL for all API communications
- Encrypted data in transit and at rest

### Compliance
- Assistive AI only - no medical diagnosis or treatment decisions
- Clear disclaimers about AI limitations
- Human doctor remains primary decision-maker
- Compliance with Indian data protection regulations

### Access Control
- Role-based access for hospital staff
- API authentication using AWS IAM
- Rate limiting to prevent abuse
- Audit logs for all system access

### Ethical AI Usage
- Transparent about AI involvement
- No bias in language translation
- Equal quality across all supported languages
- Patient consent for AI assistance

## Scalability Considerations

### Horizontal Scaling
- Serverless architecture (Lambda) scales automatically
- No server management required
- Pay-per-use pricing model

### Multi-Hospital Support
- Tenant isolation using hospital IDs
- Separate configuration per hospital
- Centralized monitoring dashboard

### Performance Optimization
- Asynchronous processing for non-critical tasks
- Caching for frequently used translations
- Connection pooling for external APIs
- Regional deployment for low latency

### Event-Driven Architecture
- Decoupled components communicate via events
- Easy to add new features without affecting existing system
- Resilient to individual component failures

### Load Management
- Auto-scaling based on request volume
- Queue-based processing for high load
- Graceful degradation if services unavailable
- Circuit breakers for external API calls

### Cost Optimization
- Serverless reduces idle infrastructure costs
- Efficient use of AI services (batch processing where possible)
- Automatic cleanup of temporary data
- Reserved capacity for predictable workloads

## Future Enhancements

- Voice-based patient interface for illiterate users
- Integration with hospital management systems
- Predictive analytics for appointment no-shows
- Multi-modal AI (image analysis for reports)
- Offline mode for areas with poor connectivity
