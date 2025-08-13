# PDF Research Assistant

A simple tool that lets you upload PDF documents and ask questions about them. The AI reads your documents and gives you answers based on what's actually in the files. 

## How It Works

This project uses something called RAG (Retrieval-Augmented Generation).

1. **You upload a PDF** - The system breaks it into small chunks
2. **Each chunk gets converted** into numbers (embeddings) that represent the meaning
3. **When you ask a question** - It finds the most relevant chunks
4. **The AI reads those chunks** and gives you an answer


## What's Under the Hood

### The Tech Stack
- **LangChain**: Handles loading and splitting PDF files
- **ChromaDB**: Stores all the document chunks and their embeddings
- **Google Gemini**: The AI that actually answers your questions
- **LangGraph**: Manages the workflow (like a flowchart for the AI)
- **Gradio**: Creates the web interface you interact with

### The Workflow

Here's what happens when you ask a question:

```
Your Question → Check if documents exist → Find relevant chunks → Generate answer → Show result
```

1. **Document Check**: First, it makes sure you've actually uploaded some PDFs
2. **Retrieval**: It searches through all your document chunks to find the 5 most relevant ones
3. **Generation**: It sends those chunks plus your question to Google's Gemini AI
4. **Response**: You get an answer with references to which documents it came from

### The Code Structure

The whole thing is built around one main class called `ResearchAgent`. It's like the brain that coordinates everything:

- **Initialization**: Sets up connections to ChromaDB and Google's AI
- **PDF Processing**: Breaks documents into chunks and stores them
- **Question Answering**: Runs the search and generation workflow
- **State Management**: Keeps track of what documents you've uploaded

## Key Features

- **Document Memory**: Once you upload a PDF, it stays in the system until you delete the database
- **Source Citations**: Every answer tells you which document and page it came from
- **Chunk-based Search**: Instead of searching whole documents, it finds the exact paragraphs that matter
- **Conversation History**: Your chat history stays during the session

## Technical Details

### Document Processing
- PDFs get split into 1024-character chunks with 200-character overlap
- This overlap ensures we don't lose context at chunk boundaries
- Each chunk gets its own embedding (mathematical representation)

### Vector Search
- Your question also gets converted to an embedding
- The system finds chunks with similar embeddings (meaning)
- Top 5 most similar chunks get sent to the AI

### AI Generation
- Uses Google's Gemini-1.5-Flash model (fast and good quality)
- Temperature set to 0.1 (makes answers more focused and consistent)
- Includes system prompt telling it to only use provided context

## Setup Requirements

You need a Google AI API key to make this work. The system uses:
- `text-embedding-004` for converting text to numbers
- `gemini-1.5-flash` for generating answers

## Limitations

- Only works with PDF files (for now)
- Answers are limited by what's actually in your documents
- Each question searches independently (no memory of previous questions)
- Requires internet connection for Google's AI services

## Why This Approach Works

1. **Grounded Answers**: Every response is based on your actual documents
2. **Transparent Sources**: You can see exactly where each answer came from  
3. **Customizable**: Works with any PDF content you throw at it
4. **No Hallucination**: If it's not in your docs, it won't make up an answer

The whole thing runs in Google Colab, so you don't need to install anything locally. Just run the code blocks in order and start chatting with your documents!
