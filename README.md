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

The screens below follow one project from the first idea to a finished video, in the order the studio works through it.

| | |
|:---:|:---:|
| ![Projects dashboard](docs/screenshots/01-projects-dashboard.png) | ![Script editor](docs/screenshots/02-script-editor.png) |
| **1. Projects dashboard:** every video project with its type (Ramayan katha or bhajan Short), format and current stage. | **2. Hindi script:** the AI drafts a Devanagari script from the topic, and the editor reviews and approves it. |
| ![Scene editor](docs/screenshots/03-scene-editor.png) | ![Narration and music](docs/screenshots/04-narration-music.png) |
| **3. Scenes and visual prompts:** the approved script is split into scenes, each with a prompt for its image or clip. | **4. Narration and music:** voice-over or a licensed music track is added, with the source and licence recorded. |
| ![Timing editor](docs/screenshots/05-timing-editor.png) | ![Assets and crop](docs/screenshots/06-assets-crop.png) |
| **5. Scene timing:** scene lengths are set from the audio itself and can be adjusted by hand. | **6. Visual assets:** images and clips are attached to each scene and cropped to 9:16 or 16:9. |
| ![Render and review](docs/screenshots/07-render-review.png) | ![Publish to YouTube](docs/screenshots/08-publish.png) |
| **7. Render and review:** FFmpeg builds the final video with burned-in Hindi subtitles for a last check. | **8. Publish:** the approved video goes to YouTube as a private draft, ready to schedule. |

> Nothing that costs money (image or clip generation) and nothing public (publishing) happens until it is approved on screen.

## Video Demonstration

### Application walkthrough

A full run through the studio: creating a project, approving the script, adding audio, timing the scenes, rendering and reviewing the result.

<!-- Paste the uploaded video link on the line below -->
https://github.com/USER/REPO/assets/VIDEO-ID

### Sample output: bhajan Short

A 9:16 devotional bhajan Short made entirely in the studio, with lyrics shown on screen.

<!-- Paste the uploaded video link on the line below -->
https://github.com/USER/REPO/assets/VIDEO-ID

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
