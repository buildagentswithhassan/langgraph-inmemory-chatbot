# LangGraph Memory Chatbot

A conversational AI chatbot built with LangGraph that maintains context through intelligent conversation summarization and in-memory state management.

## Features

- **Smart Memory Management**: Automatically summarizes long conversations while preserving recent messages
- **LangGraph Integration**: Uses StateGraph for conversation flow control
- **Multiple LLM Support**: Compatible with Google Gemini and OpenAI models
- **Gradio Interface**: Simple web UI for chatbot interaction
- **Persistent State**: In-memory conversation state with MemorySaver

## Setup

1. Clone the repository
2. Install dependencies:

   ```bash
   uv sync
   ```

3. Create `.env` file:
   ```
   GOOGLE_API_KEY=your_google_api_key
   LANGSMITH_PROJECT=your_project_name
   LANGSMITH_TRACING=true
   ```

## Usage

Run the Jupyter notebook `main.ipynb` to:

- Initialize the chatbot with your preferred LLM
- Launch the Gradio interface
- Start conversing with intelligent memory management

## How It Works

The chatbot uses a two-node graph:

- **call_model**: Processes user input with conversation summary context
- **summarize_conversation**: Creates/updates conversation summary when message history grows

When conversations exceed a threshold a length of 6 messages, older messages are summarized while keeping the last 2 messages for short-term context.
