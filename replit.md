# TradeWise - Trading Journal Application

## Overview

TradeWise is a web-based trading journal application designed specifically for Indian stock market traders. The application enables traders to track their trades, analyze performance metrics, and receive AI-powered insights to improve trading discipline. Built with a mobile-first approach, it emphasizes quick data entry (under 20 seconds per trade) and clear visualization of trading performance compared to market indices like Nifty/Sensex.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React with TypeScript for type-safe component development
- Vite as the build tool and development server
- Wouter for lightweight client-side routing
- Mobile-first responsive design approach

**UI Component Strategy**
- shadcn/ui component library (New York style variant) using Radix UI primitives
- Tailwind CSS for styling with custom design tokens
- Component composition pattern with extensive use of Radix UI for accessible, unstyled primitives
- Custom theme system supporting CSS variables for consistent theming

**State Management**
- TanStack Query (React Query) for server state management
- Custom hooks for authentication state (`useAuth`)
- Form state managed via React Hook Form with Zod validation

**Design System**
- Typography: Inter font family for UI, JetBrains Mono for numerical data
- Spacing based on Tailwind's 4-point grid system
- Inspired by Notion (quick entry), Zerodha Kite (trader familiarity), Robinhood (clean charts)
- Indian market context with INR currency formatting

### Backend Architecture

**Server Framework**
- Express.js with TypeScript
- RESTful API design pattern
- Session-based authentication using Replit Auth (OpenID Connect)

**Database Layer**
- Drizzle ORM for type-safe database operations
- PostgreSQL as the primary database (via Neon serverless)
- Database schema defined in shared TypeScript files for type sharing between client and server

**Authentication Flow**
- Replit Auth integration using OpenID Connect/Passport
- Session management with connect-pg-simple for PostgreSQL-backed sessions
- Middleware-based route protection (`isAuthenticated`)

**API Structure**
- `/api/auth/*` - Authentication endpoints (user info, login/logout)
- `/api/trades` - CRUD operations for trade entries
- `/api/analytics` - Performance metrics and calculations
- `/api/ai-insights/*` - OpenAI-powered trading insights
- `/api/user/*` - User preference management

### Data Architecture

**Core Entities**
1. **Users** - Trader profiles with language preference, default brokerage settings
2. **Trades** - Comprehensive trade records including:
   - Basic trade data (stock, type, quantity, prices)
   - Risk management (stop loss, compliance tracking)
   - Psychological data (emotion, setup tags, strategy)
   - Notes and journal entries
3. **Sessions** - Authentication session storage
4. **Index Data** - Market benchmark data for comparison (Nifty/Sensex)

**Analytics Calculations**
- Performance metrics: Total P&L, win rate, profit factor, average R:R
- Strategy-based analysis: Performance grouped by trading strategy
- Emotion tracking: Distribution and correlation with outcomes
- Risk management: Stop loss compliance and adherence rates
- Equity curve generation for visual performance tracking

### External Dependencies

**Third-Party Services**
1. **OpenAI API (GPT-5)** - Generates contextual trading insights in English and Hindi
   - Equity curve analysis and motivational tips
   - Strategy and emotion pattern recognition
   - Risk management recommendations

2. **Replit Auth** - Authentication provider
   - OpenID Connect implementation
   - User profile management
   - Session handling

3. **Neon Database** - Serverless PostgreSQL hosting
   - Connection pooling via @neondatabase/serverless
   - WebSocket support for serverless environments

**Key Libraries**
- **@json2csv/plainjs** - CSV export functionality for trade data
- **date-fns** - Date manipulation and formatting
- **recharts** - Chart rendering for analytics dashboards
- **zod** - Runtime type validation and schema definition
- **react-hook-form** - Form state management with validation

**Development Tools**
- **drizzle-kit** - Database migrations and schema management
- **esbuild** - Server-side code bundling for production
- **tsx** - TypeScript execution for development server

**Design Assets**
- Google Fonts API for Inter and JetBrains Mono fonts
- Custom stock symbol autocomplete with popular Indian stocks (Nifty 50)