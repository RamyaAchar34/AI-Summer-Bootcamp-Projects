# 🚀 AI Summer Bootcamp – Generative AI Projects

A collection of hands-on Generative AI projects developed during my **AI Summer Bootcamp**, where I explored building AI-powered applications and automating workflows using **Langflow, Large Language Models (LLMs), SQL integration, web search, conversational memory, and webhook integrations**.

This bootcamp provided practical exposure to how different AI components can be connected to create interactive applications, process user queries, retrieve information, work with databases, maintain conversational context, and communicate with external systems.

The repository contains five workflow-based projects, each focusing on a different application of Generative AI.

---

## 📌 About the Bootcamp

The AI Summer Bootcamp focused on practical learning and exploring how Generative AI can be applied to real-world use cases.

Throughout the sessions, I worked with visual AI workflow development and learned how to connect different components to build functional AI applications.

The key areas explored included:

- Generative AI and Large Language Models (LLMs)
- AI chatbot development
- Prompt engineering and prompt templates
- Langflow workflow development
- Local LLM integration using Ollama
- SQL database connectivity and natural-language-to-SQL workflows
- Web search integration with AI applications
- Conversational memory and chat history management
- Webhook integration and API-based communication
- Connecting multiple components to build end-to-end AI workflows

---

# 📂 Projects Overview

## 1. 💬 Basic AI Chatbot

**Objective:** Build an interactive AI chatbot capable of understanding user messages and generating conversational responses.

### Description

This project focuses on developing a basic conversational AI application using Langflow and a Large Language Model.

The workflow connects three main components: Chat Input, Language Model, and Chat Output.

When a user enters a message, it is passed to the language model, which processes the input and generates a response. The response is then displayed through the chat output component.

### Workflow Components
- **Chat Input:** Accepts messages from the user.
- **Language Model:** Processes the input and generates an AI response.
- **Chat Output:** Displays the generated response in the chat interface.

### Technologies & Concepts
- Langflow
- Large Language Models (LLMs)
- Ollama
- Llama 3.2 (3B)
- Prompt configuration
- Conversational AI

### Key Learning Outcomes
- Understanding the basic architecture of an AI chatbot.
- Connecting input, processing, and output components.
- Integrating a locally hosted language model.
- Understanding how prompts influence AI-generated responses.
- Building a simple conversational workflow.

---

## 2. 🗄️ SQL AI Assistant

**Objective:** Develop an AI-powered workflow that converts natural-language questions into SQL queries and retrieves information from a database.

### Description

This project explores how Generative AI can simplify database interaction by allowing users to ask questions in natural language instead of manually writing SQL queries.

The workflow uses prompt templates and language models to generate SQL queries based on a database schema and the user's question.

The generated query is passed to the SQL Database component for execution. The workflow also includes a parsing and text-output path for handling database schema information.

The SQL generation prompt is configured to produce MySQL SELECT queries, include a LIMIT clause, and avoid data-modification statements.

### Workflow Components
- **Chat Input:** Accepts natural-language questions.
- **Prompt Template:** Structures the database schema and user question into a query-generation prompt.
- **Language Model:** Generates the SQL query.
- **SQL Database:** Executes the generated query against the connected database.
- **Parser:** Extracts and formats text from structured data.
- **Text Input / Text Output:** Supports the schema-processing path.
- **Chat Output:** Displays the response.

### Technologies & Concepts
- Langflow
- Large Language Models (LLMs)
- Ollama
- Llama 3.2 (3B)
- MySQL
- SQLAlchemy-compatible database connectivity
- Natural Language to SQL
- Prompt Engineering
- Database Integration

### Key Learning Outcomes
- Understanding how LLMs can translate natural-language questions into SQL queries.
- Connecting AI workflows with relational databases.
- Understanding the role of database schemas in SQL generation.
- Designing structured prompts for query generation.
- Executing AI-generated SQL queries.
- Exploring how AI can make database interaction more accessible.

---

## 3. 🌐 AI Web Search Assistant

