

\# HumanWrite AI



A local AI-powered writing assistant built with Python,

Streamlit, and Ollama.



HumanWrite AI helps users improve their writing through

natural rewriting, paraphrasing, grammar correction,

summarization, and text expansion.



\## Features



\- AI-powered text humanization

\- Paraphrasing

\- Grammar and spelling correction

\- Text summarization

\- Text expansion

\- Four customizable writing tones

\- Adjustable rewriting strength

\- Real-time AI text generation

\- Multiple AI model selection

\- Light and dark modes

\- Local writing history

\- Text copying and downloading

\- Writing and performance statistics



\## AI Models



| Mode | Model |

| --- | --- |

| Fast | Qwen 2.5 1.5B |

| Quality | Qwen 2.5 3B |



\## Technology Stack



\- Python

\- Streamlit

\- Ollama

\- Qwen 2.5

\- HTML and CSS

\- JSON

\- Git and GitHub



\## Installation



\### 1. Clone the repository



```bash

git clone https://github.com/TranQuyHaiDo/humanwrite-ai.git

cd humanwrite-ai

```



\### 2. Create a virtual environment



```bash

python -m venv .venv

```



Activate the environment on Windows:



```bash

.venv\\Scripts\\activate

```



\### 3. Install dependencies



```bash

pip install -r requirements.txt

```



\### 4. Install Ollama



Download Ollama from:



https://ollama.com/



\### 5. Download the AI models



```bash

ollama pull qwen2.5:1.5b

ollama pull qwen2.5:3b

```



\### 6. Run the application



```bash

streamlit run app.py

```



Open http://localhost:8501 in your browser.



\## Privacy



HumanWrite AI uses local AI models through Ollama.

Text generation does not require a paid cloud AI API.



Writing history is stored locally in an unencrypted

JSON file and can be disabled or cleared by the user.



\## Limitations



\- AI-generated results may contain inaccuracies.

\- Processing speed depends on available hardware.

\- Text difference does not measure AI detection

&#x20; or writing quality.

\- The application currently runs locally.



\## Development Roadmap



\- \[x] Core writing assistant

\- \[x] Local AI integration

\- \[x] Advanced writing tools

\- \[x] Minimalist user interface

\- \[x] Multiple AI models

\- \[x] Real-time text generation

\- \[ ] Comprehensive testing

\- \[ ] Public deployment



\## Project Status



Version 4.0 - Working local prototype.



\## Author



Developed by TranQuyHaiDo with AI-assisted development

as part of a software engineering learning journey.



