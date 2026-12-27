# Deep Research Agent

An intelligent AI research assistant built with OpenAI Agents SDK that conducts comprehensive web research and generates detailed reports.

## 🌟 Features

- **Autonomous Research**: AI agents plan and execute multi-step research automatically
- **Web Search Integration**: Real-time web search using OpenAI's WebSearchTool
- **Structured Reports**: Generates comprehensive, well-formatted research reports
- **Email Delivery**: Sends research reports via email
- **Interactive UI**: Beautiful Gradio interface for easy interaction

## 🚀 Live Demo

**[Try it live here!](https://deep-research-XXXX.onrender.com/)** 🎯

*Note: First load may take 30-60 seconds as the free tier wakes from sleep.*

## 🛠️ Tech Stack

- **OpenAI Agents SDK**: Autonomous AI agents with tool-calling capabilities
- **Gradio**: Interactive web interface
- **Python 3.x**: Backend
- **Render.com**: Deployment platform

## 🤖 How It Works

The Deep Research agent uses a multi-agent orchestration pattern:

1. **Planner Agent**: Analyzes your query and plans the research strategy
2. **Search Agent**: Executes web searches to gather information
3. **Writer Agent**: Synthesizes findings into a comprehensive report
4. **Email Agent**: Formats and delivers the report (optional)

## 📋 Prerequisites

- Python 3.8+
- OpenAI API key
- Email credentials (optional, for email delivery)
- Pushover account (optional, for notifications)

## 🔧 Setup

1. Clone the repository:
```bash
git clone https://github.com/asaini533/deep-research.git
cd deep-research
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Create a `.env` file with your credentials:
```
OPENAI_API_KEY=your_openai_api_key
EMAIL_ADDRESS=your_email@example.com
EMAIL_SMTP_SERVER=smtp.gmail.com
EMAIL_APP_PASSWORD=your_app_password
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_token
```

4. Run the app:
```bash
python app.py
```

## 📦 Deployment on Render

This app is designed to deploy easily on [Render.com](https://render.com) (free tier available).

### Environment Variables Required:
- `OPENAI_API_KEY` (required)
- `EMAIL_ADDRESS` (optional - for email delivery)
- `EMAIL_SMTP_SERVER` (optional - for email delivery)
- `EMAIL_APP_PASSWORD` (optional - for email delivery)
- `PUSHOVER_USER` (optional - for push notifications)
- `PUSHOVER_TOKEN` (optional - for push notifications)
- `GRADIO_SERVER_NAME=0.0.0.0`
- `GRADIO_SERVER_PORT=10000`

### Build & Start Commands:
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `python app.py`

## 💡 Usage Examples

Try asking:
- "What are the latest developments in AI agents?"
- "Compare the top AI agent frameworks in 2026"
- "Research the best practices for deploying ML models"
- "What's new in quantum computing?"

## 🎯 Key Learning

This project demonstrates:
- **Agentic AI**: Beyond simple chatbots - autonomous systems that plan and execute
- **Tool Calling**: Agents making decisions about when to use web search
- **Code Orchestration**: Manual control flow for reliable agent coordination
- **Structured Outputs**: Using Pydantic models for consistent agent responses

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and adapt it for your research needs!

## 📞 Contact

Built by Ankit Saini as part of learning AI Agent development.

---
*Built with ❤️ using OpenAI Agents SDK and Gradio*
