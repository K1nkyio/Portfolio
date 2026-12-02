# Nicholas Maina | Developer Portfolio

A modern, responsive developer portfolio built to showcase my projects, technical skills, experience, and professional journey.

The application combines a clean user interface with smooth animations, responsive layouts, and a functional contact system powered by a dedicated backend API.

## Tech Stack

**Frontend**
- React 18
- TypeScript
- Vite
- Tailwind CSS 4
- React Router
- Framer Motion
- Radix UI

**Backend**
- Node.js
- Express
- PostgreSQL
- Zod (request validation)
- Rate limiting
- Email notifications (Resend / SMTP)

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- PostgreSQL

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd <project-directory>
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create your environment configuration:

   ```powershell
   Copy-Item .env.example .env
   ```

4. Configure your `.env` file with the required PostgreSQL and email settings.

5. Create the database schema:

   ```powershell
   psql "$env:DATABASE_URL" -f db/schema.sql
   ```

6. Start the development servers:

   ```bash
   npm run dev
   ```

   This starts:
   - Express API: `http://localhost:3001`
   - Vite frontend: `http://localhost:5173`

## Project Configuration

### Portfolio Content

All portfolio content is managed centrally in:

```text
src/data.ts
```

Update this file to modify project details, skills, experience, and other portfolio information.

### Resume

Place your CV in:

```text
public/Nicholas_Maina_Resume.pdf
```

### Profile Image

Replace the existing profile image with your preferred professional photograph:

```text
public/me.jpg
```

### Project Screenshots

Add project screenshots to:

```text
public/shots/
```

Reference each screenshot in `src/data.ts`:

```typescript
image: "/shots/project-name.png"
```

## Environment Variables

The application requires environment variables for database connectivity and contact form notifications.

### Database

Configure your PostgreSQL connection using:

```env
DATABASE_URL=your_postgresql_connection_string
```

### Email Configuration

The contact form supports two email providers.

**Option 1: Resend**

```env
EMAIL_PROVIDER=resend
RESEND_API_KEY=your_resend_api_key
EMAIL_FROM=your_verified_sender_email
CONTACT_TO=your_receiving_email
```

**Option 2: SMTP**

```env
EMAIL_PROVIDER=smtp
SMTP_HOST=your_smtp_host
SMTP_PORT=587
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
EMAIL_FROM=your_sender_email
CONTACT_TO=your_receiving_email
```

Use the appropriate SMTP settings for your email provider.

## Deployment

The application consists of two independently deployable services:

- **Frontend:** React application built with Vite.
- **Backend:** Express API connected to PostgreSQL.

For production deployment:

1. Build and deploy the Vite frontend.
2. Deploy the Express API to a Node.js-compatible hosting provider.
3. Configure the frontend host to proxy `/api/*` requests to the backend API origin.
4. Configure the backend environment variables.
5. Provision a PostgreSQL database.
6. Apply the database schema using `db/schema.sql`.
7. Configure your email provider and verify the sender address.

**Important:** The included `vercel.json` handles client-side routing only. It does not deploy the Express backend. The API must be deployed separately.

## Project Structure

```text
.
├── public/
│   ├── shots/
│   ├── Nicholas_Maina_Resume.pdf
│   └── me.jpg
├── db/
│   └── schema.sql
├── src/
│   └── data.ts
├── .env.example
├── vercel.json
└── package.json
```

## Author

**Nicholas Maina (Nklaus)**

Software Developer | Computer Science Student

I build modern software and web solutions that combine thoughtful engineering, clean interfaces, and practical functionality.

- GitHub: [K1nkyio](https://github.com/K1nkyio)
- Portfolio: [portfolio-nick-tan.vercel.app](https://nicholasmaina.vercel.app/)

---

*Built with React, TypeScript, and a passion for creating useful software.*