**Objective:** Build an AI-powered assistant that combines web search capabilities with language models to process user queries and generate responses.

### Description

This project explores how external web search functionality can be integrated into an AI workflow.

Instead of relying only on the language model's existing knowledge, the workflow connects a web search component with an LLM to support information retrieval and response generation.

The user's query is processed through the workflow, and the Web Search component is used to retrieve relevant information. A prompt template structures the information for the language model, which generates the final response.

### Workflow Components
- **Chat Input:** Accepts the user's question.
- **Language Model:** Supports query processing.
- **Web Search:** Retrieves relevant information from the web.
- **Prompt Template:** Structures the search information and input for response generation.
- **Parser:** Extracts and formats text.
- **Language Model:** Generates the final response.
- **Chat Output:** Displays the generated answer.

### Technologies & Concepts
- Langflow
- Large Language Models (LLMs)
- Ollama
- Llama 3.2 (3B)
- Web Search Integration
- Prompt Templates
- Information Retrieval
- AI-powered Search

### Key Learning Outcomes
- Understanding how web search can extend an AI application's information retrieval capabilities.
- Connecting external search functionality with LLMs.
- Passing retrieved information into prompt templates.
- Building workflows that combine information retrieval and response generation.
- Exploring AI-assisted information discovery.

---

## 4. 🧠 Memory-Based AI Chatbot

**Objective:** Develop a conversational AI assistant that can store and retrieve previous chat messages to maintain conversation context.

### Description

This project focuses on improving chatbot interactions by introducing conversational memory.

A normal chatbot generally processes the current user message, whereas a memory-based chatbot can use previous conversation history to generate more context-aware responses.

The workflow uses Message History components to store and retrieve conversations. The retrieved history is passed into a prompt template along with the user's latest message.

The language model then generates a response using the available conversation context.

### Workflow Components
- **Chat Input:** Accepts new user messages.
- **Message History:** Stores previous conversation messages.
- **Message History Retrieval:** Retrieves stored messages for contextual processing.
- **Prompt Template:** Combines conversation history with the latest user input.
- **Language Model:** Generates a context-aware response.
- **Chat Output:** Displays the AI-generated response.

### Technologies & Concepts
- Langflow
- Large Language Models (LLMs)
- Ollama
- Llama 3.2 (3B)
- Conversational Memory
- Chat History Management
- Prompt Engineering
- Context-aware AI

### Key Learning Outcomes
- Understanding the importance of conversational context.
- Learning how chat history can be stored and retrieved.
- Connecting memory components with language models.
- Using conversation history in prompt templates.
- Exploring how memory can improve multi-turn chatbot interactions.

---

## 5. 🔗 AI Webhook Integration

**Objective:** Build a webhook-based AI workflow that can receive data from external applications through HTTP requests and process it using a language model.

### Description

This project explores how AI workflows can communicate with external applications and services through webhook integration.

A webhook provides a way for an external system to send information to a workflow through an HTTP request.

The Langflow workflow includes a Webhook component that receives incoming payload data. The received information is processed by a language model, and the output is formatted using a Parser component before being passed to the chat output.

This demonstrates how an AI workflow can be connected to external systems instead of relying only on direct user interaction through a chat interface.

### Workflow Components
- **Webhook:** Receives incoming data through an HTTP POST request.
- **Language Model:** Processes the received information and generates a response.
- **Parser:** Extracts and formats the generated text.
- **Chat Output:** Displays the processed response.

### Technologies & Concepts
- Langflow
- Large Language Models (LLMs)
- Ollama
- Llama 3.2 (3B)
- Webhooks
- HTTP POST Requests
- API Integration
- JSON Payloads
- Workflow Automation

### Key Learning Outcomes
- Understanding how webhooks work.
- Learning how external applications communicate with AI workflows.
- Understanding HTTP POST requests and JSON payloads.
- Connecting webhook inputs with language models.
- Exploring event-driven AI workflow integration.
- Understanding how AI applications can be incorporated into automation pipelines.

---

# 🛠️ Tools & Technologies Used

