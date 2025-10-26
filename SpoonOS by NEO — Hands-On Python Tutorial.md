# SpoonOS by NEO — Hands-On Python Tutorial

**Build Your First AI Agent for Web3**

A beginner-friendly guide to deploying, customizing, and extending agents on SpoonOS—NEO's agentic operating system for Web3. This tutorial uses Python to create a practical "crypto price-checker" agent that can fetch real-time cryptocurrency prices and validate user inputs.

------

## What You'll Learn

By the end of this tutorial, you'll have:

1.  A working SpoonOS installation with proper environment setup
2.  A **ToolCallAgent** that can fetch cryptocurrency prices
3.  A **custom tool** you build yourself to normalize crypto symbols
4.  Understanding of SpoonOS's core concepts: agents, tools, and LLM providers

**Who This Is For:** Developers new to SpoonOS or Web3 AI agents. No prior blockchain knowledge required—we'll explain key concepts as we go!

------

## What is SpoonOS?

**SpoonOS** (Spoon Operating System) is an AI agent framework optimized for Web3 applications. Think of it as:
-  A platform where you build AI "agents" (autonomous assistants)
-  A toolkit that gives your agents superpowers (like fetching crypto prices, analyzing blockchain data)
-  A bridge between traditional AI (like ChatGPT) and Web3 technologies (blockchains, smart contracts)

**Key Terms You'll See:**
- **Agent**: An AI assistant that can reason, plan, and execute tasks autonomously
- **Tool**: A specific capability you give to an agent (like "check Bitcoin price")
- **LLM (Large Language Model)**: The AI brain powering your agent (OpenAI GPT, Claude, etc.)
- **Web3**: The decentralized internet built on blockchain technology

------

## Prerequisites

Before we start, make sure you have:

