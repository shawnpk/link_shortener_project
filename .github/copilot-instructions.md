# Copilot Instructions for Link Shortener Project

This file provides coding standards and guidelines for AI assistants working on this project.

## Project Overview

This is a Link Shortener application built with:
- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL with Prisma ORM
- **Frontend**: React with Vite
- **Authentication**: JWT-based authentication
- **Deployment**: Docker containerization

## ⚠️ CRITICAL: Documentation-First Approach

**BEFORE GENERATING ANY CODE, you MUST:**

1. **READ the relevant documentation files** in `/docs` directory
2. **UNDERSTAND the established patterns** and guidelines
3. **FOLLOW the specific instructions** for the feature area you're working on

**DO NOT generate code without first consulting the appropriate documentation file.**

## Quick Reference

For detailed guidelines, refer to the documentation in `/docs` directory. ALWAYS refer to the relevant .md file BEFORE generating any code:

- **[Authentication Guidelines](/docs/authentication.md)** - Clerk integration, route protection and auth patterns
- **[UI Components Guidelines](/docs/ui-components.md)** - shadcn/ui usage, component installation and implementation patterns

## Core Principles

1. **Type Safety**: Use TypeScript types and interfaces consistently
2. **Error Handling**: Always use try-catch blocks and proper error responses
3. **Security First**: Validate all inputs, sanitize outputs, use parameterized queries
4. **RESTful Design**: Follow REST conventions for API endpoints
5. **Code Clarity**: Write self-documenting code with clear variable names
6. **DRY Principle**: Don't repeat yourself - extract reusable logic
7. **Testing**: Write tests for new features and bug fixes

## File Organization

```
backend/
  ├── src/
  │   ├── controllers/    # Request handlers
  │   ├── routes/         # Route definitions
  │   ├── middleware/     # Custom middleware
  │   ├── services/       # Business logic
  │   ├── models/         # Data models (if not using Prisma)
  │   ├── utils/          # Helper functions
  │   └── config/         # Configuration files
  └── prisma/             # Database schema and migrations

frontend/
  ├── src/
  │   ├── components/     # React components
  │   ├── pages/          # Page components
  │   ├── hooks/          # Custom React hooks
  │   ├── services/       # API service layer
  │   ├── utils/          # Helper functions
  │   └── types/          # TypeScript types
