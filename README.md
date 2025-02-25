# E-Commerce Chatbot

## Overview
This repository contains an AI-powered chatbot designed for e-commerce applications. The chatbot leverages OpenAI embeddings, Astra DB for data storage, and LangChain for document processing to provide product recommendations and insights based on customer reviews.

## Features
- **Product Review Processing**: Extracts and stores product reviews from e-commerce platforms.
- **AI-Powered Responses**: Uses OpenAI embeddings for intelligent responses.
- **Database Integration**: Stores and retrieves data using Astra DB.
- **FastAPI Backend**: Serves API endpoints for chatbot interaction.

## Tech Stack
- **Python**
- **LangChain**
- **OpenAI API**
- **Astra DB**
- **FastAPI**
- **MongoDB (Optional for local storage)**

## Installation
### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/ecommerce-chatbot.git
cd ecommerce-chatbot
```

### 2. Create a Virtual Environment
```bash
python -m venv botvenv
source botvenv/bin/activate  # On Windows: botvenv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables
Create a `.env` file in the root directory and add the following:
```env
OPENAI_API_KEY = "your-openai-api-key"
ASTRA_DB_API_ENDPOINT = "your-astra-db-endpoint"
ASTRA_DB_APPLICATION_TOKEN = "your-astra-db-application-token"
ASTRA_DB_KEYSPACE = "your-keyspace-name"
```

### 5. Run Data Ingestion
```bash
python ecommerce_bot/ingest.py
```

### 6. Start the API Server
```bash
uvicorn ecommerce_bot.api:app --reload
```

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/query` | Sends a user query to the chatbot |
| `GET`  | `/products` | Retrieves stored product data |

## Future Improvements
- Add real-time scraping for product updates.
- Implement multi-language support.
- Improve response generation using fine-tuned models.

## License
This project is licensed under the MIT License. Feel free to modify and use it in your projects!

