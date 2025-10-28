# Git Commit Message Generator Agent

An intelligent AI agent that automatically analyzes git changes and generates meaningful commit messages following your custom format preferences.

## 📋 Problem Statement

Writing good commit messages is time-consuming and often inconsistent across teams. Developers face several challenges:

1. **Manual Analysis**: Reviewing multiple file changes to understand what actually happened
2. **Inconsistent Formats**: Different team members follow different commit message conventions
3. **Cognitive Load**: Context switching between coding and articulating changes in natural language
4. **Multiple File Changes**: Summarizing changes across multiple files into one coherent message
5. **Format Compliance**: Ensuring messages follow team/project-specific formats (conventional commits, ticket numbers, etc.)

## 💡 Solution

This project implements an **autonomous AI agent** using the GAME (Goals, Actions, Memory, Environment) framework that:

- ✅ **Automatically analyzes** git diffs (both staged and unstaged changes)
- ✅ **Detects changes** across multiple files (functions added/removed, variables changed, line counts)
- ✅ **Generates commit messages** following ANY user-defined format
- ✅ **Handles complex scenarios** like multiple files, mixed operations (add/delete/modify)
- ✅ **Adapts to rate limits** with automatic retry and model fallback

## 🚀 How It Works

### User Input
User provides their preferred commit message format in natural language:
```
Examples:
- "Branch name : Action (Add/Modify/Delete) : Filename : message"
- "feat: description"
- "18304 : Branch ; Message"
- "[Action] description"
```

### Agent Workflow

```mermaid
graph TD
    A[User Input: Format Preference] --> B[Agent Initializes with Goals]
    B --> C[Step 1: Get Staged Diff]
    C --> D[Analyze Staged Changes Internally]
    D --> E[Step 2: Get Unstaged Diff]
    E --> F[Analyze Unstaged Changes Internally]
    F --> G[Step 3: Get Branch Name]
    G --> H[Step 4: Generate Commit Messages]
    H --> I{Format Matches User Input?}
    I -->|Yes| J[Provide Final Messages]
    I -->|No| H
    J --> K[Display Results]
```

### Detailed Process

1. **Initialization**
   - User provides format preference
   - Agent parses format to detect placeholders (Branch, Message, Action, etc.)
   - Goals are constructed with explicit instructions

2. **Data Gathering (Tools Execution)**
   - **get_staged_diff()**: Retrieves staged changes and auto-analyzes them
   - **get_unstaged_diff()**: Retrieves unstaged changes and auto-analyzes them
   - **get_branch_name()**: Gets current git branch

3. **Analysis Phase (Internal - No LLM)**
   - Parses git diff line by line
   - Tracks changes per file:
     - Functions added/removed
     - Variables changed
     - Line additions/deletions
   - Creates comprehensive summary

4. **Message Generation (LLM)**
   - Reviews all analysis results from memory
   - Applies user's format template
   - Generates concise messages (max 30 words)

5. **Termination**
   - **provide_commit_messages()**: Final action with both staged and unstaged messages

## 🧠 Key Concepts Used

### 1. **GAME Framework (Agentic AI Pattern)**

The project implements a complete autonomous agent architecture:

- **Goals (G)**: High-level objectives that guide agent behavior
  - Follow user's format exactly
  - Analyze all changes comprehensively
  - Generate concise, meaningful messages

- **Actions (A)**: Tools the agent can execute
  - `get_staged_diff()` - Git operations
  - `get_unstaged_diff()` - Git operations
  - `get_branch_name()` - Context gathering
  - `provide_commit_messages()` - Terminal action

- **Memory (M)**: Conversation history and context
  - Stores tool results
  - Maintains conversation flow
  - Enables multi-turn reasoning

- **Environment (E)**: Execution context
  - Executes actions safely
  - Returns structured results
  - Handles errors gracefully

### 2. **Tool Registration Pattern**

Uses Python decorators for dynamic tool discovery:

```python
@register_tool(tags=["git_operations"], terminal=False)
def get_staged_diff() -> str:
    # Tool implementation
```

**Benefits:**
- Modular tool addition/removal
- Automatic parameter schema generation
- Tag-based filtering
- Separation of concerns

### 3. **Function Calling (Tool Use)**

Implements OpenAI-style function calling:
- LLM decides which tool to call
- Tools return structured JSON
- Results stored in memory
- Agent makes next decision based on results

