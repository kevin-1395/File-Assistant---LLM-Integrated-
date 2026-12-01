# LLM-Powered File System Assistant

An LLM-powered file system assistant built using Python and Jupyter Notebook. This project allows users to manage and interact with files using natural language instructions. It uses an LLM through the OpenRouter API and Python tool/function calling to perform file operations.

## Features

- **Read Files:** Extract text and metadata from PDF, TXT, and DOCX files.
- **List Files:** Display files in a directory, with optional extension filtering.
- **Write Files:** Create new files and write content to them, automatically creating directories when needed.
- **Search Files:** Search for keywords inside files using case-insensitive matching and return relevant context.
- **LLM Integration:** Use natural language instructions to perform file operations through LLM function calling.
- **Error Handling:** Handle unsupported file types, missing files, and other file operation errors.

## Project Structure

```text
LLM-Powered-File-System-Assistant/
│
├── LLM_File_System_Assistant.ipynb   # Main Jupyter Notebook
├── requirements.txt                 # Python dependencies
├── README.md                        # Project documentation
│
└── LLM_File_Assistant/              # Working directory for file operations
    ├── resumes/
    │   ├── resume1.txt
    │   └── resume2.txt
    └── output/
        └── summary.txt
```

*Note: The working directory and sample files may be created automatically when you run the notebook.*

## Technologies Used

- Python
- Jupyter Notebook
- OpenRouter API
- OpenAI Python SDK
- PyPDF
- python-docx
- Python standard libraries (`os`, `pathlib`, `json`)

## Requirements

- Python 3.10 or later
- Jupyter Notebook or JupyterLab
- An OpenRouter API key
- Internet connection for LLM functionality

## Installation and Setup

### 1. Clone the Repository

```bash
git clone 
cd LLM-Powered-File-System-Assistant
```

Replace `` with your actual GitHub repository URL.

### 2. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**macOS/Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the OpenRouter API Key

Create an API key from [OpenRouter](https://openrouter.ai/).

The notebook uses the OpenAI Python SDK with OpenRouter's compatible API endpoint.

Configure the client in the notebook:

```python
import getpass
from openai import OpenAI

api_key = getpass.getpass("Enter your OpenRouter API key: ")

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=api_key
)
```

Set the model to one available on OpenRouter that supports tool calling. For example:

```python
MODEL = "openai/gpt-4o-mini"
```

Do not share your API key or commit it to GitHub.

### 5. Run the Jupyter Notebook

Start Jupyter:

```bash
jupyter notebook
```

Open `LLM_File_System_Assistant.ipynb` and execute the cells in order.

## Usage

The project provides four main file operation functions.

### 1. Read a File

Read the contents and metadata of a supported file.

```python
result = read_file("resumes/resume1.txt")
print(result)
```

Supported formats:
- PDF
- TXT
- DOCX

### 2. List Files

List all files in a directory:

```python
files = list_files("resumes")
print(files)
```

Filter by file extension:

```python
pdf_files = list_files("resumes", extension=".pdf")
print(pdf_files)
```

### 3. Write a File

Create a new file and write content to it:

```python
result = write_file(
    "output/summary.txt",
    "This is a sample summary."
)

print(result)
```

### 4. Search Inside a File

Search for a keyword and retrieve matching text with surrounding context:

```python
result = search_in_file(
    "resumes/resume1.txt",
    "Python"
)

print(result)
```

## LLM-Powered Natural Language Interaction

The LLM integration allows users to request file operations using ordinary language. The model identifies the appropriate function, generates the required arguments, and invokes the corresponding Python tool.

Example requests:

```text
Read all the resumes in the resumes folder.

Find candidates who have Python experience.

Search all resume files for the keyword "Machine Learning".

Create a summary file containing the details of candidates
with Python experience.
```

The assistant uses function calling to select and execute the appropriate file operation.

## Error Handling and Safety

- Checks whether requested files and directories exist.
- Handles unsupported file formats.
- Returns structured results and error messages.
- Creates required directories when writing files.
- Restricts file operations to the configured project working directory, helping prevent unintended access to files outside it.

## How It Works

1. The user submits a natural language request.
2. The LLM interprets the request and selects an appropriate tool.
3. The assistant executes the corresponding Python function.
4. The function returns its result.
5. The LLM uses the result to generate a response for the user.

## Future Improvements

- Support additional file formats such as Excel and CSV.
- Add semantic search across multiple documents.
- Build a web-based interface using Streamlit or Gradio.
- Add document summarization and candidate comparison.
- Support multiple LLM providers.

## Author

**KEVIN PREETHAM**

## License

This project is intended for educational and learning purposes. Add a license such as MIT if you plan to distribute it as an open-source project.