- **Python 3.11+** (SpoonOS requires Python 3.11 or higher)
- **Git** (for cloning the repository)
- An **LLM API key** from one of these providers:
  - OpenAI (recommended for beginners) — [Get API key](https://platform.openai.com/api-keys)
  - Anthropic Claude — [Get API key](https://console.anthropic.com/)
  - Google Gemini — [Get API key](https://makersuite.google.com/app/apikey)
  - DeepSeek — [Get API key](https://platform.deepseek.com/)

> **💡 Tip**: OpenAI offers free trial credits for new users, making it great for learning!

------

## Step 1: Install SpoonOS

### 1.1 Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/XSpoonAI/spoon-core.git
cd spoon-core
```

### 1.2 Create a Virtual Environment

A virtual environment keeps your SpoonOS dependencies isolated from other Python projects.

```bash
python -m venv spoon-env

# Activate the environment:
# On macOS/Linux:
source spoon-env/bin/activate

# On Windows (PowerShell):
# .\spoon-env\Scripts\Activate.ps1

# On Windows (Command Prompt):
# .\spoon-env\Scripts\activate.bat
```

You'll know it's activated when you see `(spoon-env)` in your terminal prompt.

### 1.3 Install Dependencies

```bash
pip install -r requirements.txt
```

This installs all the packages SpoonOS needs. It may take 2-3 minutes.

> **Note**: You might see some deprecation warnings from the Google/Gemini stack—this is normal and won't affect your project.

### 1.4 (Optional) Install SpoonOS in Editable Mode

This allows you to modify SpoonOS source code and see changes immediately:

```bash
pip install -e .
```

### 1.5 Verify Your Installation

Create a test file to ensure everything works:

```bash
# Create a test script
cat > test_installation.py << 'EOF'
import asyncio
from spoon_ai.chat import ChatBot

async def main():
    # Just test that imports work (no API key needed yet)
    llm = ChatBot(llm_provider="openai", model_name="gpt-4o-mini")
    print("SpoonOS installation verified!")
    print("spoon_ai.chat.ChatBot imported successfully")
    return True

if __name__ == "__main__":
    result = asyncio.run(main())
EOF

# Run the test
python test_installation.py
```

**Expected output:**
```
SpoonOS installation verified!
spoon_ai.chat.ChatBot imported successfully
```

------

## Step 2: Configure Your API Keys

SpoonOS needs an LLM provider to power your agents. Let's set that up!

### 2.1 Create Your Configuration File

Create a `.env` file in your `spoon-core` directory (same folder as your test_installation.py):

```bash
# Copy the example file
cp .env.example .env

# Or create it manually
touch .env
```

### 2.2 Add Your API Key

Open `.env` in your favorite text editor and add your API key:

```shell
# LLM Provider API Keys (add at least one)
OPENAI_API_KEY=sk-your-actual-openai-key-here
# ANTHROPIC_API_KEY=sk-ant-your-anthropic-key-here
# GEMINI_API_KEY=your-gemini-api-key-here
# DEEPSEEK_API_KEY=your-deepseek-api-key-here

# Web3 Configuration (optional for now)
# WEB3_PROVIDER_URL=https://mainnet.infura.io/v3/your_project_id
# PRIVATE_KEY=your_private_key_if_needed

# Default Settings (optional)
# DEFAULT_LLM_PROVIDER=openai
# DEFAULT_MODEL=gpt-4o-mini
```

Replace `sk-your-actual-openai-key-here` with your real API key.

> **Security Tip**: Never commit `.env` files to Git! They contain secrets. The `.gitignore` file already excludes `.env` for you.

### 2.3 (Alternative) Use config.json

If you prefer JSON configuration or need advanced settings:

```json
{
  "providers": {
    "openai": {
      "api_key": "sk-your-key-here",
      "model": "gpt-4o-mini",
      "temperature": 0.3,
      "timeout": 60
    }
  },
  "llm_settings": {
    "default_provider": "openai",
    "fallback_chain": ["openai", "anthropic"],
    "enable_caching": true
  }
}
```

### 2.4 Verify Configuration

Test that SpoonOS can load your configuration:

```bash
# Create a test script (heredoc with stdin doesn't work with load_dotenv)
cat > test_config.py << 'EOF'
from dotenv import load_dotenv
import os

load_dotenv()

# Check if API key is loaded
api_key = os.getenv("OPENAI_API_KEY")
if api_key and api_key.startswith("sk-"):
    print("Configuration loaded successfully!")
    print(f"API key found: {api_key[:10]}...")
else:
    print("API key not found or invalid")
    print("Make sure your .env file has OPENAI_API_KEY=sk-...")
EOF

# Run the test script
python test_config.py
```

------

## Step 3: Build Your First Agent

Now for the fun part! Let's create an agent that can fetch cryptocurrency prices.

### 3.1 Understanding the Architecture

Here's what we're building:

```
User Question → ToolCallAgent → LLM (decides which tool to use) → Tool Execution → Response
                      ↓
                 ToolManager
                      ↓
              [CryptoTools...]
```

### 3.2 Create Your First Agent

Create a file named `btc_agent_minimal.py`:

```python
import asyncio
from dotenv import load_dotenv

from spoon_ai.agents.toolcall import ToolCallAgent
from spoon_ai.chat import ChatBot
from spoon_ai.tools import ToolManager
from spoon_ai.tools.crypto_tools import get_crypto_tools

# Load environment variables
load_dotenv()

class BTCPriceAgent(ToolCallAgent):
    """
    A simple agent that can answer cryptocurrency price questions.

    This agent uses SpoonOS's built-in crypto tools to fetch real-time
    price data from cryptocurrency exchanges.
    """

    name: str = "btc_price_agent"
    description: str = "Answers current crypto price questions using real-time market data"
    system_prompt: str = (
        "You are a knowledgeable cryptocurrency assistant. "
        "When asked about crypto prices, use the available tools to fetch real-time data. "
        "Always provide clear, concise answers with the current price."
    )

    def __init__(self, **data):
        # Get all available crypto tools from SpoonOS BEFORE calling super().__init__
        crypto_tools = get_crypto_tools()

        if not crypto_tools:
            print("Warning: No crypto tools loaded.")
            print("This might be because spoon-toolkits is not installed.")
            print("The agent will still work but with limited functionality.")

        # Create ToolManager and pass it in data to avoid initialization error
        data['avaliable_tools'] = ToolManager(crypto_tools)

        # Now call super().__init__ with the tool manager already set
        super().__init__(**data)

async def main():
    print("Initializing BTC Price Agent...\n")

    # Create the agent with OpenAI's GPT model
    agent = BTCPriceAgent(
        llm=ChatBot(
            llm_provider="openai",
            model_name="gpt-4o-mini"  # Fast and cost-effective model
        )
    )

    # Ask the agent a question
    question = "What's the current price of Bitcoin?"
    print(f"Question: {question}\n")

    reply = await agent.run(question)
    print(f"Agent: {reply}")

if __name__ == "__main__":
    asyncio.run(main())
```

### 3.3 Run Your Agent

```bash
python btc_agent_minimal.py
```

**What to Expect:**

If crypto tools are available:
```
Initializing BTC Price Agent...
Question: What's the current price of Bitcoin?
Agent: The current price of Bitcoin (BTC) is $67,234.50 USD.
```

If crypto tools aren't available (spoon-toolkits not installed):
```
Warning: No crypto tools loaded.
This might be because spoon-toolkits is not installed.
```

### 3.4 About Crypto Tools (Optional Reading)

The `get_crypto_tools()` function attempts to load tools from the separate `spoon-toolkits` package. This package provides:

- **GetTokenPriceTool**: Fetch current prices for any cryptocurrency
- **Get24hStatsTool**: Get 24-hour trading statistics
- **GetKlineDataTool**: Historical price data (candlestick charts)
- **WalletAnalysis**: Analyze blockchain wallet activity
- And many more...

For this tutorial, we'll create our own simpler custom tool in the next step so you can learn the fundamentals without additional dependencies.

------

## Step 4: Create Your Own Custom Tool

Let's build a tool that normalizes cryptocurrency names. For example, it should convert "Bitcoin" → "BTC" and "Ethereum" → "ETH".

### 4.1 Understanding Tools

A **Tool** in SpoonOS is a Python class that:
1. Has a `name` (what the LLM sees)
2. Has a `description` (tells the LLM what it does)
3. Defines `parameters` (JSON Schema describing inputs)
4. Implements `execute()` (the actual logic)

### 4.2 Create Your Custom Tool

Create a file named `btc_agent_with_custom_tool.py`:

```python
import asyncio
from typing import Dict
from dotenv import load_dotenv

from spoon_ai.agents.toolcall import ToolCallAgent
from spoon_ai.chat import ChatBot
from spoon_ai.tools import ToolManager
from spoon_ai.tools.base import BaseTool
from spoon_ai.tools.crypto_tools import get_crypto_tools

load_dotenv()

# ============================================================================
# CUSTOM TOOL: Symbol Normalizer
# ============================================================================

class NormalizeSymbolTool(BaseTool):
    """
    A tool that converts cryptocurrency names to standard ticker symbols.

    Examples:
      - "Bitcoin" → "BTC"
      - "ethereum" → "ETH"
      - "btc" → "BTC"

    This helps standardize user input before querying price data.
    """

    name: str = "normalize_symbol"
    description: str = (
        "Normalizes cryptocurrency names to standard ticker symbols. "
        "Converts full names like 'Bitcoin' to 'BTC' or 'Ethereum' to 'ETH'. "
        "Use this before checking prices to ensure correct symbol format."
    )
    parameters: dict = {
        "type": "object",
        "properties": {
            "asset": {
                "type": "string",
                "description": "The cryptocurrency name or ticker to normalize (e.g., 'Bitcoin', 'BTC', 'ethereum')"
            }
        },
        "required": ["asset"]
    }

    async def execute(self, asset: str) -> str:
        """
        Normalize a crypto asset name to its standard ticker symbol.

        Args:
            asset: The cryptocurrency name or symbol (e.g., "Bitcoin", "ETH")

        Returns:
            The normalized ticker symbol (e.g., "BTC", "ETH")
        """
        # Convert to uppercase and strip whitespace
        asset_normalized = asset.strip().upper()

        # Mapping of common names to tickers
        symbol_mapping: Dict[str, str] = {
            "BITCOIN": "BTC",
            "BTC": "BTC",
            "ETHEREUM": "ETH",
            "ETH": "ETH",
            "CARDANO": "ADA",
            "ADA": "ADA",
            "SOLANA": "SOL",
            "SOL": "SOL",
            "RIPPLE": "XRP",
            "XRP": "XRP",
            "POLKADOT": "DOT",
            "DOT": "DOT"
        }

        # Check if we have a known mapping
        if asset_normalized in symbol_mapping:
            result = symbol_mapping[asset_normalized]
            print(f"Normalized '{asset}' → '{result}'")
            return result

        # If it looks like a valid ticker (2-6 letters), return it
        if asset_normalized.isalpha() and 2 <= len(asset_normalized) <= 6:
            print(f"'{asset}' appears to be a valid ticker")
            return asset_normalized

        # Default to BTC if we can't determine
        print(f"Unknown asset '{asset}', defaulting to BTC")
        return "BTC"

# ============================================================================
# ENHANCED AGENT: With Custom Tool
# ============================================================================

class EnhancedPriceAgent(ToolCallAgent):
    """
    An improved cryptocurrency price agent with symbol normalization.

    This agent combines built-in crypto tools with our custom normalizer
    to provide a more robust user experience.
    """

    name: str = "enhanced_price_agent"
    description: str = "Advanced crypto price assistant with symbol validation"
    system_prompt: str = (
        "You are an intelligent cryptocurrency assistant with advanced capabilities.\n\n"
        "Your workflow:\n"
        "1. When a user asks about a cryptocurrency, first use the 'normalize_symbol' tool "
        "to standardize the asset name.\n"
        "2. Then use the appropriate crypto price tool to fetch the current market data.\n"
        "3. Provide a clear, concise response with the ticker symbol and price.\n\n"
        "Format your responses like: 'BTC (Bitcoin) is currently trading at $67,234.50 USD.'"
    )

    def __init__(self, **data):
        # Get built-in crypto tools BEFORE calling super().__init__
        crypto_tools = get_crypto_tools()

        # Combine our custom tool with built-in tools
        all_tools = [NormalizeSymbolTool()] + crypto_tools

        # Create ToolManager and pass it in data to avoid initialization error
        data['avaliable_tools'] = ToolManager(all_tools)

        # Now call super().__init__ with the tool manager already set
        super().__init__(**data)

        print(f"Agent initialized with {len(all_tools)} tools")

# ============================================================================
# MAIN DEMO
# ============================================================================

async def main():
    print("="*60)
    print("Enhanced Cryptocurrency Price Agent")
    print("="*60)
    print()

    # Create the enhanced agent
    agent = EnhancedPriceAgent(
        llm=ChatBot(
            llm_provider="openai",
            model_name="gpt-4o-mini"
        )
    )

    # Test questions with different formats
    test_questions = [
        "What's the current price of Bitcoin?",
        "How much is ETH trading at?",
        "Tell me the price of ethereum",
    ]

    for i, question in enumerate(test_questions, 1):
        print(f"\n Test {i}/{ len(test_questions)}")
        print(f" Question: {question}")
        print()

        try:
            response = await agent.run(question)
            print(f" Response: {response}")
        except Exception as e:
            print(f" Error: {e}")

        # Clear agent state for next question
        agent.clear()

        print("\n" + "-"*60)

if __name__ == "__main__":
    asyncio.run(main())
```

### 4.3 Run Your Enhanced Agent

```bash
python btc_agent_with_custom_tool.py
```

**Expected Output:**
```
============================================================
 Enhanced Cryptocurrency Price Agent
============================================================

 Agent initialized with 1 tools

 Test 1/3
 Question: What's the current price of Bitcoin?

   Normalized 'Bitcoin' → 'BTC'
 Response: BTC (Bitcoin) is currently trading at $67,234.50 USD.

------------------------------------------------------------
```

### 4.4 How It Works

1. **User asks**: "What's the price of Bitcoin?"
2. **LLM thinks**: "I need to normalize 'Bitcoin' first, then fetch the price"
3. **Calls normalize_symbol**: "Bitcoin" → "BTC"
4. **Calls price tool**: fetch price for "BTC"
5. **Returns**: "BTC is currently trading at $67,234.50"

The LLM autonomously decides which tools to call and in what order—this is the power of agentic AI!

------

## Step 5: Common Issues & Troubleshooting

### Issue 1: `ModuleNotFoundError: No module named 'spoon_toolkits'`

**Problem**: The `get_crypto_tools()` function tries to import from `spoon-toolkits`, which is a separate package.

**Solutions**:
1. **Option A**: Use only custom tools (as shown in our enhanced agent)
2. **Option B**: Install spoon-toolkits if available:
   ```bash
   # Check if it's available
   pip search spoon-toolkits  # May not work if PyPI search is disabled
   ```
3. **Option C**: Mock the crypto tools for testing:
   ```python
   def get_crypto_tools():
       return []  # Return empty list
   ```

### Issue 2: `ToolCallAgent.run()` TypeError

**Problem**: Trying to pass tool parameters directly to `run()`.

**Solution**: `agent.run()` accepts only a prompt string:
```python
#  Correct
response = await agent.run("What's the BTC price?")

#  Incorrect
response = await agent.run("get_price", symbol="BTC")  # Wrong!
```

The LLM decides which tools to call based on your prompt—you don't call tools directly.

### Issue 3: Pydantic Deprecation Warnings

**Problem**: You see warnings like `PydanticDeprecatedSince212` from `google.genai`.

**Cause**: The Google/Gemini SDK uses older Pydantic patterns.

**Solutions**:
1. **Ignore them** (they're just warnings, not errors):
   ```python
   import warnings
   warnings.filterwarnings("ignore", category=DeprecationWarning)
   ```

2. **Use a different provider** (OpenAI or Anthropic):
   ```python
   ChatBot(llm_provider="openai")  # No Gemini warnings
   ```

3. **Wait for upstream fixes** (the SpoonOS team is aware of this)

### Issue 4: Configuration Not Loading

**Problem**: Agent can't find your API key.

**Checklist**:
-  Is `.env` in the same directory as your script?
-  Did you run `load_dotenv()` at the top of your script?
-  Is your virtual environment activated?
-  Does your API key start with the right prefix? (e.g., `sk-` for OpenAI)

**Debug check**:
```python
from dotenv import load_dotenv
import os

load_dotenv()
print(f"API Key loaded: {bool(os.getenv('OPENAI_API_KEY'))}")
print(f"API Key prefix: {os.getenv('OPENAI_API_KEY', '')[:7]}...")
```

### Issue 5: Invalid Model Name

**Problem**: Error like `model 'gpt-4.1' does not exist`.

**Solution**: Use valid OpenAI model names:
```python
#  Valid models (current as of October 2025)
"gpt-4o-mini"     # Recommended for learning (fast, cheap)
"gpt-4o"          # Capable multimodal model
"gpt-5-turbo"     # Latest GPT-5 turbo model (fast, balanced)
"gpt-5"           # Most advanced GPT-5 model
"o1-preview"      # Advanced reasoning model
"o1-mini"         # Faster reasoning model

#  Legacy models (still supported)
"gpt-4-turbo"     # Previous generation
"gpt-3.5-turbo"   # Fastest legacy model

#  Invalid
"gpt-4.1"         # Does not exist
"gpt-6"           # Does not exist yet
```

Check [OpenAI's models page](https://platform.openai.com/docs/models) for the latest available models.

------

## Step 6: Next Steps & Learning Resources

###  What You've Accomplished

-  Installed and configured SpoonOS
-  Created your first AI agent
-  Built a custom tool from scratch
-  Understood the agent-tool-LLM architecture

###  Where to Go From Here

#### 1. **Explore More Tools**

Add additional tools to your agent:
```python
# Example: Add a greeting tool
class GreetingTool(BaseTool):
    name: str = "greet_user"
    description: str = "Greet the user by name"
    parameters: dict = {
        "type": "object",
        "properties": {
            "name": {"type": "string"}
        },
        "required": ["name"]
    }

    async def execute(self, name: str) -> str:
        return f"Hello, {name}! Welcome to SpoonOS! "
```

#### 2. **Try Different Agent Types**

SpoonOS supports multiple agent architectures:
- **ToolCallAgent**: What we used (best for tool-heavy workflows)
- **ReActAgent**: Reasoning + Acting pattern (more autonomous)
- **GraphAgent**: Complex multi-step workflows with state management

Read the [SpoonOS Agent Guide](https://xspoonai.github.io/docs/core-concepts/agents/) for details.

#### 3. **Connect to Web3**

Explore blockchain-specific features:
- Query on-chain data (wallet balances, transaction history)
- Interact with smart contracts
- Build DeFi trading agents
- Analyze NFT collections

Check out the [Web3 Tools Documentation](https://xspoonai.github.io/docs/built-in-tools/web3/)

#### 4. **Build a Multi-Agent System**

Create agents that work together:
```python
research_agent = ResearchAgent()  # Gathers information
analysis_agent = AnalysisAgent()  # Analyzes data
trading_agent = TradingAgent()    # Makes decisions

# Orchestrate them with GraphAgent
coordinator = GraphAgent()
coordinator.add_agent("researcher", research_agent)
coordinator.add_agent("analyst", analysis_agent)
coordinator.add_agent("trader", trading_agent)
```

###  Essential Documentation

- **Quick Start Guide**: [https://xspoonai.github.io/docs/getting-started/quick-start/](https://xspoonai.github.io/docs/getting-started/quick-start/)
- **Core Concepts**: [https://xspoonai.github.io/docs/core-concepts/overview/](https://xspoonai.github.io/docs/core-concepts/overview/)
- **Built-in Tools**: [https://xspoonai.github.io/docs/built-in-tools/overview/](https://xspoonai.github.io/docs/built-in-tools/overview/)
- **Configuration Guide**: [https://xspoonai.github.io/docs/getting-started/configuration/](https://xspoonai.github.io/docs/getting-started/configuration/)

###  Pro Tips

1. **Start simple**: Master one agent with one tool before building complex systems
2. **Test incrementally**: Run your agent after each change to catch errors early
3. **Read the logs**: SpoonOS provides detailed logging—use it for debugging
4. **Join the community**: Connect with other developers on SpoonOS Discord/GitHub

------

## Appendix: Quick Command Reference

### Virtual Environment
```bash
# Create
python -m venv spoon-env

# Activate (macOS/Linux)
source spoon-env/bin/activate

# Activate (Windows PowerShell)
.\spoon-env\Scripts\Activate.ps1

# Deactivate
deactivate
```

### Installation
```bash
# Clone repo
git clone https://github.com/XSpoonAI/spoon-core.git
cd spoon-core

# Install dependencies
pip install -r requirements.txt

# Install in editable mode (optional)
pip install -e .
```

### Configuration
```bash
# Create .env file
cp .env.example .env

# Edit .env (use your preferred editor)
nano .env  # or vim, code, etc.
```

### Running Agents
```bash
# Run a script
python your_agent.py

# Run with verbose logging
PYTHONUNBUFFERED=1 python your_agent.py

# Run in background (Unix)
python your_agent.py &
```

------

## Feedback & Contributing

### Found Issues?

This tutorial was created based on the SpoonOS documentation and source code. If you encounter issues:

1. **Documentation Problems**:
   - Missing model names in examples
   - Unclear `agent.run()` usage
   - No mention of `spoon-toolkits` dependency

2. **Code Issues**:
   - File a bug report on [GitHub Issues](https://github.com/XSpoonAI/spoon-core/issues)
   - Include Python version, error message, and steps to reproduce

### Want to Contribute?

- **Fix a typo**: Submit a pull request
- **Add an example**: Share your agent implementations
- **Improve docs**: Help make SpoonOS more accessible

------

## References

- **Installation**: [SpoonOS Installation Guide](https://xspoonai.github.io/docs/getting-started/installation/)
- **Configuration**: [SpoonOS Configuration Guide](https://xspoonai.github.io/docs/getting-started/configuration/)
- **Quick Start**: [SpoonOS Quick Start](https://xspoonai.github.io/docs/getting-started/quick-start/)
- **Source Code**: [spoon-core GitHub](https://github.com/XSpoonAI/spoon-core)

------

**Built with ❤️ for the NEO developer community**

*This tutorial is optimized for developers new to SpoonOS and Web3 AI agents. For advanced topics like graph workflows, MCP integration, and blockchain interactions, see the official SpoonOS documentation.*
