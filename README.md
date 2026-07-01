# 🦜🔗 LangChain Expression Language (LCEL) Translation Pipeline

A professional, hands-on learning repository designed to master **LangChain Expression Language (LCEL)**, LangChain prompt structures, model interfaces, and client-server architectures. This project demonstrates how to build a translation application, deploy it as a high-performance REST API using **LangServe / FastAPI**, and interact with it through an interactive **Streamlit** frontend.

---

## 📋 Table of Contents
- [📖 Learning Objectives](#-learning-objectives)
- [📚 Topics Covered](#-topics-covered)
- [🛠️ Technologies Used](#%EF%B8%8F-technologies-used)
- [📂 Repository Structure](#-repository-structure)
- [⚙️ Installation & Setup](#%EF%B8%8F-installation--setup)
- [🔐 Environment Variables](#-environment-variables)
- [🔄 Architecture & Workflow](#-architecture--workflow)
- [🧩 Key LCEL Concepts](#-key-lcel-concepts)
- [🚀 Running the Components](#-running-the-components)
  - [1. Jupyter Notebook](#1-jupyter-notebook)
  - [2. FastAPI LangServe Server](#2-fastapi-langserve-server)
  - [3. Streamlit Client App](#3-streamlit-client-app)
- [💡 What I Learned](#-what-i-learned)
- [🔮 Future Improvements](#-future-improvements)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [✍️ Author](#%EF%B8%8F-author)

---

## 📖 Learning Objectives
* Understand the core components of the **LangChain** ecosystem.
* Learn how to declare pipelines using the pipe (`|`) operator in **LCEL** (LangChain Expression Language).
* Build modular prompts with `ChatPromptTemplate` and parse string responses using `StrOutputParser`.
* Seamlessly expose LangChain chains as RESTful web APIs via **LangServe**.
* Connect client applications (Streamlit/Python requests) to deployed LangChain APIs.

---

## 📚 Topics Covered
* **Prompt Templates:** Constructing structured templates using `SystemMessage` and `HumanMessage`.
* **Output Parsers:** Standardizing LLM text outputs into clean, usable Python strings.
* **LCEL Chaining:** Chaining prompts, models, and parsers together in a single line.
* **REST APIs with LangServe:** Automatic route creation for LCEL runnables (including endpoints like `/invoke` and `/stream`).
* **Interactive Frontend:** Building streamlit interfaces to capture inputs and display server responses.
* **Observability & Tracing:** Integrating LangSmith for real-time model invocation logs and performance metrics.

---

## 🛠️ Technologies Used
* **Core Framework:** [LangChain](https://github.com/langchain-ai/langchain)
* **LLM Provider:** [ChatGroq](https://github.com/groq/groq-python) (running `llama-3.3-70b-versatile`)
* **API Deployment:** [FastAPI](https://fastapi.tiangolo.com/) & [LangServe](https://github.com/langchain-ai/langserve)
* **Web Frontend:** [Streamlit](https://streamlit.io/)
* **Development Tools:** Jupyter Notebook, python-dotenv, Uvicorn, Requests
* **Language:** Python 3.10+

---

## 📂 Repository Structure
```bash
LCEL/
│
├── simplellmLCEL.ipynb   # Jupyter Notebook for prompt/LCEL prototyping
├── serve.py              # FastAPI server exposing the LCEL chain via LangServe
├── client.py             # Streamlit client UI talking to the LangServe endpoint
├── requirements.txt      # Python dependencies for the project
├── theory.txt            # Concept notes on LangChain Expression Language
├── .env                  # Environment keys configuration (ignored by Git)
└── venv/                 # Local Python Virtual Environment (ignored by Git)
```

### File Explanations:
* **`simplellmLCEL.ipynb`**: The initial environment where API connection is established, prompts are designed, and the translation chain (`prompt | model | parser`) is prototyped.
* **`serve.py`**: Converts the prototyped chain into a scalable API. Using FastAPI and LangServe, it creates standard REST endpoints (`/chain/invoke`) for external clients.
* **`client.py`**: A light-weight Streamlit web app that provides a text input box, sends user requests to the server, and renders the translated text.
* **`requirements.txt`**: Declares package versions required to reproduce the environment.
* **`theory.txt`**: Reference notes explaining the fundamentals of LCEL logic.

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally on your machine:

### 1. Clone the Repository
```bash
git clone <repository-url>
cd LCEL
```

### 2. Create a Virtual Environment
Initialize a clean virtual environment to isolate the project dependencies:
```bash
# Windows
python -m venv venv

# macOS / Linux
python3 -m venv venv
```

### 3. Activate the Virtual Environment
```bash
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1

# Windows (Command Prompt)
.\venv\Scripts\activate.bat

# macOS / Linux
source venv/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Configure the Environment
Create a `.env` file in the root directory:
```bash
touch .env   # or manually create a file named .env
```
Populate the file with your keys (see the [Environment Variables](#-environment-variables) section below).

---

## 🔐 Environment Variables
The application reads keys securely from the `.env` file. You need a Groq Cloud account API key (or OpenAI if you decide to modify the model class).

Copy and paste the template below into your `.env` file:
```ini
# Groq API Configuration (Required for default model)
GROQ_API_KEY="your-groq-api-key-here"

# OpenAI Configuration (Optional)
OPENAI_API_KEY="your-openai-key-here"

# Hugging Face Token (Optional)
HF_TOKEN="your-huggingface-token-here"

# LangSmith Tracing & Observability (Recommended)
LANGCHAIN_API_KEY="your-langchain-api-key-here"
LANGCHAIN_PROJECT="GenAIAppWithLCEL"
LANGCHAIN_TRACING_V2="true"
```

---

## 🔄 Architecture & Workflow
The project follows a standard **Proto → Serve → Consume** architecture pattern:

```mermaid
graph TD
    subgraph Prototyping
        nb["simplellmLCEL.ipynb"] -->|Validate Chain| chain["prompt | model | parser"]
    end
    
    subgraph Server Deployment
        chain -->|Port to serve.py| fastapi["FastAPI & LangServe App"]
        fastapi -->|Exposes REST Route| route["/chain/invoke"]
    end
    
    subgraph Client Application
        route -->|HTTP POST Request| client["client.py Streamlit App"]
        client -->|User Input| user((User Web UI))
    end
```

1. **Jupyter Notebook (`simplellmLCEL.ipynb`):** Prototyping phase. Developers connect the Model, System prompt templates, and the Output Parser to test basic responses and verify key behaviors.
2. **Server (`serve.py`):** Deployment phase. The chain is structured as a FastAPI application using `langserve.add_routes()`. This automatically creates documentation (`/docs`), playground interface (`/chain/playground`), and standard request-response pathways (`/chain/invoke`).
3. **Client (`client.py`):** Consumer phase. A lightweight Streamlit app runs in the user's browser. It captures text inputs and sends HTTP POST requests to `/chain/invoke`, dynamically displaying the result.

---

## 🧩 Key LCEL Concepts
LangChain Expression Language (LCEL) provides a declarative way to compose chains of arbitrary complexity:

* **The Pipe Operator (`|`):** Implements the Unix pipe pattern. It passes the output of one component directly to the input of the next.
  ```python
  chain = prompt | model | parser
  ```
* **Runnable Interface:** Every component inside the chain implements the `Runnable` protocol, guaranteeing a standard set of methods:
  * `.invoke()`: Sync invocation with a single input.
  * `.stream()`: Streams chunks of response as they are generated.
  * `.batch()`: Invokes the chain on a list of inputs in parallel.
* **Implicit Type Conversion:** Strings are implicitly wrapped into message structures where appropriate, prompting templates to convert dictionary variables into structured prompt texts before passing them to the language model.

---

## 🚀 Running the Components

Ensure your virtual environment is active before running any command.

### 1. Jupyter Notebook
To explore and run the prototype environment:
```bash
jupyter notebook simplellmLCEL.ipynb
```
Select the virtual environment kernel and run the cells.

### 2. FastAPI LangServe Server
Launch the server to expose the chain routes:
```bash
python serve.py
```
* The API server will boot up at `http://127.0.0.1:8000`.
* You can access the interactive Swagger documentation at `http://127.0.0.1:8000/docs`.
* Test the chain interactively inside the LangServe playground at `http://127.0.0.1:8000/chain/playground/`.

### 3. Streamlit Client App
While the server is running, open a new terminal window, activate the virtual environment, and run:
```bash
streamlit run client.py
```
The client app will launch automatically in your default browser at `http://localhost:8501`.

---

## 💡 What I Learned
* **Declarative Chaining:** How LCEL eliminates messy helper functions, making the pipeline structure clean, legible, and easy to modify.
* **Production API Generation:** Setting up API routes manually can be tedious; LangServe handles the parsing, request schemas, and routes automatically.
* **Observability:** Configuring `LANGCHAIN_TRACING_V2` sends runs to LangSmith, which visualizes execution paths, helps isolate bottlenecks, and displays pricing/token counts.
* **Decoupled Architecture:** Using FastAPI backend separate from Streamlit frontend creates a clean division of concerns.

---

## 🔮 Future Improvements
- [ ] **Dynamic Language Selector:** Replace the static client translation target with a dynamic drop-down selector in the Streamlit UI.
- [ ] **Dynamic API Input:** Adjust the client payload so it uses the actual Streamlit input text rather than hardcoded mock parameters.
- [ ] **Chat Memory Support:** Incorporate `RunnableWithMessageHistory` to track conversational context.
- [ ] **Dockerization:** Containerize both the FastAPI backend and Streamlit frontend using a single Docker Compose setup.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a Pull Request.

---

## ✍️ Author
* **Naman-Bagoria17** - Generative AI Enthusiast
* Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/naman-bagoria/).