| Technology | Application |
|---|---|
| **Langflow** | Visual development and connection of AI workflows |
| **Ollama** | Running local Large Language Models |
| **Llama 3.2 (3B)** | Language model used in the workflows |
| **MySQL** | Relational database integration |
| **SQLAlchemy** | SQL database connectivity |
| **Prompt Templates** | Structuring instructions and user inputs for LLMs |
| **Web Search** | Retrieving information from external sources |
| **Webhooks** | Connecting AI workflows with external applications |
| **JSON** | Representing and exchanging workflow and request data |
| **GitHub** | Project documentation and version control |

---

# 📚 Skills & Concepts Gained

Working on these projects helped me gain practical exposure to several important areas of Generative AI.

### 1. LLM Application Development
- Understanding how Large Language Models process user inputs.
- Building conversational AI applications.
- Integrating language models into visual workflows.

### 2. Prompt Engineering
- Creating structured prompt templates.
- Providing instructions and context to language models.
- Controlling the format and nature of AI-generated outputs.

### 3. AI Workflow Automation
- Connecting multiple AI components.
- Designing input-processing-output workflows.
- Understanding how different components communicate with each other.

### 4. Database Integration
- Connecting AI applications with SQL databases.
- Exploring natural-language-to-SQL query generation.
- Understanding database schema-based query generation.

### 5. Information Retrieval
- Integrating web search into AI applications.
- Retrieving external information.
- Combining retrieved information with LLM-generated responses.

### 6. Conversational Memory
- Storing and retrieving chat history.
- Maintaining conversation context.
- Developing context-aware chatbot workflows.

### 7. API & Webhook Integration
- Understanding HTTP POST requests.
- Working with JSON payloads.
- Connecting external applications with AI workflows.

---

# 🎯 Overall Learning Experience

The AI Summer Bootcamp gave me an opportunity to move beyond theoretical understanding and explore how Generative AI applications are built in practice.

Through these five projects, I gained hands-on exposure to connecting language models with different components and services, designing AI workflows, structuring prompts, integrating databases, retrieving external information, maintaining conversational context, and exploring webhook-based communication.

One of my biggest takeaways was understanding that building an AI application involves more than simply using a language model. It also requires connecting the right components, managing inputs and outputs, providing relevant context, and designing workflows that solve specific problems.

These projects strengthened my understanding of Generative AI application development and motivated me to explore more advanced areas such as RAG, AI agents, and intelligent workflow automation.

---

# 📁 Repository Structure

```text
AI-Summer-Bootcamp-Projects/
│
├── README.md
│
├── 01-Basic-AI-Chatbot/
│   ├── Chatbot Flow.json
│   └── README.md
│
├── 02-SQL-AI-Assistant/
│   ├── Sql Flow.json
│   └── README.md
│
├── 03-Web-Search-AI-Assistant/
│   ├── Websearch Flow.json
│   └── README.md
│
├── 04-Memory-Chatbot/
│   ├── Memory Chatbot Flow.json
│   └── README.md
│
└── 05-Webhook-Integration/
    ├── Webhook Flow.json
    └── README.md
```

---

# 🚀 Future Exploration

Building on the concepts explored during this bootcamp, I look forward to expanding my knowledge in:

- Retrieval-Augmented Generation (RAG)
- AI Agents and Multi-Agent Systems
- LangChain and LLM Application Development
- Advanced Prompt Engineering
- AI-powered Business Process Automation
- Intelligent Data Retrieval and Processing

---

---

## 👩‍💻 Author

**Ramya Achar**  
Aspiring Data Analyst | Machine Learning & Generative AI Enthusiast

Passionate about Data Science, Artificial Intelligence, Machine Learning, and building practical AI-powered solutions.

📌 **Connect with me:**

- 💼 **LinkedIn:** [Ramya Achar](https://www.linkedin.com/in/ramya-achar-916b8b327)
- 🐙 **GitHub:** [RamyaAchar34](https://github.com/RamyaAchar34)

---

⭐ If you find this repository helpful, feel free to explore the projects and connect with me!