### 4. **Prompt Engineering**

Strategic prompt design:
- System prompts encode goals and constraints
- Few-shot examples demonstrate correct behavior
- Dynamic format guidance based on user input
- Explicit success/failure examples

### 5. **Error Handling & Resilience**

Multiple layers of fault tolerance:

**Rate Limit Handling:**
```python
models = [
    "groq/llama-3.1-8b-instant",
    "groq/llama-3.2-3b-preview",
    "groq/gemma2-9b-it",
    "groq/llama-3.3-70b-versatile"
]
```
- Automatic retry with exponential backoff
- Model fallback chain
- Graceful degradation

**Malformed Response Recovery:**
- Extracts data from error messages
- Regex-based JSON extraction
- Manual result construction as fallback

### 6. **Separation of Concerns**

Clear architectural layers:

```
User Interface (main.py)
    ↓
Agent (orchestration logic)
    ↓
AgentLanguage (prompt formatting)
    ↓
ActionRegistry (tool management)
    ↓
Environment (execution sandbox)
    ↓
Tools (actual operations)
```

### 7. **Code Parsing & Analysis**

Python-based diff analysis:
- Line-by-line parsing
- AST-like detection (functions, variables)
- Per-file change tracking
- Aggregated summaries

### 8. **Dynamic Format Interpretation**

Intelligent format parsing:
- Detects placeholders in user input
- Generates context-specific guidance
- Preserves punctuation and structure
- Supports arbitrary format patterns

### 9. **Iterative Reasoning Loop**

The agent operates in a loop:
```python
for iteration in range(max_iterations):
    prompt = construct_prompt(goals, memory, actions)
    response = generate_response(prompt)
    action, args = parse_response(response)
    result = execute_action(action, args)
    update_memory(response, result)
    if should_terminate(response):
        break
```

This enables:
- Step-by-step problem solving
- Context accumulation
- Self-correction capability

## 🛠️ Technical Stack

- **Language**: Python 3.12+
- **LLM Integration**: LiteLLM (multi-provider support)
- **Git Operations**: GitPython
- **AI Model**: Groq (Llama 3.1/3.2, Gemma 2)
- **Patterns**: GAME Framework, Tool Use, Prompt Engineering

## 📦 Installation

```bash
pip install litellm GitPython
```

## 🔑 Setup

Set your Groq API key:
```python
from google.colab import userdata
os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

## 🎯 Usage

```python
# Run the agent
python git_commit_agent.py

# Enter your format when prompted
📝 Describe your preferred commit message format:
> Branch name : Action : message
```

## 📊 Example Output

**Input Format:** `"Branch name : Action : message"`

**Changes:**
- `factorial.py`: Removed 1 line (debug print)
- `prime.py`: Added `is_prime()` function (+14 lines)

**Output:**
```
📦 STAGED CHANGES:
Nothing to commit

📝 UNSTAGED CHANGES:
main : Add, Delete : Added prime checker function and removed debug output
```

## 🎓 Learning Outcomes

This project demonstrates:

1. ✅ **Autonomous Agent Design** - Building self-directed AI systems
2. ✅ **Tool Use / Function Calling** - Enabling LLMs to interact with external systems
3. ✅ **Prompt Engineering** - Crafting effective instructions for LLMs
4. ✅ **Memory Management** - Maintaining context across interactions
5. ✅ **Error Recovery** - Building resilient AI applications
6. ✅ **Dynamic Adaptation** - Handling arbitrary user requirements
7. ✅ **Software Architecture** - Clean separation of concerns

## 🔮 Future Enhancements

- [ ] Support for conventional commit types detection
- [ ] Integration with GitHub/GitLab APIs
- [ ] Commit message history learning
- [ ] Multi-language support
- [ ] Web UI interface
- [ ] Git hook integration for automatic commits

## 📝 License

MIT License - Feel free to use and modify!

## 🤝 Contributing

This project was created as a learning exercise based on concepts from Coursera's AI Agents and Agentic AI with Python & Generative AI courses. While it's primarily an educational project, suggestions and improvements are welcome!

Feel free to fork and experiment with different:
- Agent architectures
- Tool implementations
- LLM providers
- Prompt engineering techniques

---

**Built with ❤️ as a hands-on exploration of AI agents and the GAME framework, inspired by Coursera coursework**
