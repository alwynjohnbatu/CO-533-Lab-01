# CO 533: Lab 01 - LLM API Fundamentals

This repository contains the first guided laboratory activity for the Artificial and Computational Intelligence Algorithms course. It focuses on local-first deployments of Large Language Models (LLMs) and programmatic interaction using the OpenAI SDK wrapper.

## Learning Objectives
1. Connect to a local open-source LLM via Ollama.
2. Structure API payloads using system, user, and assistant roles.
3. Engineer a stateful, multi-turn conversation loop to provide an otherwise stateless API with "memory."

## Setup Instructions
To run this laboratory on your local machine, follow these steps:

1. **Install Ollama:** Download and install [Ollama](https://ollama.com/).
2. **Pull the Model:** Open your terminal and run `ollama pull qwen3:8b`.
3. **Clone the Repository:** Clone this folder to your local machine.
4. **Install Dependencies:** Run `pip install -r requirements.txt`.
5. **Configure Environment:** Rename `.env.example` to `.env`. (Adding an OpenAI API key is optional).
6. **Launch:** Open `01_openai_and_local_ollama.ipynb` in Visual Studio Code or Jupyter and run the cells.

## Core Exercise: The 3-Turn Memory Loop
Because the API is stateless by design, this exercise requires manually appending the assistant's previous replies to a continuous message array to maintain context.

**Expected Output Example:**
![Lab 01 Execution Screenshot](assets/lab01_multiturn_output.png)