# Chat App

A fullstack AI chat application with an Angular frontend and a Node.js backend powered by Google Gemini.

---

## Project Structure

```
chat-app-code/
├── angular-code/     # Angular 19 frontend
└── nodejs-code/      # Express 5 backend
```

---

## Backend (Node.js + Express)

### Tech Stack
- Node.js (ESM)
- Express 5
- Google Gemini via `@google/genai`

### Setup

1. Navigate to the backend directory:
   ```bash
   cd nodejs-code
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure environment variables — edit `.env`:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-2.5-flash
   PORT=3000
   ```

### Running

| Command | Description |
|---|---|
| `npm start` | Start the server |
| `npm run dev` | Start with auto-restart on file changes |

Server runs at: `http://localhost:3000`

### API

#### `POST /api/chat`

Send a message and receive a Gemini AI response.

**Request body:**
```json
{ "message": "Hello, how are you?" }
```

**Response:**
```json
{ "reply": "I'm doing great! How can I help you?" }
```

**cURL example:**
```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"Hello, how are you?"}'
```

---

## Frontend (Angular)

### Tech Stack
- Angular 19 (standalone components, signals)
- Tailwind CSS
- Bootstrap Icons

### Setup

1. Navigate to the frontend directory:
   ```bash
   cd angular-code
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running

```bash
npx ng serve
```

App runs at: `http://localhost:4200`

### Environment

The frontend points to the backend via `src/environments/environment.ts`:
```ts
export const environment = {
  serverUrl: 'http://localhost:3000/api',
};
```

---

## Running the Full App

Open two terminals and run both servers:

**Terminal 1 — Backend:**
```bash
cd nodejs-code && npm run dev
```

**Terminal 2 — Frontend:**
```bash
cd angular-code && npx ng serve --open
```

Then open `http://localhost:4200` in your browser.
