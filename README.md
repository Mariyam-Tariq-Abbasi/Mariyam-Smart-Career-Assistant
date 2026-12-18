# Mariyam's Smart Career Assistant

## 1. Project Overview
Mariyam's Smart Career Assistant is an AI-powered task and research assistant developed using Python, LangGraph, LangChain, and Groq. It performs research, calculations, career skill analysis, and note management through multiple integrated tools.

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

The assistant includes the following tools:

1. **Tavily Web Search:** Searches for recent information and AI news.
2. **Wikipedia Search:** Retrieves background information and explanations.
3. **Calculator:** Performs mathematical calculations using safe expression evaluation.
4. **Date & Time:** Provides current date and calculates remaining days in the month.
5. **Notes Manager:** Supports saving, listing, searching, and deleting notes.
6. **Career Skill Gap Analyzer:** Compares existing skills with required skills and identifies missing skills.

## 4. LangGraph Agent Architecture

The project uses a custom `AgentState` containing:
- Messages
- Tool execution step count
- Retry counts
- Pending approval action

The StateGraph contains three nodes:

- **Assistant Node:** Understands user requests and decides whether tools are needed.
- **Tool Execution Node:** Executes selected tools and handles tool results.
- **Approval Node:** Requests user confirmation before saving or deleting notes.

Conditional routing manages the workflow between these nodes.

## 5. Key Features

- Multiple tool calling and tool sequences.
- SQLite-based persistent conversation memory.
- Separate conversation threads using unique thread IDs.
- Human approval before saving or deleting notes.
- Error handling with bounded retries.
- Maximum tool execution step limit.
- Streaming assistant responses.
- Tool execution activity display.
- Persistent note storage using SQLite.

## 6. Human Approval Workflow

The assistant does not directly save or delete notes when approval is required. It first creates a pending action and asks the user for confirmation. The action is executed only after approval.

## 7. Example Challenge

The assistant can complete a multi-step challenge by:

1. Searching for the latest AI news.
2. Explaining Artificial Intelligence using Wikipedia.
3. Finding the remaining days until the end of the month.
4. Calculating the remaining days.
5. Preparing a combined summary.
6. Requesting approval before saving the summary as a note.

## 8. Setup Instructions

1. Open the notebook in Google Colab.
2. Install the required Python dependencies.
3. Add Groq and Tavily API keys to Google Colab Secrets.
4. Run the notebook cells in their correct order.
5. Test the assistant using the example prompts.

**Required API keys:**
- `GROQ_AF` (or the exact secret name configured in the notebook)
- `TAVILY_API_KEY`

Never upload API keys or passwords to GitHub.

## 9. Project File

`Mariyam_Smart_Career_Assistant.ipynb`

## 10. Author

**Mariyam Tariq Abbasi**

GitHub: [Mariyam-Tariq-Abbasi](https://github.com/Mariyam-Tariq-Abbasi)
