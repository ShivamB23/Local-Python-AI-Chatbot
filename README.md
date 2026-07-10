# Local Python AI Chatbot

A simple command-line AI chatbot that runs entirely on your local machine using [Ollama](https://ollama.com/) and [LangChain](https://www.langchain.com/). No API keys, no cloud calls — just a local LLM (Llama 3) answering your questions in the terminal, with conversation history included in every prompt.

## Features

- 🖥️ **Fully local** — powered by Ollama running Llama 3 on your machine
- 💬 **Context-aware** — keeps track of the conversation history and feeds it back into each prompt
- 🔗 **Built with LangChain** — uses `langchain-ollama` and a simple prompt template
- 🪶 **Minimal** — a single script, easy to read and extend

## Prerequisites

- [Python 3.9+](https://www.python.org/downloads/)
- [Ollama](https://ollama.com/download) installed and running locally
- The `llama3` model pulled in Ollama:
  ```bash
  ollama pull llama3
  ```

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ShivamB23/Local-Python-AI-Chatbot.git
   cd Local-Python-AI-Chatbot
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS/Linux
   source venv/bin/activate
   ```

3. Install the required packages:
   ```bash
   pip install langchain-ollama langchain-core
   ```

## Usage

Make sure Ollama is running in the background, then start the chatbot:

```bash
python main.py
```

You'll see a prompt where you can start chatting:

```
Welcome to the AI Chatbot! Type 'exit' to quit.
You: What is the capital of France?
Bot: The capital of France is Paris.
You: exit
```

Type `exit` at any time to end the conversation.

## How It Works

The chatbot uses a LangChain prompt template that includes the running conversation history (`context`) along with each new question. This context is passed to the `llama3` model through `OllamaLLM`, and the model's response is appended back into the history — giving the bot a simple form of memory for the duration of the session.

## Project Structure

```
Local-Python-AI-Chatbot/
├── main.py       # Entry point — handles the chat loop and LangChain pipeline
└── README.md
```


