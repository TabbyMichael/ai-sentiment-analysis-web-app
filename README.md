# AI Sentiment Analysis Web App

This is a full-stack web application that performs sentiment analysis on text using AI. It consists of a FastAPI backend with a pre-trained transformer model and a Next.js frontend.

## Features

- Real-time sentiment analysis using AI
- RESTful API backend with FastAPI
- Responsive web interface with Next.js
- Docker support for easy deployment
- TypeScript support
- Support for both HuggingFace and OpenAI models

## Tech Stack

- **Backend**: FastAPI, HuggingFace Transformers, PyTorch, OpenAI API
- **Frontend**: Next.js, TypeScript, Tailwind CSS
- **Models**: 
  - CardiffNLP Twitter-RoBERTa-base sentiment model (HuggingFace)
  - GPT-3.5-turbo (OpenAI)
- **Deployment**: Docker

## Prerequisites

- Python 3.8+
- Node.js 16+
- Docker (optional, for containerized deployment)
- API keys for HuggingFace and/or OpenAI (optional)

## Project Structure

```
.
├── backend/                 # Backend API and related files
│   ├── main.py                 # FastAPI backend application
│   ├── requirements.txt        # Python dependencies
│   ├── Dockerfile              # Docker configuration for backend
│   ├── docker-compose.yml      # Docker Compose configuration
│   ├── README.md               # Backend documentation
│   ├── start_backend.sh        # Backend startup script
│   ├── test_backend.py         # Backend testing script
│   ├── .env.example            # Example environment variables
│   └── .gitignore              # Git ignore file
├── frontend/                # Next.js frontend application
│   └── sentiment-analyzer/     # Next.js project
├── sentiment_env/           # Python virtual environment
└── start.sh                 # Main startup script
```

## Setup & Installation

### Backend

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   Then edit the `.env` file and add your API keys.

4. Run the backend server:
   ```bash
   python main.py
   ```
   
   Or using Docker:
   ```bash
   docker-compose up
   ```

The backend will be available at `http://localhost:8001`.

### Frontend

1. Navigate to the frontend directory:
   ```bash
   cd frontend/sentiment-analyzer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run the development server:
   ```bash
   npm run dev
   ```

The frontend will be available at `http://localhost:3000`.

## API Endpoints

- `GET /` - Health check endpoint
- `POST /analyze` - Analyze sentiment of text using HuggingFace model
  - Request body: `{ "text": "Your text here" }`
  - Response: `{ "label": "sentiment_label", "score": 0.95 }`
- `POST /analyze-openai` - Analyze sentiment of text using OpenAI model
  - Request body: `{ "text": "Your text here", "model": "gpt-3.5-turbo" }`
  - Response: `{ "sentiment": "positive", "explanation": "Brief explanation" }`

## Environment Variables

- `HUGGINGFACE_API_TOKEN` - Optional token for HuggingFace API access
- `OPENAI_API_KEY` - Required for OpenAI functionality

The `.env` file is included in `.gitignore` to prevent sensitive information from being committed to version control.

## How It Works

1. The backend uses the HuggingFace `transformers` library to load a pre-trained sentiment analysis model.
2. Optionally, it can also use the OpenAI API for sentiment analysis.
3. The FastAPI server exposes REST endpoints for analyzing text sentiment.
4. The frontend sends user input to the backend API and displays the results.
5. The sentiment analysis models return labels and confidence scores for the input text.

## Customization

You can customize the sentiment analysis model by changing the model identifier in `backend/main.py`:
```python
sentiment_pipeline = pipeline("sentiment-analysis", model="your-model-name")
```

See [HuggingFace Models](https://huggingface.co/models) for available models.# ai-sentiment-analysis-web-app
# ai-sentiment-analysis-web-app
