# Advanced Focus Block Calculator

## Overview

This is a productivity planning web application built with React and Express that helps users create optimized schedules for deep work sessions. The app calculates and visualizes focus blocks based on user preferences like task duration, preferred time slots, and daily availability. It features a Notion-inspired design with dark/light mode support, form validation, schedule visualization, and PDF export functionality.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite for development and build tooling
- **Routing**: Wouter for client-side routing (lightweight React router alternative)
- **State Management**: React hooks with React Query (@tanstack/react-query) for server state management
- **UI Framework**: Radix UI primitives with shadcn/ui components for consistent, accessible interface
- **Styling**: Tailwind CSS with custom design system inspired by Notion/Vercel aesthetics
- **Forms**: React Hook Form with Zod validation for type-safe form handling
- **Animations**: Framer Motion for smooth transitions and micro-interactions

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Database**: PostgreSQL with Drizzle ORM for type-safe database operations
- **Session Storage**: In-memory storage with interface for future database integration
- **API Design**: RESTful API structure with centralized error handling

### Design System
- **Theme System**: CSS variables supporting light/dark modes with automatic preference detection
- **Color Palette**: Neutral-based design with accent colors (primary blue: 217 91% 60%)
- **Typography**: Inter font family with structured font weights and line heights
- **Layout**: Card-based layouts with consistent spacing using Tailwind's spacing scale
- **Components**: Comprehensive UI library including forms, dialogs, tooltips, and data visualization components

### Data Layer
- **Schema Management**: Zod schemas for runtime validation and TypeScript type generation
- **Database Schema**: User management with focus block calculation data models
- **Migration System**: Drizzle Kit for database migrations and schema management

### Core Features
- **Focus Block Calculator**: Algorithm that divides tasks into optimal time blocks based on user preferences
- **Schedule Visualization**: Timeline-based display of focus blocks organized by days
- **PDF Export**: Client-side PDF generation using jsPDF for professional reports
- **Form Validation**: Multi-step validation with real-time feedback
- **Responsive Design**: Mobile-first approach with adaptive layouts

### Development Tools
- **Type Safety**: Full TypeScript coverage across frontend, backend, and shared schemas
- **Code Quality**: ESLint and TypeScript compiler for code validation
- **Build System**: Vite for fast development with hot module replacement
- **Path Resolution**: Absolute imports with @ aliases for cleaner import statements

## External Dependencies

### UI and Styling
- **@radix-ui/***: Comprehensive set of unstyled, accessible UI primitives (accordion, dialog, select, etc.)
- **tailwindcss**: Utility-first CSS framework with PostCSS integration
- **framer-motion**: Animation library for smooth transitions and interactions
- **class-variance-authority**: Utility for creating variant-based component APIs
- **clsx** and **tailwind-merge**: Conditional class name utilities

### Forms and Validation
- **react-hook-form**: Performant form library with minimal re-renders
- **@hookform/resolvers**: Integration layer between React Hook Form and validation libraries
- **zod**: TypeScript-first schema validation library
- **drizzle-zod**: Bridge between Drizzle ORM and Zod for schema consistency

### Database and Backend
- **drizzle-orm**: Lightweight TypeScript ORM with excellent type inference
- **@neondatabase/serverless**: Serverless PostgreSQL driver optimized for edge environments
- **drizzle-kit**: CLI tool for database migrations and introspection
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### Development and Build
- **vite**: Fast build tool with excellent TypeScript and React support
- **@vitejs/plugin-react**: React integration for Vite
- **tsx**: TypeScript execution environment for Node.js development
- **esbuild**: Fast JavaScript bundler for production builds

### PDF and Utilities
- **jspdf**: Client-side PDF generation library
- **date-fns**: Modern date utility library for date formatting and manipulation
- **nanoid**: Secure URL-friendly unique string ID generator
- **wouter**: Minimalist routing library for React applications

### Query and State Management
- **@tanstack/react-query**: Powerful data synchronization library for React
- **cmdk**: Command palette component for enhanced user interactions