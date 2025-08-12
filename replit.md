# Overview

This is a professional French speech time calculator (TempsParole.fr) built with React, TypeScript, and Express. The application specializes in calculating duration for scripts, voix off, presentations, and speeches in French. Features include SEO-optimized content, professional suggestions, enhanced UI with gradient design, and specialized content types for voice-over work, presentations, podcasts, and training materials.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **UI Library**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: React hooks for local state, TanStack Query for server state
- **Mobile Support**: Responsive design with custom mobile hooks

## Backend Architecture
- **Framework**: Express.js with TypeScript
- **Build System**: ESBuild for production bundling, TSX for development
- **Development Setup**: Vite middleware integration for HMR in development
- **Storage Interface**: Abstracted storage layer with in-memory implementation
- **API Design**: RESTful endpoints with `/api` prefix

## Authentication & User Management
- **Schema**: Drizzle ORM with PostgreSQL schema definitions
- **User Model**: Username/password based authentication structure
- **Session Management**: Connect-pg-simple for PostgreSQL session storage

## Data Storage
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Database**: PostgreSQL (configured for Neon serverless)
- **Migrations**: Drizzle Kit for schema migrations
- **Schema Location**: Shared schema definitions in `/shared/schema.ts`

## Development & Deployment
- **Environment**: Node.js with ES modules
- **Development**: Hot module replacement via Vite
- **Production**: Static file serving with Express
- **Type Safety**: Strict TypeScript configuration across client/server/shared code

## External Dependencies

- **Database**: PostgreSQL via @neondatabase/serverless
- **UI Components**: Radix UI primitives for accessible components
- **Styling**: Tailwind CSS with PostCSS processing
- **Forms**: React Hook Form with Zod validation via @hookform/resolvers
- **Icons**: Lucide React for consistent iconography
- **Date Handling**: date-fns for date manipulation
- **Development Tools**: Replit-specific plugins for development environment integration