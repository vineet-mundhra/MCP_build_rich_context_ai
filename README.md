# MCP Build Rich Context AI 🚀

A powerful **Model Context Protocol (MCP)** server that integrates Claude AI with arXiv paper search and analysis capabilities. This project demonstrates how to build intelligent research assistants using MCP and FastMCP.

## ✨ Features

- **🔍 Paper Search**: Search for academic papers on arXiv by topic with configurable results
- **📄 Paper Analysis**: Extract detailed information about papers including title, authors, summary, and PDF links
- **🤖 AI Integration**: Seamless integration with Claude 3.7 Sonnet for intelligent conversations
- **🛠️ Tool Use**: Claude can autonomously call tools to search papers and extract information
- **⚡ Real-time Conversation**: Interactive chatbot that understands context and provides informed responses
- **📊 MCP Protocol**: Built on FastMCP framework for robust server implementation

## 🏗️ Architecture

```
┌─────────────────────────────────────┐
│     Claude AI (Chatbot)             │
│     - Process queries               │
│     - Call tools intelligently      │
└────────────┬────────────────────────┘
             │
             ├──────► MCP Server (main.py)
             │        - search_papers tool
             │        - extract_info tool
             │
             └──────► arXiv API
                      - Paper Search
                      - Metadata Retrieval
```

## 📋 Project Structure

```
MCP_build_rich_context_ai/
├── main.py                 # MCP Server with FastMCP
├── chatbot_code.py        # Original chatbot implementation
├── MCP_ChatBot.py         # Advanced MCP-based chatbot
├── requirement.txt        # Project dependencies
├── .gitignore            # Git ignore rules
├── .env.example          # Environment variables template
└── papers/               # Stored paper information
    └── computers/
        └── papers_info.json
```

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip or conda
- Anthropic API key
- Node.js (for MCP Inspector)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/vineet-mundhra/MCP_build_rich_context_ai.git
cd MCP_build_rich_context_ai
```

2. **Install dependencies**
```bash
pip install -r requirement.txt
```

3. **Set up environment variables**
```bash
# Create .env file
cp .env.example .env

# Add your Anthropic API key
echo "ANTHROPIC_API_KEY=your_api_key_here" > .env
```

## 💻 Usage

### Option 1: Run the MCP ChatBot (Recommended)

```bash
python MCP_ChatBot.py
```

This launches an interactive chatbot that:
- Connects to the MCP server
- Uses Claude AI for conversations
- Automatically searches papers and extracts information

Example interaction:
```
Connected to server with tools: ['search_papers', 'extract_info']
MCP Chatbot Started!
Type your queries or 'quit' to exit.

Query: Search papers about quantum computing
```

### Option 2: Use MCP Inspector

The MCP Inspector provides a web interface to test your server:

```bash
npx @modelcontextprotocol/inspector python main.py
```

This opens a browser at `http://localhost:6274` where you can:
- Test tool execution
- Debug server responses
- Monitor server logs

### Option 3: Direct Server Interaction

```bash
python main.py
```

## 🔧 Available Tools

### 1. `search_papers`
Search for academic papers on arXiv by topic.

**Parameters:**
- `topic` (string, required): The research topic to search for
- `max_results` (integer, optional): Maximum number of results (default: 5)

**Returns:** List of paper IDs found in the search

**Example:**
```python
search_papers(topic="quantum computing", max_results=10)
```

### 2. `extract_info`
Extract detailed information about a specific paper.

**Parameters:**
- `paper_id` (string, required): The arXiv paper ID

**Returns:** JSON string with paper metadata including:
- Title
- Authors
- Summary
- PDF URL
- Published date

**Example:**
```python
extract_info(paper_id="2107.11742v1")
```

## 📦 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| anthropic | >=0.51.0 | Claude AI integration |
| arxiv | >=2.2.0 | arXiv paper search |
| mcp | >=1.7.1 | Model Context Protocol |
| pypdf2 | >=3.0.1 | PDF processing |
| python-dotenv | >=1.1.0 | Environment management |
| uv | Latest | Python package runner |

## 🔐 Security

- ✅ API keys are stored in `.env` (excluded from git)
- ✅ `.env` file is in `.gitignore`
- ✅ No credentials are committed to the repository
- ⚠️ Never share your API keys in code or commits

## 📚 How It Works

### MCP Server Flow

1. **Server Initialization**
   - FastMCP server starts with stdio transport
   - Tools are registered and ready

2. **Client Connection**
   - ChatBot connects via stdio client
   - Initializes MCP session
   - Lists available tools

3. **Query Processing**
   - User sends query to Claude
   - Claude processes and decides which tools to use
   - Tools are executed on the server
   - Results are returned to Claude
   - Claude generates a human-readable response

### Data Storage

Papers information is cached in JSON files:
```
papers/
└── {topic}/
    └── papers_info.json
```

This allows:
- Faster subsequent queries
- Offline paper information access
- Research history tracking

## 🎯 Use Cases

- **Research Assistant**: Find and summarize academic papers
- **Literature Review**: Gather papers on specific topics
- **Paper Analysis**: Extract key information from papers
- **Learning Tool**: Understand complex topics through paper exploration
- **AI Integration Demo**: Learn how to build MCP servers

## 🔄 Workflow Example

```
User: "Can you search for papers about neural networks and tell me about the top result?"
  ↓
Claude: "I'll search for papers on neural networks"
  ↓
Claude calls: search_papers(topic="neural networks", max_results=5)
  ↓
Server returns: ["2301.12345v1", "2302.54321v2", ...]
  ↓
Claude calls: extract_info(paper_id="2301.12345v1")
  ↓
Server returns: {title, authors, summary, pdf_url, published}
  ↓
Claude: "I found this interesting paper: [title]... [summary]"
  ↓
User: Informed response about the paper
```

## 🛠️ Development

### Running in Development Mode

```bash
# Start with debug logging
export DEBUG=1
python MCP_ChatBot.py
```

### Testing Tools Individually

```python
from main import search_papers, extract_info

# Test search
papers = search_papers("machine learning")
print(papers)

# Test extraction
info = extract_info("2107.11742v1")
print(info)
```

## 📖 Documentation

- [MCP Protocol Documentation](https://modelcontextprotocol.io/)
- [FastMCP Guide](https://modelcontextprotocol.io/implementations/fastmcp)
- [Anthropic API Docs](https://docs.anthropic.com/)
- [arXiv API Guide](https://arxiv.org/help/api/)

## 🐛 Troubleshooting

### "Connection closed" error
- Ensure `main.py` is a valid MCP server
- Check that all dependencies are installed
- Verify Python version compatibility

### "Tool not found" error
- Ensure the tool is properly decorated with `@mcp.tool()`
- Check tool name spelling in the decorator
- Restart the server

### Port already in use
```bash
# For MCP Inspector
Get-Process | Where-Object {$_.ProcessName -like "*node*"} | Stop-Process -Force
```

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Vineet Mundhra**
- GitHub: [@vineet-mundhra](https://github.com/vineet-mundhra)
- Email: vmundhra87@gmail.com

## ⭐ Support

If you find this project helpful, please consider giving it a star! 🌟

## 🚀 What's Next?

- [ ] Add PDF download capability
- [ ] Implement caching layer for faster responses
- [ ] Add paper recommendation system
- [ ] Support multiple research databases
- [ ] Create web UI for the chatbot
- [ ] Add batch paper processing
- [ ] Implement paper summarization

## 📞 Get in Touch

Have questions or suggestions? Open an issue on GitHub!

---

**Made with ❤️ using Claude, MCP, and FastMCP**