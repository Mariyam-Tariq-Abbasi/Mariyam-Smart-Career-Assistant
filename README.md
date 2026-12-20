# Mariyam's Smart Career Assistant

## 1. Project Overview

Mariyam's Smart Career Assistant is an AI-powered research and task assistant built with Python and LangGraph. It is designed to help with career-related research, information gathering, calculations, skill gap analysis, and note management.

The assistant uses multiple integrated tools to handle tasks step by step, allowing it to search for information, process results, and manage notes while keeping the user involved in important actions.

## 2. Technologies Used

- Python
- LangGraph
- LangChain
- Groq LLM (GPT-OSS-20B)
- Tavily Search API
- Wikipedia API
- SQLite
- Google Colab

## 3. Integrated Tools

The assistant integrates six tools to support different tasks:

1. **Tavily Web Search:** Retrieves recent information, including the latest AI and technology news.
2. **Wikipedia Search:** Provides background information and explanations of different concepts.
3. **Calculator:** Performs mathematical calculations using safe expression evaluation.
4. **Date & Time:** Provides current date and time information and calculates the remaining days in a month.
5. **Notes Manager:** Allows users to save, list, search, and delete notes with an approval process for important actions.
6. **Career Skill Gap Analyzer:** Compares current skills with the skills required for a target role and highlights areas for improvement.

## 4. LangGraph Agent Architecture

The project uses LangGraph's `StateGraph` to manage the assistant's workflow through a custom `AgentState`.

The state maintains:
- Conversation messages
- Tool execution step count
- Retry counts
- Pending approval actions

The workflow consists of three main nodes:

- **Assistant Node:** Processes user requests and determines which tools are needed.
- **Tool Execution Node:** Runs the selected tools and processes their results.
- **Approval Node:** Handles user confirmation before saving or deleting notes.

Conditional routing connects these nodes and allows the assistant to manage multi-step tasks.

## 5. Key Features

- Multi-tool integration and sequential tool execution.
- SQLite-based persistent conversation memory.
- Independent conversations using unique thread IDs.
- User approval before saving or deleting notes.
- Error handling with a limited retry mechanism.
- Maximum tool execution step limit.
- Streaming assistant responses.
- Display of tool execution activity.
- Persistent note storage using SQLite.

## 6. Human Approval Workflow

User confirmation is an important part of the note management process.

Before saving or deleting a note, the assistant creates a pending action and asks the user for approval. The requested action is performed only after the user confirms it.

This helps prevent unintended changes to stored notes.

## 7. Example: Final Combined Challenge

The assistant was tested with a multi-step challenge requiring it to:

1. Search for the latest AI news using Tavily.
2. Explain Artificial Intelligence using Wikipedia.
3. Find the remaining days until the end of the current month.
4. Verify the result using the Calculator.
5. Prepare a combined summary of the findings.
6. Request user approval before saving the summary to the notes database.

The assistant successfully completed the challenge and saved the summary after receiving user approval.

## 8. Setup Instructions

Follow these steps to run the project:

1. Open the project notebook in Google Colab.
2. Install the required Python dependencies.
3. Add the required API keys to Google Colab Secrets.
4. Make sure the secret names match those configured in the notebook.
5. Run the notebook cells in the correct order.
6. Test the assistant using the provided example prompts.

**Required API Keys:**

- `GROQ_AF`
- `TAVILY_API_KEY`

**Note:** Keep your API keys and other sensitive credentials private. Never upload them to GitHub.

## 9. Project File

The repository includes the following notebook:

`Mariyam_Smart_Career_Assistant.ipynb`

It contains the complete implementation, tool integrations, LangGraph workflow, and testing examples.

## 10. Author

**Mariyam Tariq Abbasi**

GitHub: [Mariyam-Tariq-Abbasi](https://github.com/Mariyam-Tariq-Abbasi)
