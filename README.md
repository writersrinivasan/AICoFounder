# AI Co-Founder Platform

A comprehensive digital startup incubator that automates the startup journey with AI-powered features including idea validation, mentorship, investor matching, and more.

## 🚀 Features

### Core Modules

1. **AI Idea Validation Engine**
   - Market analysis and size estimation
   - Competitor landscape research
   - SWOT analysis
   - Feasibility assessment
   - Actionable recommendations

2. **AI Mentorship System**
   - 24/7 conversational AI mentor
   - Context-aware guidance based on startup stage
   - Strategic frameworks and best practices
   - Action item tracking

3. **Investor Matching**
   - AI-powered investor database
   - Smart matching algorithm
   - Pitch deck analyzer and feedback
   - Introduction facilitation

4. **Progress Tracking & Analytics**
   - Milestone management
   - KPI dashboards
   - Personalized roadmaps
   - Performance insights

## 🛠️ Technology Stack

### Frontend
- **Framework**: Next.js 14+ (React with App Router)
- **Styling**: Tailwind CSS
- **UI Components**: Custom components with Lucide React icons
- **State Management**: React Context + TanStack Query
- **Forms**: React Hook Form + Zod validation

### Backend
- **Framework**: Next.js API Routes
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Authentication**: Supabase Auth
- **File Storage**: Supabase Storage

### AI/ML
- **LLM**: OpenAI GPT-4 API
- **AI Framework**: LangChain
- **Use Cases**:
  - Idea validation
  - Mentorship conversations
  - Pitch deck analysis
  - Investor matching

## 📁 Project Structure

```
ai-cofounder/
├── app/                    # Next.js app directory
│   ├── (auth)/            # Authentication routes
│   ├── (dashboard)/       # Protected dashboard routes
│   ├── api/               # API routes
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Homepage
├── components/            # Reusable React components
│   ├── ui/               # Base UI components
│   └── features/         # Feature-specific components
├── lib/                   # Utility libraries
│   ├── supabase/         # Supabase client configs
│   ├── prisma.ts         # Prisma client
│   ├── openai.ts         # OpenAI configuration
│   └── utils.ts          # Helper functions
├── prisma/               # Database schema and migrations
│   └── schema.prisma     # Prisma schema
└── public/               # Static assets
```

## 🗄️ Database Schema

### Core Models

- **User**: Founder/entrepreneur profiles
- **Startup**: Startup ideas and companies
- **IdeaValidation**: AI-powered idea analysis results
- **MentorshipSession**: AI mentor conversation history
- **PitchDeck**: Pitch deck storage and analysis
- **Investor**: Investor database
- **InvestorMatch**: AI-powered investor matches
- **Milestone**: Progress tracking

## 🚦 Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL database
- Supabase account
- OpenAI API key

### Installation

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Set up environment variables**

   Copy `.env.local.example` to `.env.local` and fill in your credentials:
   ```bash
   cp .env.local.example .env.local
   ```

   Required variables:
   - `NEXT_PUBLIC_SUPABASE_URL`: Your Supabase project URL
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`: Supabase anonymous key
   - `SUPABASE_SERVICE_ROLE_KEY`: Supabase service role key
   - `OPENAI_API_KEY`: Your OpenAI API key
   - `DATABASE_URL`: PostgreSQL connection string

3. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📝 Development Workflow

### Database Changes

1. Update `prisma/schema.prisma`
2. Run `npx prisma generate` to update Prisma Client
3. Run `npx prisma db push` to apply changes to database
4. (Optional) Run `npx prisma migrate dev` for production migrations
