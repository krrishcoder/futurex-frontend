# FutureX Frontend

React + Vite frontend for the FutureX idea feasibility workflow.

The app lets users:

- submit a startup idea for feasibility analysis
- answer follow-up clarification questions
- review the generated report
- ask Q&A follow-up questions on the same conversation

## Backend

The frontend is configured to use this hosted backend by default:

`https://krrishbabu-futurex-aii.hf.space`

API requests are sent to:

- `/api/chat`
- `/api/qa`
- `/api/qa/graph`

## Environment Variable

You can override the backend URL with a Vite environment variable:

```env
VITE_API_BASE_URL=https://krrishbabu-futurex-aii.hf.space
```

If `VITE_API_BASE_URL` is not set, the app falls back to the Hugging Face Space URL above.

## Local Development

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Create a `.env` file if you want to point the frontend at a different backend:

```env
VITE_API_BASE_URL=https://your-backend-url
```

## Production Build

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```
