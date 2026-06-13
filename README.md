# 🔬 ResearchMind – Multi-Agent AI Research Assistant

ResearchMind is a **Multi-Agent AI Research System** built using **LangChain**, **OpenAI GPT-4o Mini**, **Tavily Search API**, **BeautifulSoup**, and **Streamlit**.

The application automatically performs end-to-end research by assigning specialized AI agents to different tasks:

* 🔍 Search the web for reliable information
* 📄 Read and scrape the best source
* ✍️ Generate a professional research report
* 🧐 Critically review and score the report

---

# 🚀 Features

* 🤖 Multi-Agent Architecture using LangChain
* 🔎 Real-time Web Search with Tavily API
* 🌐 Intelligent Website Scraping
* 📝 AI-powered Research Report Generation
* 📊 Automatic Research Critique & Scoring
* 🎨 Modern Streamlit User Interface
* 📥 Download Research Report (.md)

---

# 🏗️ Project Architecture

```
                    User Topic
                         │
                         ▼
                🔍 Search Agent
                         │
                         ▼
                📄 Reader Agent
                         │
                         ▼
                ✍️ Writer Chain
                         │
                         ▼
                🧐 Critic Chain
                         │
                         ▼
                 Final Research Report
```

---

# 📂 Project Structure

```
ResearchMind/
│
├── app.py                 # Streamlit Application
├── agents.py              # Agent & Chain Definitions
├── workflow.py            # Research Pipeline
├── tools.py               # Search & Scraping Tools
├── .env                   # API Keys
├── requirements.txt
├── README.md
└── assets/
```

---

# ⚙️ Technologies Used

* Python
* LangChain
* OpenAI GPT-4o Mini
* Tavily Search API
* BeautifulSoup4
* Requests
* Streamlit
* Rich
* python-dotenv

---

# 🧠 Multi-Agent Workflow

## 1️⃣ Search Agent

Uses the Tavily Search API to gather the latest and most reliable information about the research topic.

**Responsibilities**

* Search the web
* Find trusted resources
* Return titles, URLs, and snippets

---

## 2️⃣ Reader Agent

Selects the best URL from search results and scrapes the webpage using BeautifulSoup.

**Responsibilities**

* Visit the source
* Extract clean textual content
* Remove ads, scripts, and navigation elements

---

## 3️⃣ Writer Chain

Uses GPT-4o Mini to create a detailed research report.

### Report Structure

* Introduction
* Key Findings
* Conclusion
* Sources

---

## 4️⃣ Critic Chain

Reviews the generated report and provides constructive feedback.

### Evaluation Includes

* Overall Score
* Strengths
* Areas for Improvement
* Final Verdict

---

# 🖥️ User Interface

The Streamlit application includes:

* Modern Dark Theme
* Live Pipeline Visualization
* Progress Indicators
* Expandable Raw Results
* Final Research Report
* Critic Feedback
* Markdown Report Download

---

# 🔑 Environment Variables

Create a `.env` file in the project root.

```env
OPENAI_API_KEY=your_openai_api_key

TAVILY_API_KEY=your_tavily_api_key
```

---

# 📦 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/ResearchMind.git
```

Move into the project directory

```bash
cd ResearchMind
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run the Streamlit App

```bash
streamlit run app.py
```

---

# 💻 Example Usage

Enter a research topic such as:

```
Artificial General Intelligence
```

or

```
Quantum Computing in Healthcare
```

or

```
Climate Change Technologies
```

The pipeline automatically:

1. Searches the web
2. Scrapes the best article
3. Writes a research report
4. Reviews the report
5. Allows downloading the final report

---

# 📊 Output Example

```
Research Topic:
Artificial Intelligence in Healthcare

✔ Search Results

✔ Scraped Content

✔ Final Research Report

✔ Critic Score

Score: 9/10
```

---

# 📈 Future Improvements

* PDF Report Export
* Multi-source Research Aggregation
* Citation Generation (APA/IEEE)
* Research Memory using Vector Database
* RAG Integration
* LangGraph Workflow
* Multi-LLM Support
* Image & Chart Extraction
* Research History Dashboard
* Agent Memory

---

# 📚 Dependencies

```
langchain

langchain-openai

streamlit

beautifulsoup4

requests

tavily-python

python-dotenv

rich
```

---

# 🎯 Skills Demonstrated

* Multi-Agent AI Systems
* Agentic AI
* LangChain
* Prompt Engineering
* LLM Orchestration
* Web Scraping
* API Integration
* Streamlit Development
* Python Programming
* Research Automation

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```
git checkout -b feature-name
```

3. Commit changes

```
git commit -m "Added new feature"
```

4. Push to GitHub

```
git push origin feature-name
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Ashish Kumar**

**Data Science | AI | Machine Learning | Business Intelligence**

If you found this project useful, consider giving it a ⭐ on GitHub!
