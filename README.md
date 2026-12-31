# AI Productivity Toolkit

An AI-powered productivity application built with Python, Google Gemini API, and Google Colab. It brings five practical AI assistants together behind one interactive menu.

## Features

1. **Text Summarizer** – creates concise summaries while retaining key points.
2. **Email Writer** – drafts clear, polite emails from a purpose and recipient.
3. **Resume Assistant** – generates a resume summary, suggests relevant skills, and provides improvement tips based on the details supplied.
4. **Coding Assistant** – generates readable code, explains it, and provides an example output.
5. **Research Assistant** – produces a structured topic overview with applications, benefits, challenges, and a conclusion.

## Tech Stack

- Python
- Google Gemini API
- `google-genai` Python SDK
- Google Colab

## Run in Google Colab

1. Open the notebook: [AI_Productivity_Toolkit.ipynb](AI_Productivity_Toolkit.ipynb).
2. Add your Gemini API key to Colab **Secrets** using the name `GEMINI_API_KEY`.
3. Enable notebook access to that secret.
4. Run the setup and client-connection cells.
5. Run the cells that define the five assistant functions.
6. Run the interactive menu and select an option from 1 to 5.

Install the SDK in Colab:

```python
!pip install -q google-genai
```

The notebook reads the API key from Colab Secrets:

```python
from google.colab import userdata
API_KEY = userdata.get("GEMINI_API_KEY")
```

**Security:** Never paste your API key directly into notebook code or commit it to GitHub. Keep it in Colab Secrets.

## Project Structure

```text
AI-Productivity-Toolkit/
├── AI_Productivity_Toolkit.ipynb
└── README.md
```

## Notes

- An internet connection and a valid Gemini API key are required for model responses.
- Model availability and API usage limits depend on the Google AI account and may change.
- Review AI-generated content before using it, especially resume details, code, and research information.

## Author

Dhanush Vaka

Built as a practical project for the Codomax Generative AI Internship – Module 02: Prompt Engineering & AI Productivity.
