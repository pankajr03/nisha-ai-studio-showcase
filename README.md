# Nisha AI Studio

### AI-Powered End-to-End Video Production & YouTube Automation Platform

## Project Overview

Nisha AI Studio is a custom-built, AI-powered video production application that automates the complete process of creating Hindi devotional YouTube content — from an initial topic to a fully rendered video and private YouTube upload.

The platform integrates generative AI, automated media processing, intelligent scene management, audio synchronization and YouTube APIs into a unified production workflow.

Designed as a single-user, local-first application, it runs on Windows without requiring cloud hosting.

## Project Objectives

- Automate repetitive video production tasks.
- Reduce manual scripting and video editing efforts.
- Integrate multiple AI providers into a single application.
- Maintain human control over content quality and AI expenditure.
- Streamline YouTube content creation and upload.
- Support Hindi-language content production.

## Key Features

### 1. AI-Powered Content Generation

- Automated Hindi script generation.
- AI-generated devotional lyrics.
- Intelligent scene segmentation.
- Automated visual prompt generation.
- Script review and approval workflow.

### 2. AI Image & Video Generation

- OpenAI image generation integration.
- Google Gemini and Veo video generation integration.
- Scene-based media asset management.
- User approval before paid AI generation.
- Configurable daily and monthly AI usage limits.

### 3. Intelligent Audio Processing

- Narration-driven video production.
- Music-driven devotional video production.
- Automated audio transcription.
- Audio-based scene timing.
- Synchronization of visual assets with audio.
- Hindi subtitles and on-screen lyrics.

### 4. Automated Video Rendering

- FFmpeg-based video processing pipeline.
- Automated scene assembly.
- Image and video clip integration.
- Aspect ratio management and media cropping.
- Devanagari subtitle rendering.
- Full HD video output.

Supported video formats:

| Format | Resolution |
|---|---|
| YouTube Shorts | 1080 × 1920 |
| YouTube Long Videos | 1920 × 1080 |

### 5. YouTube Integration

- Google OAuth 2.0 authentication for YouTube.
- Automated private video uploads.
- YouTube playlist integration.
- YouTube Analytics API integration.
- Human-controlled review and publishing workflow.

### 6. Workflow & Project Management

The application implements a server-validated state machine to manage each stage of video production.

Project lifecycle:

**Draft → Script Ready → Script Approved → Audio Ready → Timed → Assets Ready → Rendering → Rendered → Approved**

This architecture enforces valid workflow transitions and prevents premature execution of production stages.

## Application Workflow

1. Enter a video topic.
2. Generate a Hindi script using AI.
3. Generate scenes and visual prompts.
4. Review and approve the content.
5. Prepare narration or music.
6. Generate images and video clips.
7. Calculate scene timing from audio.
8. Render the final video using FFmpeg.
9. Review and approve the rendered video.
10. Upload the video privately to YouTube.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Query |
| Backend | Python 3.13, FastAPI |
| Database | SQLite, SQLModel |
| API Architecture | REST APIs |
| Artificial Intelligence | OpenAI, Google Gemini, Veo |
| Media Processing | FFmpeg, libass |
| Background Processing | In-process job worker |
| Authentication | Google OAuth 2.0 for YouTube |
| External Integrations | YouTube Data API, YouTube Analytics API |
| Automated Testing | Pytest |
| Deployment | Local-first Windows application |

## System Architecture

The application follows a modular architecture with separation between the frontend, backend, AI integrations, media processing and persistent storage.

- **Presentation Layer:** React and TypeScript-based user interface.
- **Application Layer:** FastAPI REST endpoints and business logic.
- **Workflow Engine:** Server-side project lifecycle and state management.
- **AI Integration Layer:** Script, lyrics, transcription, image and video generation.
- **Media Processing Engine:** Audio synchronization, subtitle generation and video rendering.
- **Background Processing:** Execution of long-running production tasks.
- **Data Layer:** Persistent project information and local media storage.
- **Publishing Layer:** YouTube API integration.

## Cost Control & Human Oversight

The application incorporates safeguards for managing AI usage and maintaining content quality.

