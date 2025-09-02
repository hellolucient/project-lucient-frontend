# Project Lucient Frontend

## Overview
Project Lucient is a comprehensive AI-powered content management and assistant platform that combines automated content aggregation with advanced AI chat capabilities.

## Features
- Automated content aggregation and AI enhancement
- Multi-provider AI chat (Claude, GPT)
- RAG document processing
- Social media automation
- Real-time admin dashboard
- User tier management system

## Tech Stack
- React 18 with TypeScript
- Vite build tool
- Tailwind CSS
- Supabase (auth, database)
- OpenAI API (GPT, DALL-E)
- Anthropic API (Claude)

## Project Structure

The project is organized into two main repositories:

1. **`project-lucient-frontend`**
   - **Description:** Contains the frontend application built with React (using TypeScript and Vite).
   - **Responsibilities:** User interface, presenting the news feed, admin dashboard interactions, AI chat interface, and communication with the backend API.

2. **`project-lucient-backend`**
   - **Description:** Contains the backend API built with Node.js and Express.js, deployed on Railway with automated daily scheduling.
   - **Responsibilities:** Automated daily tasks (Google fetch, email processing, Twitter posting), AI processing (summaries, images), database management (Supabase), comprehensive admin tools, AI chat integration, and real-time status monitoring.

## Key Features

### Content Management
- **Automated News Aggregation:** Regularly scans for new articles based on defined search terms.
- **AI-Generated Summaries:** Provides concise summaries of articles using GPT-3.5-turbo.
- **AI-Generated Images:** Creates unique, relevant images for articles using DALL-E 3.
- **Advanced Admin Dashboard:** A secure area for project administrators with comprehensive management tools.

### AI Assistant Features
- **Multi-Provider Chat:** Support for both Claude and GPT models
- **RAG Document Processing:** Upload and process documents for AI chat context
- **User Tier System:** Different access levels with credit management
- **API Key Management:** Secure storage and management of user API keys

### Admin Tools
- **Manual Article Submission:** Add specific URLs for immediate processing
- **Manual News Fetch:** Trigger individual search queries with real-time progress tracking
- **Full Automation Suite:** Run complete daily automation (Google + Email + Twitter) instantly
- **Database Integrity Checker:** Scan for duplicate URLs with detailed statistics and cleanup guidance
- **Batch AI Updates:** Process articles missing AI images with batch controls
- **Image Regeneration:** Regenerate AI images for specific articles by UUID
- **Real-time Status Updates:** Live progress tracking with success/error states and timestamps

## Setup & Running Locally

1. **Clone Repositories:**
   - `git clone <repository_url_for_frontend>`
   - `git clone <repository_url_for_backend>`

2. **Environment Variables:**
   Create `frontend/.env.local`:
   ```env
   # Supabase
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

   # Backend API
   VITE_BACKEND_URL=http://localhost:3001
   ```

3. **Install Dependencies:**
   - `cd project-lucient-frontend && npm install`
   - `cd ../project-lucient-backend && npm install`

4. **Run Development Servers:**
   - **Backend:** `cd project-lucient-backend && npm run dev`
   - **Frontend:** `cd project-lucient-frontend && npm run dev`

## Key Backend API Endpoints

### Content Management
- `GET /api/latest-news`: Fetches the list of processed news articles for the public feed.
- `POST /api/add-news`: Allows manual submission of a new article URL for processing.
- `POST /api/trigger-fetch`: Triggers the processing of a single search query by its index.
- `POST /api/batch-update-stories`: Processes a batch of stories from the database.
- `POST /api/regenerate-image`: Regenerates the AI image for a specific article identified by its UUID.

### AI Chat
- `POST /api/chat/route.ts`: Claude chat endpoint
- `POST /api/chat/openai/route.ts`: OpenAI chat endpoint
- `POST /api/image/generate`: AI image generation
- `POST /api/documents/upsert`: Document processing for RAG

### User Management
- `GET/POST /api/user-keys`: API key management
- `GET /api/user/profile`: User profile and tier information
- `POST /api/request-invite`: Request access to the platform
- `POST /api/set-password`: Set user password

### Admin
- `POST /api/admin/approve`: Approve user registrations
- `GET /api/admin/invites`: View pending invite requests
- `POST /api/admin/trigger-automation`: Trigger automation processes
- `GET /api/admin/automation-logs`: View automation logs

## Current Production Status

**✅ Frontend Status: FULLY OPERATIONAL**

The admin panel now provides comprehensive tools for:
- **✅ Real-time Automation Control**: Test and monitor backend systems instantly
- **✅ Database Management**: Monitor data integrity with automated duplicate detection
- **✅ Production Monitoring**: Real-time status updates and detailed logging
- **✅ User-friendly Interface**: Beautiful, responsive design with excellent UX
- **✅ AI Chat Integration**: Multi-provider chat interface with RAG support

## Future Considerations

- **Enhanced Analytics Dashboard**: Detailed metrics on article engagement and automation performance
- **Advanced RAG Features**: More sophisticated document processing and retrieval
- **Multi-user Admin System**: Role-based access controls for different admin levels
- **Mobile App**: Native mobile application for on-the-go access 