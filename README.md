# Sana Farasat Portfolio Agent API

A FastAPI chatbot backend for the **Sana Farasat portfolio** assistant. It uses the **OpenAI Agents SDK** with a **Gemini** model to answer questions about Sana Farasat — her profile, services, expertise, and projects.

## Tech Stack

- **Framework:** FastAPI
- **Agent SDK:** OpenAI Agents SDK (`openai-agents`)
- **Model:** Gemini (`gemini-3.1-flash-lite`) via the Google Gemini OpenAI-compatible endpoint
- **Server:** Uvicorn

## Project Structure

```txt
portfolio-bot-backend/
├── main.py          # FastAPI app, agent definition & /api/chat endpoint
├── connection.py     # Gemini model setup & API key loading
├── requirements.txt  # Python dependencies
├── .env              # Environment variables (GEMINI_API_KEY)
└── README.md
```

## Prerequisites

- Python 3.9+
- A valid **Google Gemini API key**

## Setup

1. **Clone and enter the directory:**

   ```bash
   cd portfolio-bot-backend
   ```

2. **Create a virtual environment and install dependencies:**

   ```bash
   python -m venv venv
   .\venv\Scripts\activate      # Windows
   # source venv/bin/activate   # macOS / Linux

   pip install -r requirements.txt
   ```

3. **Set your Gemini API key:** create a `.env` file in the project root:

   ```env
   GEMINI_API_KEY=YOUR_GOOGLE_API_KEY
   ```

   You can change the model in `connection.py` if needed.

## Run

```bash
python main.py
```

The server starts at **http://localhost:8000** with auto-reload enabled.

## API Endpoints

### 1. Health Check

```http
GET /health
```

**Response:**

```json
{
  "status": "ok",
  "message": "I'm alive and ready!"
}
```

### 2. Chat

```http
POST /api/chat
Content-Type: application/json
```

**Request body:**

```json
{
  "message": "Who is Sana Farasat?"
}
```

**Response:**

```json
{
  "reply": "Sana Farasat is a ..."
}
```

The agent fetches live data from `https://sana-farasat.vercel.app/` via the `portfolio_projects_tool` to answer questions about Sana's projects and work.

## Notes

- CORS is enabled for all origins (`*`) so the frontend can call it from anywhere.
- The agent tool choice is set to `auto`, so the model decides when to fetch the portfolio.
