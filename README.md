# Microsoft Agent Framework - Hello World Setup Guide

This repository contains a comprehensive "Hello World" notebook that demonstrates the capabilities of Microsoft's newly introduced Agent Framework. This guide will walk you through all the prerequisites and setup steps needed to run the examples.

## 📋 Prerequisites

- **Python 3.13+** (will be installed via UV)
- **Git** for cloning repositories
- **PowerShell** (pwsh) terminal
- **Azure CLI** for authentication
- **UV** package manager for Python
- **VS Code** with Jupyter extension (recommended)

### 🔧 Optional Prerequisites (Recommended)

For the full experience with Azure AI Foundry Agent Service examples, create these three specialized agents in your Azure AI Foundry project:

1. **Bing Grounding Agent**: For web search and real-time information retrieval
   - [📖 How to create a Bing Grounding Agent](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/bing-grounding)

2. **Code Interpreter Agent**: For executing Python code and data analysis
   - [📖 How to create a Code Interpreter Agent](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/code-interpreter)

3. **Fabric Agent**: For integration with Microsoft Fabric data platform
   - [📖 How to create a Fabric Agent](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/how-to/tools/fabric?pivots=portal)

After creating these agents, note down their Agent IDs for use in the environment configuration.

## 🚀 Setup Instructions

### Step 1: Clone the Microsoft Agent Framework Repository

First, clone the official Microsoft Agent Framework repository:

```powershell
git clone https://github.com/microsoft/agent-framework.git
cd agent-framework
```

### Step 2: Navigate to Python Directory

```powershell
cd python
```

### Step 3: Install and Setup Python Environment with UV

Install Python 3.13 using UV:

```powershell
uv python install 3.13
```

Create a virtual environment with Python 3.13:

```powershell
uv venv --python 3.13
```

Sync all dependencies (including development dependencies):

```powershell
uv sync --dev
```

Install the project in development mode:

```powershell
uv run poe install
```

Install pre-commit hooks:

```powershell
uv run poe pre-commit-install
```

Activate the virtual environment:

```powershell
# On Windows (PowerShell)
.venv\Scripts\Activate.ps1

# On Unix/macOS
source .venv/bin/activate
```

### Step 4: Configure Environment Variables

1. Copy the example environment file:
   ```powershell
   copy .env.example .env
   ```

2. Edit the `.env` file with your Azure credentials and endpoints:
   ```env
   # Azure OpenAI Configuration
   AZURE_OPENAI_ENDPOINT=your_azure_openai_endpoint
   AZURE_OPENAI_API_KEY=your_api_key
   AZURE_OPENAI_API_VERSION=2024-02-15-preview
   
   # Azure AI Foundry Configuration
   AZURE_AI_PROJECT_CONNECTION_STRING=your_project_connection_string
   
   # EXISTING AI FOUNDRY AGENT SERVICE AGENTS (Optional - for advanced examples)
   BING_AGENT_ID=your_bing_agent_asst_ID
   CODER_AGENT_ID=your_coder_agent_asst_ID
   FABRIC_AGENT_ID=your_fabric_agent_asst_ID
   
   # Other required configurations...
   ```

### Step 5: Azure Authentication Setup

Ensure you're logged into Azure CLI:

```powershell
az login
```

Set your default subscription if you have multiple:

```powershell
az account set --subscription "your-subscription-id"
```

### Step 6: Download the Hello World Notebook

Download or copy the `hello_world.ipynb` notebook into the `python` directory of the agent-framework repository:

```powershell
# If you're downloading from this repository
# Place hello_world.ipynb in the python directory
```

### Step 7: Open and Run the Notebook

1. Open VS Code in the python directory:
   ```powershell
   code .
   ```

2. Open the `hello_world.ipynb` notebook

3. Select the Python interpreter from the virtual environment (`.venv`)

4. Run the notebook cells sequentially to explore the Agent Framework capabilities

## 📚 What You'll Learn

The `hello_world.ipynb` notebook demonstrates:

- **Basic Agent Creation**: Creating simple chat agents with different backends
- **Azure OpenAI Integration**: Using Azure OpenAI services with the Agent Framework
- **AI Foundry Agent Client**: Working with Azure AI Foundry agent services
- **Agent Conversations**: Running conversations and getting responses
- **Advanced Features**: Exploring various agent capabilities and configurations

## 🔍 Exploring Further

After completing the hello world examples, explore more advanced samples in the Agent Framework repository:

```powershell
# Navigate to samples directory
cd samples

# Explore different categories:
ls getting_started/     # Basic examples
ls agents/             # Agent-specific examples
ls advanced/           # Advanced use cases
```

### Key Sample Directories to Explore:

- `samples/getting_started/agents/azure_openai/` - Azure OpenAI integration examples
- `samples/getting_started/agents/azure_ai/` - Azure AI Foundry examples
- `samples/advanced/` - Complex agent scenarios

## 🛠️ Troubleshooting

### Common Issues:

1. **Python Version**: Ensure you're using Python 3.13+
2. **Authentication**: Make sure `az login` is successful and you have the right permissions
3. **Environment Variables**: Double-check your `.env` file configuration
4. **Virtual Environment**: Ensure the virtual environment is activated when running commands

### Verification Commands:

```powershell
# Check Python version
python --version

# Check UV installation
uv --version

# Verify Azure login
az account show

# Test import (in Python)
python -c "from agent_framework import ChatAgent; print('Import successful!')"
```

## 📖 Additional Resources

- [Microsoft Agent Framework Repository](https://github.com/microsoft/agent-framework)
- [Azure OpenAI Documentation](https://docs.microsoft.com/en-us/azure/cognitive-services/openai/)
- [Azure AI Foundry Documentation](https://docs.microsoft.com/en-us/azure/ai-studio/)
- [UV Package Manager Documentation](https://docs.astral.sh/uv/)


## 📄 License

This project follows the same license as the Microsoft Agent Framework repository.

---

**Happy coding with Microsoft Agent Framework! 🚀**