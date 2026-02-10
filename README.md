# Text Analyzer Azure Function

A serverless Azure Function that analyzes text and stores results in Azure Cosmos DB.

## Features

- Text analysis (word count, character count, sentences, paragraphs, reading time, etc.)
- Persistent storage in Azure Cosmos DB
- Retrieve analysis history

## Prerequisites

- Python 3.9+
- Azure Functions Core Tools
- Azure Cosmos DB account

## Local Setup

1. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Configure environment variables**
   
   Edit `local.settings.json` and add your Cosmos DB connection string:
   ```json
   {
     "IsEncrypted": false,
     "Values": {
       "FUNCTIONS_WORKER_RUNTIME": "python",
       "AzureWebJobsStorage": "UseDevelopmentStorage=true",
       "DATABASE_CONNECTION_STRING": "YOUR_PRIMARY_CONNECTION_KEY"
     }
   }
   ```

3. **Run locally**
   ```bash
   func start
   ```

## API Endpoints

### POST /api/TextAnalyzer
Analyzes text and stores the result.

**Request:**
```bash
curl -X POST http://localhost:7071/api/TextAnalyzer -H "Content-Type: application/json" -d "{\"text\": \"Your text here\"}"
```

**Response:**
```json
{
  "id": "abc123-...",
  "analysis": {
    "wordCount": 3,
    "characterCount": 15,
    ...
  },
  "metadata": {
    "analyzedAt": "2024-01-28T15:30:00",
    "textPreview": "Your text here"
  }
}
```

### GET /api/GetAnalysisHistory
Retrieves all stored analysis records.

**Request:**
```bash
curl http://localhost:7071/api/GetAnalysisHistory
```

**Response:**
```json
{
  "count": 2,
  "results": [
    {
      "id": "abc123-...",
      "analysis": { ... },
      "metadata": { ... }
    }
  ]
}
```

## Database Structure

- **Database:** textAnalyzer
- **Container:** textAnalyzer
- **Partition Key:** /originalText
