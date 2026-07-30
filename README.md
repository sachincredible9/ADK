# Antigravity Agent Development Kit (ADK) Project

This repository contains a scaffolded AI agent named `my_agent` built using Google's **Agent Development Kit (ADK)**. 

## Project Structure

```
ADK/
├── .venv/                  # Python virtual environment (git-ignored)
├── my_agent/               # Agent source package
│   ├── .env                # Local environment variables & API keys
│   ├── __init__.py         # Python package initialization
│   └── agent.py            # Main agent configuration & tools
└── README.md               # Project documentation & run guide
```

---

## Prerequisites

- **Python 3.9+** (Python 3.10+ is recommended if using Model Context Protocol (MCP) features).
- **Google Gemini API Key** (Get one from [Google AI Studio](https://aistudio.google.com/app/api-keys)).

---

## Initial Setup & Installation

If setting up this workspace on a new terminal session or machine, run these steps to configure the environment:

1. **Create the Python Virtual Environment:**
   ```bash
   python3 -m venv .venv
   ```

2. **Activate the Environment:**
   - **macOS / Linux:**
     ```bash
     source .venv/bin/activate
     ```
   - **Windows:**
     ```cmd
     .venv\Scripts\activate
     ```

3. **Install the Google ADK CLI Package:**
   ```bash
   pip install --upgrade pip google-adk
   ```

---

## Configuration & Customization

### 1. API Key Setup
Before running the agent, edit the [my_agent/.env](file:///Users/sachin/Desktop/Per_data/Pers/ADK/my_agent/.env) file to configure your Google AI credentials:
```env
GOOGLE_GENAI_USE_VERTEXAI=0
GOOGLE_API_KEY=your_actual_gemini_api_key_here
```

### 2. Agent Code
The main entry point for the agent's logic is [my_agent/agent.py](file:///Users/sachin/Desktop/Per_data/Pers/ADK/my_agent/agent.py). It defines:
- **Model Choice:** Configured to `gemini-3.5-flash-lite` (supports free-tier quota limits).
- **Instruction / Persona:** Instructs the assistant on its behavior and persona.
- **Custom Tools:** A mock tool `get_current_time` is registered as a Python function, allowing the agent to fetch local times for specified cities.

```python
from google.adk.agents.llm_agent import Agent

# Mock tool implementation
def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city."""
    return {"status": "success", "city": city, "time": "10:30 AM"}

root_agent = Agent(
    model='gemini-3.5-flash-lite',
    name='root_agent',
    description="Tells the current time in a specified city.",
    instruction="You are a helpful assistant that tells the current time in cities. Use the 'get_current_time' tool for this purpose.",
    tools=[get_current_time],
)
```

---

## Running the Agent

With your virtual environment active, run the agent interactively from the project root:

```bash
adk run my_agent
```

You will see an interactive prompt:
```
Running agent root_agent, type exit to exit.
[user]: 
```

### Example Test Interaction
```
[user]: what time is it in London?
[root_agent]: The current time in London is 10:30 AM.
[user]: exit
```
