# Setup Local Develop Environment

**Some useful libraries:**

* [LangChain Docs](https://docs.langchain.com/oss/python/langchain/overview): LangChain **DOCS** main page
* [LangChain Reference](https://reference.langchain.com/python/langchain): LangChain **API** reference main page
* [`langchain-core` Reference](https://reference.langchain.com/python/langchain-core): LangChain Core components **API** reference
* [`langchain-google-genai` Docs](https://docs.langchain.com/oss/python/integrations/providers/google): Google's Gemini DOCS Integration with LangChain
* [`langchain-google-genai` Reference](https://reference.langchain.com/python/langchain-google-genai): Google's Gemini API Reference

## Prerequisites

**Before you start, make sure you have:**

* Python 3.8+ and others installed on your machine
* VS Code with the [Python extension](https://marketplace.visualstudio.com/items?itemName=ms-python.python) installed

```bash
sudo apt install python3
sudo apt install python3-pip
sudo apt install python3-venv
```

## Project Setup

In this project we use one environment `venv` for each lab, but you can use another approach such as Poetry or Pipenv.

Example below is for "restaurant-recommendation-system", but choose the right place / folder for each lab.

### 1. Create a new project folder

* Open VS Code
* Open a terminal (Ctrl+' or View > Terminal)
* Create and navigate to your project to specific folder:

```bash
cd ~/workspace

mkdir restaurant-recommendation-system

cd restaurant-recommendation-system
```

### 2. Create a Python virtual environment

```bash
# Create venv per Lab
python3 -m venv venv
```

### 3. Activate a specific `venv` with command line or select a Global Python interpreter in VS Code

**Activate with command**:

```bash
cd ~/workspace/restaurant-recommendation-system

# Activate venv environment on macOS/Linux:
source venv/bin/activate

# Activate venv environment on Windows:
venv\Scripts\activate

# Exit venv environment
deactivate
```

OR

**select the Python interpreter in VS Code:**

* Press `Ctrl+Shift+P` and search for "Python: Select Interpreter"
* Choose the one from your `venv` folder:

~/workspace/restaurant-recommendation-system/venv

### 4. Create a `requirements.txt` for your dependencies in the lab root folder

```text
python-dotenv==1.2.2
numpy==2.4.0
matplotlib==3.10.9
ibm-watsonx-ai==1.5.12
```

### 5. install Requirements

```bash
pip install -r requirements.txt
```

Emoji Icons (Simplest):

⚠️ Warning/Attention
🚨 Danger/Alert
❌ Error
⛔ Prohibited/Stop
🔴 Critical
⚡ Urgent
