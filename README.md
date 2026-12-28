# CodeMind AI 2.0

A coding-focused AI workspace built with HTML, CSS, JavaScript, Node.js, Express, and Groq.

## Core capabilities

- Chat workspace with conversation history stored in the browser
- Server-side Groq integration with configurable primary and fallback models
- Multi-pass answer review: draft generation, quality evaluation, and targeted revision when the evaluator detects meaningful issues
- Coding help for planning, debugging, refactoring, and explaining software
- GitHub App integration for owner-authenticated repository access and reviewed file workflows
- Automatic live web search through Groq's built-in browser search (GPT-OSS 120B)
- Optional Google Programmable Search integration for public Google-indexed results
- Geometry Dash API routes for level details/search, player profiles, daily/weekly levels, and leaderboards through GDBrowser
- Live room and guest-to-owner inbox endpoints
- Essay evaluation endpoint
- Configurable system prompt and model selection through environment variables

## Reliability approach

CodeMind is instructed to break complex tasks into steps, check assumptions and edge cases, distinguish verified information from uncertainty, and avoid claiming tests or actions that did not happen. Its internal answer evaluator checks correctness, task coverage, code safety, API accuracy, and unsupported claims. The evaluator is a quality-control pass, not model training or a benchmark.

## Requirements

- Node.js 20 or newer
- A Groq API key, subject to Groq account eligibility and usage limits

## Run locally

1. Clone this repository.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env`.
4. Add your private key as `GROQ_API_KEY`.
5. Start the server:

   ```bash
   npm start
   ```

6. Open http://localhost:3000.

## Configuration

- `GROQ_API_KEY`: private server-side API key
- `GROQ_MODEL`: primary model (defaults to `openai/gpt-oss-120b`)
- `GROQ_FALLBACK_MODEL`: fallback model
- `GROQ_WEB_SEARCH_MODEL`: GPT-OSS model used for built-in browser search (must support Groq browser search)
- `GOOGLE_CSE_API_KEY`: optional Google Programmable Search API key
- `GOOGLE_CSE_ID`: optional Programmable Search Engine ID (`cx`)
- `PORT`: server port (defaults to `3000`)
- GitHub App and OAuth variables: configure only if using the GitHub integration

See `.env.example` for the basic local configuration. Web search is automatically enabled for requests asking to search, research, look up, or retrieve current information. Groq's built-in browser search is used for those chat requests. The `/api/search` endpoint also uses Google Programmable Search when both Google variables are configured, then falls back to other public search sources. Google access is limited to the public web results exposed by the configured search engine; it is not unrestricted access to Google's private systems or complete index.

### Geometry Dash API

The backend exposes `POST /api/gd` with JSON actions `level` (numeric `id`), `search` (`query`), `profile` (`query`), `daily`, `weekly`, and `leaderboard`. `GET /api/gd/health` lists supported actions. Chat requests also perform matching GDBrowser lookups automatically. GDBrowser is a third-party community API and may be offline or rate-limited; CodeMind retries requests and reports failures rather than making up game data.

## Deployment and security

- Never commit `.env`, API keys, private keys, passwords, or private user data.
- Browser chat history uses localStorage; it is not cloud-synced or encrypted.
- The live room and guest inbox currently use in-memory storage, so their messages are lost when the server restarts and are not shared across multiple server instances.
- Do not deploy as a public multi-user service without persistent storage, authentication and isolation for private data, distributed rate limiting, and abuse protection.
- GitHub Pages cannot run this Node.js backend. Deploy the backend to a Node.js host and configure the frontend to use its URL.

## License

BSD 3-Clause. See [LICENSE](LICENSE).
