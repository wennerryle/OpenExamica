## OpenExamica

### Project Description

Develop a web service that accepts educational video or audio content and automatically generates a test (quiz) from it with various types of questions, suitable for export to popular testing systems and LMS platforms.

The main goal is to reduce the time required for teachers and corporate trainers to prepare assessment materials.

---

### Core Functionality

#### Content Handling

- Upload video files in MP4, MOV, and AVI formats, and audio files in MP3 and WAV
- Insert a YouTube link and import the track for analysis
- Set limits on file size and duration (configurable, e.g., up to 2 hours and 2–4 GB)

#### Processing and AI Analysis

- Automatic transcription of audio to text with support for Russian and English (extendable language list)
- Segmentation of transcript into meaningful sections (topics, subtopics, fragments with timestamps)
- Text analysis using NLP models to detect:
  - key concepts and terminology
  - facts, definitions, cause-and-effect relations
  - potential “knowledge check” points

#### Test Generation

- Automatic creation of questions of the following types:
  - single-choice (multiple choice)
  - true/false
  - fill-in-the-blank
  - short open-ended answer
- Each question is linked to a timestamp in the source video for quick review
- Automatic generation of:
  - the correct answer
  - 2–4 distractor options
  - an approximate difficulty estimate

#### User Configuration

- Ability to set generation parameters before processing:
  - target language of questions
  - approximate number of questions or density (e.g., 1 question per 3–5 minutes of video)
  - preferred question type (only multiple choice, only true/false, etc.)
- Test editor allowing:
  - viewing the list of questions
  - editing wording and answers
  - manually deleting/adding questions
  - adjusting question scores

#### Export and Integrations

- Export generated tests to:
  - Google Forms
  - Quizlet
  - Canvas LMS
  - a formatted PDF file
- Export format must correctly display:
  - question types
  - answer options
  - correct answer markings

#### Users and Access

- Roles:
  - Guest (demo: limited video duration and number of questions)
  - Registered user (personal account, test history)
  - Administrator (user, limit, and pricing management)
- History storage: list of processed videos, generated tests, and generation parameters

---

### Non‑Functional Requirements

#### Technologies (example stack)

- **Backend:** any modern framework (e.g., Node.js, Python/Django/FastAPI) with integration of external AI APIs or in-house models
- **Frontend:** SPA (React/Vue/Angular) with a user-friendly test editor
- **Storage:** database for users and tests; object storage for video files

#### Performance

- Processing of a 60‑minute video should take no longer than 3–5 minutes under normal load
- Support for simultaneous processing of at least _N_ files (value to be defined separately based on infrastructure)

#### Quality and UX

- Interface available in English & Russian (other languages will be added later)
- Simple step-by-step process: Upload → Processing → Review/Edit → Export

---

### Security and Limitations

- Authentication via email/password or OAuth (Google, etc.)
- Usage limits (minutes of processing per month, number of exports) based on pricing plans
- Option to permanently delete uploaded videos upon user request (GDPR compliance)

---

### Development Stages

1. **Analysis and Requirements Refinement** (including selection of AI providers for transcription and question generation)
2. **Architecture Design and Interface Prototype**
3. **Implementation:**
   - video upload and storage module
   - transcription module
   - NLP and question generation module
   - test editor and export
4. **Testing** (transcription quality, question relevance, performance testing)
5. **Pilot Launch**, feedback collection from educators, AI logic refinement