- Configurable monthly AI expenditure limits.
- Daily image generation limits.
- Daily video clip generation limits.
- Mandatory approval before paid media generation.
- Human review before publishing.
- Feature-specific API credential validation.
- Environment-based credential management.

## Technical Highlights

- Multi-provider generative AI integration.
- End-to-end multimedia production automation.
- Server-enforced workflow state machine.
- Background processing of long-running tasks.
- Audio-driven video timeline generation.
- Automated FFmpeg rendering pipeline.
- Hindi-language and Unicode subtitle support.
- Third-party OAuth and API integration.
- Local-first application architecture.
- Configurable AI expenditure management.

## Testing & Quality Assurance

The project includes automated backend tests using Pytest.

Testing incorporates mocked AI services and lightweight FFmpeg media fixtures, allowing functionality to be validated without consuming paid AI API credits or uploading videos to YouTube.

## Project Screenshots

The screens below follow one bhajan Short from the first idea to a finished video, in the order the studio works through it.

| | |
|:---:|:---:|
| ![Projects dashboard](docs/screenshots/01-projects-dashboard.png) | ![Project workflow](docs/screenshots/02-project-workflow.png) |
| **1. Projects dashboard:** every video is a project, with its type, format, status and the month's AI spend against a budget. | **2. Guided workflow:** each project moves Draft → script → audio → timing → visuals → render → approved. |
| ![Lyrics and Suno prompt](docs/screenshots/03-lyrics-suno-prompt.png) | ![Song timing](docs/screenshots/04-song-timing.png) |
| **3. Lyrics and song prompt:** Hindi lyrics, typed or AI-written, with originality checks and a ready-to-paste Suno song prompt. | **4. Automatic timing:** the song is transcribed and each lyric line is timed to the singing, with manual correction. |
| ![Scene visuals](docs/screenshots/05-scene-visuals.png) | ![Render and quality checks](docs/screenshots/06-render-quality-checks.png) |
| **5. AI scene pictures:** one image per lyric line, with characters kept consistent across every scene. | **6. Render and quality checks:** FFmpeg renders the 1080×1920 Short with Hindi lyrics, then checks codecs, loudness, length and black frames. |
| ![YouTube details](docs/screenshots/07-youtube-details.png) | ![Character library](docs/screenshots/08-character-library.png) |
| **7. Ready for YouTube:** title, description, tags, AI disclosure and a Hindi thumbnail, uploaded only as a private draft after approval. | **8. Character library:** standard looks for Ram, Sita, Hanuman, Shabari and others, reused in every AI picture. |
| ![Channel analytics](docs/screenshots/09-channel-analytics.png) | ![Audit log](docs/screenshots/10-audit-log.png) |
| **9. Channel analytics:** YouTube Studio data turned into a weekly plan and recommendations. | **10. Audit log:** every approval, paid request and upload is recorded in a tamper-evident log. |

> Nothing that costs money (image or clip generation) and nothing public (publishing) happens until it is approved on screen.

## Video Demonstration

### Application walkthrough

A full run through the studio for one bhajan Short: lyrics and song prompt, automatic timing, AI scene pictures, render and quality checks, YouTube details, then the character library, channel analytics and audit log.

<!-- Paste the uploaded video link on the line below -->
https://github.com/user-attachments/assets/SAMPLE-SHORT-VIDEO-ID






### Sample output: bhajan Short

A 9:16 devotional bhajan Short made entirely in the studio, with lyrics shown on screen.


https://github.com/user-attachments/assets/31a9c235-e5fa-4ccf-9dfa-7d70eaff9837

**Workflow shown in the demo**

```
Topic → Hindi script → Scenes & visual prompts → Approval → Narration / Music
      → Images / Clips → Timing from audio → Render → Review → YouTube draft
```


## Project Scope

This project demonstrates practical experience in:

- Full-stack application development.
- Generative AI application development.
- AI workflow orchestration.
- Business process automation.
- Multimedia processing.
- REST API development.
- Third-party API integration.
- Software architecture and workflow design.
- Automated testing.

## Source Code & Confidentiality

This repository serves as a technical project showcase and contains documentation and demonstration materials only.

The application source code is maintained in a separate private repository and is not publicly distributed.

Live application demonstrations can be provided upon request.
