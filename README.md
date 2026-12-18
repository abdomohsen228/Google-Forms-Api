# Google Forms API

A RESTful backend API inspired by Google Forms, built with **NestJS**, **TypeScript**, and **MongoDB (Mongoose)**. It supports user authentication, dynamic form creation with multiple question types, public form submissions, and paginated response retrieval.

---

## Table of Contents

- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Application](#running-the-application)
  - [Running Tests](#running-tests)
- [API Reference](#api-reference)
  - [Health / Root](#health--root)
  - [Authentication (`/auth`)](#authentication-auth)
  - [Forms (`/form`)](#forms-form)
  - [Submissions (`/forms`)](#submissions-forms)
- [Supported Question Types & Settings](#supported-question-types--settings)
- [Validation, Security & Rate Limiting](#validation-security--rate-limiting)
- [Known Codebase Quirks](#known-codebase-quirks)

---

## Tech Stack

- **Framework:** NestJS `^11.0.1` (Express platform)
- **Language:** TypeScript `^5.7.3`
- **Database:** MongoDB with Mongoose (`@nestjs/mongoose`, `mongoose ^8.13.2`)
- **Authentication:** JWT (`@nestjs/jwt`, `jsonwebtoken`) & `bcrypt`
- **Validation:** `class-validator` & `class-transformer`
- **Rate Limiting:** `@nestjs/throttler`
- **ID Generation:** `nanoid` (10-character shareable form IDs)

---

## Features

| Area | Capabilities |
| :--- | :--- |
| **Auth** | Email/password registration and login with `bcrypt` hashing and JWT Bearer authentication (`AuthGuard`) |
| **Users** | Mongoose `User` schema (`email`, `username`, `passwordHash`) |
| **Forms** | Create, list (paginated), retrieve by `GeneratedFormId`, update, and delete forms |
| **Questions** | 7 question types (`short_text`, `paragraph`, `multiple_choice`, `checkboxes`, `dropdown`, `file_upload`, `date`), required flag, options, and settings schema |
| **Submissions** | Public form submission, duplicate-email guard, Base64 file upload support, and owner-only paginated submission retrieval |
| **API & Ops** | Global `ValidationPipe`, CORS enabled, and multi-tier rate limiting via `@nestjs/throttler` |

---

## Project Structure

```text
src/
├── config/
│   ├── errorMessages.json         # Centralized error message strings
│   └── successMessages.json       # Centralized success message strings
├── database/
│   ├── enums/
│   │   └── questoinType.enum.ts   # QuestionType enum (7 supported types)
│   └── schemas/
│       ├── form.schema.ts         # Form, embedded Question & Submission schemas
│       └── user.schema.ts         # User schema
├── decorators/
│   ├── currentPayload.ts          # @CurrentUser() parameter decorator
│   └── jwtPayload.ts              # JWT payload type definition
├── modules/
│   ├── auth/
│   │   ├── dtos/                  # Login & Register request/response DTOs
│   │   ├── guards/auth.guards.ts  # Bearer JWT AuthGuard
│   │   ├── auth.controller.ts     # /auth endpoints
│   │   ├── auth.module.ts
│   │   └── auth.service.ts
│   ├── form/
│   │   ├── createForm/            # Form CRUD controller & service (/form)
│   │   ├── submitForm/            # Submission controller & service (/forms)
│   │   ├── dtos/                  # Create/Update form & submission DTOs
│   │   └── form.module.ts
│   └── user/
│       └── user.module.ts         # Placeholder module for future user features
├── app.controller.ts
├── app.module.ts                  # Config, Mongoose, ThrottlerGuard setup
├── app.service.ts
└── main.ts                        # Bootstrap, CORS, global ValidationPipe
```

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ or v22+ recommended)
- **npm**
- **MongoDB** instance (local or MongoDB Atlas)

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root (used when `NODE_ENV !== 'production'`):

```env
PORT=3000
NODE_ENV=development
DATABASE_URL=mongodb://localhost:27017/google-forms-api
JWT_SECRET=your_super_secret_jwt_key
JWT_EXPIRES_IN=1h
```

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `DATABASE_URL` | Yes | — | MongoDB connection URI (app throws on startup if missing) |
| `JWT_SECRET` | Yes | `'default_secret_key'` (fallback in `AuthService`) | Secret key used to sign and verify JWT tokens |
| `JWT_EXPIRES_IN` | No | `1h` | JWT token expiration string |
| `PORT` | No | `3000` | HTTP server port |
| `NODE_ENV` | No | — | Loads `.env` automatically unless set to `production` |

### Running the Application

```bash
# Development
npm run start

# Watch mode
npm run start:dev

# Debug mode
npm run start:debug

# Production build & run
npm run build
npm run start:prod
```

### Running Tests & Linting

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov

# Lint & Format
npm run lint
npm run format
```

---

## API Reference

Protected endpoints require the header:

```http
Authorization: Bearer <jwt_token>
```

### Health / Root

| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/` | No | Returns `"Hello World!"` |

---

### Authentication (`/auth`)

> Rate limiting is currently skipped on `/auth` via `@SkipThrottle()`.

#### `POST /auth/register`

Registers a new user. Password must meet `class-validator` `@IsStrongPassword()` criteria (at least 8 characters, 1 lowercase, 1 uppercase, 1 number, 1 symbol).

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "StrongPassword!123"
}
```

**Response (`201 Created`):**
```json
{
  "message": "Registration successful",
  "user": {
    "email": "user@example.com"
  }
}
```

#### `POST /auth/login`

Authenticates a user and returns a JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "StrongPassword!123"
}
```

**Response (`200 OK`):**
```json
{
  "message": "Login successful",
  "token": "<jwt_token>",
  "user": {
    "email": "user@example.com"
  }
}
```

---

### Forms (`/form`)

#### `POST /form` 🔒

Creates a new form owned by the authenticated user and generates a 10-character `GeneratedFormId`. Automatically prepends a required `short_text` email question at `order: 0`, followed by your questions starting at `order: 1`.

**Request Body:**
```json
{
  "title": "Customer Feedback Survey",
  "description": "Tell us about your experience.",
  "isPublic": true,
  "questions": [
    {
      "type": "short_text",
      "QuestionTitle": "What is your full name?",
      "isRequired": true,
      "settings": {
        "maxLength": 100
      }
    },
    {
      "type": "multiple_choice",
      "QuestionTitle": "How satisfied are you?",
      "isRequired": true,
      "options": ["Very Satisfied", "Satisfied", "Neutral", "Unsatisfied"]
    },
    {
      "type": "file_upload",
      "QuestionTitle": "Attach a screenshot (optional)",
      "isRequired": false,
      "settings": {
        "allowedFileTypes": ["image/png", "image/jpeg"],
        "maxFileSizeMB": 5
      }
    }
  ]
}
```

**Response (`201 Created`):**
```json
{
  "message": "Form created successfully",
  "GeneratedFormId": "V1StGXR8_Z",
  "form": { "...": "..." }
}
```

#### `GET /form` 🔒

Returns paginated forms owned by the authenticated user.

- **Query Parameters:** `page` (default: `1`), `limit` (default: `2`)

**Response (`200 OK`):**
```json
{
  "forms": [],
  "page": 1,
  "limit": 2,
  "totalForms": 5,
  "totalPages": 3
}
```

#### `GET /form/:formId`

Retrieves a form by its `GeneratedFormId`.

- **Path Parameter:** `formId` — The 10-character `GeneratedFormId`

#### `PATCH /form/:formId` 🔒

Updates an existing form (owner-only). Accepts optional `title`, `description`, `isPublic`, and `questions`.

#### `DELETE /form/:formId` 🔒

Deletes a form (owner-only).

**Response (`200 OK`):**
```json
{
  "message": "Form deleted successfully"
}
```

---

### Submissions (`/forms`)

#### `POST /forms/:formId/submit`

Submits answers to a form.

- **Email Requirement:** `answers[0].answerText` is treated as the respondent's email (`submittedBy`) and is required.
- **Duplicate Prevention:** Rejects submissions if the same email (case-insensitive) has already submitted to that form.
- **Required Validation:** Validates that every question with `isRequired: true` has a corresponding non-empty `answerText`, `answerOptions`, or `file`.

**Request Body:**
```json
{
  "answers": [
    {
      "questionId": "665f1a2b3c4d5e6f7a8b9c01",
      "answerText": "respondent@example.com"
    },
    {
      "questionId": "665f1a2b3c4d5e6f7a8b9c02",
      "answerText": "Jane Doe"
    },
    {
      "questionId": "665f1a2b3c4d5e6f7a8b9c03",
      "answerOptions": ["Very Satisfied"]
    },
    {
      "questionId": "665f1a2b3c4d5e6f7a8b9c04",
      "file": {
        "data": "<base64-encoded-string>",
        "name": "screenshot.png",
        "type": "image/png"
      }
    }
  ]
}
```

**Response (`201 Created`):**
```json
{
  "message": "Form submitted successfully",
  "formId": "V1StGXR8_Z"
}
```

#### `GET /forms/:formId/all-submission` 🔒

Returns paginated submissions for a form (owner-only).

- **Query Parameters:** `page` (default: `1`), `limit` (default: `2`)

**Response (`200 OK`):**
```json
{
  "submissions": [
    {
      "submittedBy": "respondent@example.com",
      "submittedAt": "2026-12-18T22:00:00.000Z",
      "answers": [
        {
          "questionId": "665f1a2b3c4d5e6f7a8b9c01",
          "answerText": "respondent@example.com"
        }
      ]
    }
  ],
  "page": 1,
  "limit": 2,
  "totalSubmissions": 1,
  "totalPages": 1
}
```

---

## Supported Question Types & Settings

Defined in `QuestionType` (`src/database/enums/questoinType.enum.ts`):

| Enum Key | Value | Typical Answer Field | Relevant `settings` Keys |
| :--- | :--- | :--- | :--- |
| `SHORT_TEXT` | `short_text` | `answerText` | `maxLength` |
| `PARAGRAPH` | `paragraph` | `answerText` | `maxLength` |
| `MULTIPLE_CHOICE` | `multiple_choice` | `answerOptions` | — (`options` array on question) |
| `CHECKBOXES` | `checkboxes` | `answerOptions` | — (`options` array on question) |
| `DROPDOWN` | `dropdown` | `answerOptions` | — (`options` array on question) |
| `FILE_UPLOAD` | `file_upload` | `file` (`{ data, name, type }`) | `allowedFileTypes`, `maxFileSizeMB` |
| `DATE` | `date` | `answerText` | `minDate`, `maxDate` |

---

## Validation, Security & Rate Limiting

- **Global Validation Pipe:** `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true` (unknown properties are rejected with `400 Bad Request`).
- **CORS:** Enabled globally with `origin: '*'` and methods `GET,HEAD,PUT,PATCH,POST,DELETE`.
- **Global Throttling (`ThrottlerGuard`):**
  - `short`: 3 requests per 1 second
  - `medium`: 20 requests per 10 seconds
  - `long`: 100 requests per 60 seconds
  - Custom `@Throttle` limits on `POST /form` and `GET /form/:formId`; `@SkipThrottle()` on `/auth`.

---

## Known Codebase Quirks

If you are working directly with the current implementation, keep these behaviors in mind:

1. **Public Form Responses Leak Submissions:** `GET /form/:formId` currently returns the full Mongoose `Form` document (which includes the embedded `submissions` array) without checking ownership or `isPublic`.
2. **Positional Email Assumption:** `POST /forms/:formId/submit` expects `answers[0].answerText` to contain the respondent's email, matching the auto-generated `order: 0` question created in `FormService.createForm()`.
3. **Query Parameter Types:** `page` and `limit` in `GET /form` and `GET /forms/:formId/all-submission` are not transformed via `ParseIntPipe`, and `GET /form` throws `404 Not Found` when a user has zero forms.
4. **Route Naming Split:** Form CRUD routes are mounted under `/form`, while submission routes are mounted under `/forms`.
