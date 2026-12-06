
# HumanWrite AI

**Better writing. Less effort.**

A privacy-focused AI writing assistant powered by local large language models.

![Version](https://img.shields.io/badge/version-4.0-black)
![Python](https://img.shields.io/badge/Python-3776AB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B)
![Ollama](https://img.shields.io/badge/Ollama-000000)
![Status](https://img.shields.io/badge/status-active-success)

## Overview

HumanWrite AI is a local AI-powered writing assistant designed to improve writing clarity, readability, and fluency without requiring a paid cloud AI API.

## Application Screenshots

### Light Mode

![Light Mode](screenshots/light-mode.png)

### Dark Mode

![Dark Mode](screenshots/dark-mode.png)

### AI Writing Demonstration

![AI Demonstration](screenshots/demo.png)

## Features

- Natural text rewriting
- Intelligent paraphrasing
- Grammar and spelling correction
- Text summarization
- Text expansion
- Four customizable writing tones
- Adjustable rewriting strength
- Real-time text generation
- Multiple AI models
- Light and dark modes
- Local writing history
- Text copying and downloading
- Writing performance statistics

## AI Models

| Mode | Model | Purpose |
| --- | --- | --- |
| Fast | Qwen 2.5 1.5B | Quick everyday editing |
| Quality | Qwen 2.5 3B | More complex rewriting |

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application logic |
| Streamlit | Web interface |
| Ollama | Local AI inference |
| Qwen 2.5 | Language models |
| HTML and CSS | Interface styling |
| JSON | Local history storage |
| Git | Version control |
| GitHub | Source code hosting |

## Getting Started

### Prerequisites

- Python
- Git
- Ollama

### 1. Clone the repository

```bash
git clone https://github.com/TranQuyHaiDo/humanwrite-ai.git
cd humanwrite-ai
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Ollama

Download Ollama from:

https://ollama.com/

### 5. Download the AI models

```bash
ollama pull qwen2.5:1.5b
ollama pull qwen2.5:3b
```

### 6. Launch the application

```bash
streamlit run app.py
```

Open http://localhost:8501 in your browser.

## Privacy

HumanWrite AI processes text locally through Ollama.

Writing history is stored locally in an unencrypted JSON file. Users can clear their previous writing results.

Private writing history and local Python environments are excluded from the GitHub repository.

## Limitations

- AI-generated text may contain inaccuracies.
- Processing speed depends on available hardware.
- Text difference is not an AI detection score.
- Public deployment is not currently available.

## Development Roadmap

- [x] Core application
- [x] Local AI integration
- [x] Advanced writing tools
- [x] Minimalist interface
- [x] Multiple AI models
- [x] Real-time generation
- [x] GitHub publication
- [ ] Comprehensive testing
- [ ] Public deployment

## Author

Developed by **TranQuyHaiDo** with AI-assisted development as part of a software engineering learning journey.

---

HumanWrite AI | Version 4.0
