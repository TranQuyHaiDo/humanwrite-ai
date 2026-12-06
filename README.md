

\# HumanWrite AI



\*\*Better writing. Less effort.\*\*



A privacy-focused AI writing assistant powered by local large language models.



!\[Version](https://img.shields.io/badge/version-4.0-black)

!\[Python](https://img.shields.io/badge/Python-3776AB)

!\[Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B)

!\[Ollama](https://img.shields.io/badge/Ollama-000000)

!\[Status](https://img.shields.io/badge/status-active-success)



\## Overview



HumanWrite AI is a local AI-powered writing assistant designed to improve writing clarity, readability, and fluency without requiring a paid cloud AI API.



\## Features



\- Natural text rewriting

\- Intelligent paraphrasing

\- Grammar and spelling correction

\- Text summarization

\- Text expansion

\- Four customizable writing tones

\- Adjustable rewriting strength

\- Real-time text generation

\- Multiple AI models

\- Light and dark modes

\- Local writing history

\- Text copying and downloading

\- Writing performance statistics



\## AI Models



| Mode | Model | Purpose |

| --- | --- | --- |

| Fast | Qwen 2.5 1.5B | Quick everyday editing |

| Quality | Qwen 2.5 3B | More complex rewriting |



\## Technology Stack



| Technology | Purpose |

| --- | --- |

| Python | Application logic |

| Streamlit | Web interface |

| Ollama | Local AI inference |

| Qwen 2.5 | Language models |

| CSS | Interface styling |

| JSON | Local history storage |

| Git | Version control |



\## Getting Started



\### Prerequisites



\- Python

\- Git

\- Ollama



\### Installation



Clone the repository:



```bash

git clone https://github.com/TranQuyHaiDo/humanwrite-ai.git

cd humanwrite-ai

```



Create a virtual environment:



```bash

python -m venv .venv

```



Activate the environment on Windows:



```bash

.venv\\Scripts\\activate

```



Install dependencies:



```bash

pip install -r requirements.txt

```



Install Ollama from https://ollama.com/



Download the AI models:



```bash

ollama pull qwen2.5:1.5b

ollama pull qwen2.5:3b

```



Launch the application:



```bash

streamlit run app.py

```



Open http://localhost:8501 in your browser.



\## Privacy



AI processing takes place locally through Ollama.



Writing history is stored locally in an unencrypted JSON file. Users can disable history saving or clear previous results.



\## Limitations



\- AI-generated text may contain inaccuracies.

\- Performance depends on available hardware.

\- Text difference is not an AI detection score.

\- Public deployment is not currently available.



\## Development Roadmap



\- \[x] Core application

\- \[x] Local AI integration

\- \[x] Advanced writing tools

\- \[x] Minimalist interface

\- \[x] Multiple AI models

\- \[x] Real-time generation

\- \[x] GitHub publication

\- \[ ] Comprehensive testing

\- \[ ] Public deployment



\## Author



Developed by \*\*TranQuyHaiDo\*\* with AI-assisted development as part of a software engineering learning journey.



\---



HumanWrite AI | Version 4.0



