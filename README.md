---
license: mit
title: Power Agent
sdk: gradio
emoji: 🚀
colorFrom: red
colorTo: indigo
short_description: Multimodal agent with a wide range of tools.
---

# Power Agent 🚀

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Gradio](https://img.shields.io/badge/Gradio-Interface-orange.svg)](https://gradio.app/)
[![Hugging Face Spaces](https://img.shields.io/badge/Hugging%20Face-Spaces-blue.svg)](https://huggingface.co/spaces)

> A powerful multimodal AI agent built with [smolagents](https://github.com/smol-ai/smolagents) that combines multiple AI models and specialized tools to handle a wide range of tasks.

## 🎯 Quick Start

**🚀 Live Demo**: [Try Power Agent on Hugging Face Spaces](https://huggingface.co/spaces/innafomina/power_agent)

Power Agent is an intelligent assistant that can:
- 📊 Analyze Excel files and answer data questions
- 🖼️ Understand and describe images
- 🔍 Search the web and Wikipedia for information
- 📄 Process PDFs with OCR capabilities
- 🎥 Analyze YouTube videos
- 🎵 Transcribe audio files
- 🌤️ Get real-time weather data
- ♟️ Analyze chess positions
- 🎨 Generate images from text descriptions

## ✨ Features

### 🔧 Core Capabilities
- **Multimodal Processing**: Handle text, images, audio, and documents in a single interface
- **Transparent AI**: See exactly how the agent thinks and which tools it uses
- **Modular Architecture**: Easy to extend with new tools and capabilities
- **Real-time Processing**: Instant responses with streaming output

### 🛠️ Specialized Tools
- **Web Search**: DuckDuckGo integration for real-time information
- **Document Analysis**: Excel, CSV, PDF, and text file processing
- **Image Understanding**: Advanced image analysis with Gemini AI
- **Audio Transcription**: Convert speech to text with Whisper
- **Video Analysis**: YouTube transcript extraction and content understanding
- **Weather Data**: Real-time weather information for any location
- **Chess Analysis**: Position evaluation and move recommendations
- **OCR Processing**: Extract text from images and PDFs
- **Image Generation**: Create images from text descriptions

## 🚀 Installation

### Prerequisites
- Python 3.10 or higher
- Git

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/power-agent.git
cd power-agent
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 3: Set Up API Keys
Create a `.env` file in the project root:
```bash
cp .env.example .env
```

Add your API keys to the `.env` file:
```env
GEMINI_API_KEY=your_gemini_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
WEATHER_API_KEY=your_openweathermap_api_key_here
HUGGING_FACE_API_KEY=your_huggingface_api_key_here
```

### Step 4: Run the Application
```bash
python app.py
```

The application will be available at `http://localhost:7860`

## 🔑 API Keys Setup

Power Agent requires several API keys to function properly:

### Required API Keys
1. **Google Gemini API** - For image understanding and text generation
   - Get it from: [Google AI Studio](https://makersuite.google.com/app/apikey)
   
2. **OpenAI API** - For audio transcription
   - Get it from: [OpenAI Platform](https://platform.openai.com/api-keys)
   
3. **OpenWeatherMap API** - For weather information
   - Get it from: [OpenWeatherMap](https://openweathermap.org/api)
   
4. **Hugging Face API** - For image generation
   - Get it from: [Hugging Face](https://huggingface.co/settings/tokens)

## 📖 Usage

### Basic Usage
1. **Ask Questions**: Simply type your question in the chat interface
2. **Upload Files**: Drag and drop files for analysis
3. **Get Results**: Receive comprehensive responses with explanations

### Example Queries

#### 📊 Data Analysis
### Example Use Cases

#### 📊 Data Analysis

![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/vmOooeLn6FqdUXOAwFE20.png)

Upload an Excel file and get your questions answers. The agent uses the custom excel processor tool to arrive at the answer.

#### 🖼️ Image Understanding

![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/WkkGS50thZ10-n6ETELE-.png)

Upload an image and receive detailed descriptions and analysis. An agent will utilize image_understanding tool.

#### 🔍 Research Assistant

![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/H7xDr9bklqMeOJqHXY3C_.png)

Answer challenging questions by leveraging advanced web search.

#### 📄 Document Processing


![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/jfzGoirxZCtqm9Q1LMsW9.png)

Convert PDF content to searchable text with OCR capabilities.

#### 🎥 Video Analysis

![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/pDDfV92yYoqHikx7aR9b4.png)

Answer questions about the contents of youtube videos.

#### ♟️ Chess Position Analysis

![image/png](https://cdn-uploads.huggingface.co/production/uploads/670d3f28bad52c952798b4c6/YStcIGwIX2CBQLZdbIwt7.png)

Provide chess move recommendations.

#### 🌤️ Weather Information
```
"What's the weather like in Tokyo today?"
```
Receive current weather conditions and forecasts.

### Technology Stack
- **Framework**: [smolagents](https://github.com/smol-ai/smolagents) for agent orchestration
- **Language Model**: Google Gemini 2.0 Flash
- **Frontend**: Gradio for web interface
- **Backend**: Python 3.10+
- **AI Models**: 
  - Gemini 2.0 Flash (Primary LLM)
  - Whisper (Audio Transcription)
  - FLUX.1-schnell (Image Generation)
  - EasyOCR (Text Recognition)

### Project Structure
```
power-agent/
├── agent.py          # Main agent class
├── app.py           # Gradio web interface
├── tools.py         # Tool library
├── utils.py         # Utility functions
├── requirements.txt # Dependencies
└── README.md        # This file
```

### Core Components

1. **PowerAgent** (`agent.py`): Main agent class that orchestrates all tools
2. **Tool Library** (`tools.py`): Collection of specialized tools for different tasks
3. **Web Interface** (`app.py`): Gradio-based user interface
4. **Utilities** (`utils.py`): Helper functions for formatting and display

## 🔍 Transparency Features

Power Agent provides full transparency in its decision-making process:

- **Tool Selection**: See which tools the agent chooses for each task
- **Reasoning Process**: Understand the agent's thought process
- **Source Attribution**: Know where information comes from
- **Audit Trail**: Complete visibility into the decision-making process

This transparency is particularly valuable for:
- **Enterprise Use**: Compliance and documentation requirements
- **Quality Assurance**: Verify accuracy and methodology
- **Learning**: Understand AI capabilities and limitations

## 🚀 Deployment

### Hugging Face Spaces
The easiest way to deploy Power Agent is on Hugging Face Spaces:

1. Fork this repository
2. Create a new Space on Hugging Face
3. Connect your forked repository
4. Add your API keys as Space secrets
5. Deploy automatically

### Local Deployment
For local deployment, follow the installation instructions above and run:
```bash
python app.py
```

### Adding New Tools
To add a new tool to Power Agent:

1. Create a new tool class in `tools.py`
2. Inherit from the `Tool` base class
3. Implement the required methods
4. Add the tool to the `tools` list in `agent.py`
5. Update documentation

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [smolagents](https://github.com/smol-ai/smolagents) - The amazing framework that powers this agent
- [Gradio](https://gradio.app/) - For easy to build web interface
- [Google Gemini](https://ai.google.dev/) - For powerful AI capabilities
- [Hugging Face](https://huggingface.co/) - For hosting and model access


- **Issues**: **Email**: innafomina43@gmail.com

## 🔮 Roadmap

### Planned Features
- [ ] Session persistence for conversations
- [ ] Video file upload support
- [ ] Advanced image editing capabilities
- [ ] RAG with custom knowledge base
- [ ] Financial data analysis tools
- [ ] Enhanced security with E2B sandbox
- [ ] Docker containerization
- [ ] API endpoints for integration

### Technical Improvements
- [ ] Model optimization for better performance
- [ ] Enhanced error handling and retry mechanisms
- [ ] Improved scalability for concurrent users
- [ ] Better caching and response optimization

---

**Made with ❤️ using [smolagents](https://github.com/smol-ai/smolagents)**

If you find this project useful, please consider giving it a ⭐ on GitHub!

