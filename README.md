# LLM-Gemini-Demo
This is a POC work for showing how to integrate Gemini model using API and send propts to do communication 

# Research Article Summarizer and Q/A

A Jupyter Notebook application that uses Google's Gemini AI to summarize research articles and maintain conversational context for follow-up questions.

## Features

- **Article Summarization**: Automatically summarizes research paragraphs using Gemini AI
- **Conversation History**: Maintains context across multiple prompts for coherent follow-up questions
- **Sequential Questioning**: Ask follow-up questions that reference previous responses
- **Text Wrapping**: Clean output formatting with automatic text wrapping to prevent horizontal scrolling

## Prerequisites

- Python 3.7+
- Jupyter Notebook or JupyterLab
- Google Gemini API key

## Installation

1. Clone this repository or download the notebook file

2. Install required dependencies:
```bash
pip install -q -U google-genai
```

## Setup

1. Obtain a Google Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey)

2. Open `research_article_summarizer.ipynb` in Jupyter

3. In the API key cell, replace the placeholder with your actual API key:
```python
GEMENI_API_KEY = "your-api-key-here"
```

## Usage

The notebook is organized into sequential cells:

### 1. Install Dependencies
```python
!pip install -q -U google-genai
```

### 2. Configure API Key
Set your Gemini API key with validation:
```python
GEMENI_API_KEY = "your-api-key-here"
# Validate API key
if not GEMENI_API_KEY or GEMENI_API_KEY.strip() == "":
    raise ValueError("ERROR: GEMENI_API_KEY is null or empty. Please provide a valid API key.")

print("API Key validated successfully.")
```

### 3. Initialize Client
Import libraries and set up the Gemini client:
```python
from google import genai
import textwrap
client = genai.Client(api_key=GEMENI_API_KEY)
conversation = []
```

### 4. Use the `ask_gemini()` Function
The main function maintains conversation history and handles API calls:
```python
def ask_gemini(prompt, conversation_history=conversation, model_name="gemini-2.0-flash"):
    # Sends prompts and maintains conversation context
    ...
```

### 5. Run Sequential Prompts
Execute cells in order to see the conversation flow:

#### Example 1: AI Technology Article

**First Prompt** - Summarize an article:
```python
## Example 1: AI Technology Article
prompt1 = """Summarize this paragraph:
"Artificial intelligence (AI) has become a transformative force across industries, enabling automation,
predictive analytics, and intelligent decision-making. Rapid advancements in deep learning and
natural language processing have enhanced systems for image recognition, speech understanding,
and text generation. However, challenges related to data privacy, bias, and model transparency persist."
"""
summary1 = ask_gemini(prompt1)
print("\nGemini Response 1:")
print(textwrap.fill(summary1, width=80))
```

**Second Prompt** - Extract key points from the previous response:
```python
prompt2 = "Now extract the three main points from the summary you just provided."
key_points = ask_gemini(prompt2)
print("\nGemini Response 2:")
print(textwrap.fill(key_points, width=80))
```

**Third Prompt** - Create a concise summary:
```python
prompt3 = "Combine everything into a concise two-sentence summary."
final_summary = ask_gemini(prompt3)
print("\nGemini Response 3:")
print(textwrap.fill(final_summary, width=80))
```

#### Example 2: Climate Change Research

**Fourth Prompt** - Summarize climate change article:
```python
## Example 2: Climate Change Research
prompt4 = """Summarize this paragraph:
"Climate change represents one of the most significant challenges facing humanity 
in the 21st century. Rising global temperatures have led to increased frequency of 
extreme weather events, melting polar ice caps, and rising sea levels threatening 
coastal communities. Scientific consensus indicates that human activities, 
particularly greenhouse gas emissions from fossil fuel combustion, are the primary 
drivers of these changes. Mitigation strategies include transitioning to renewable 
energy sources, improving energy efficiency, and implementing carbon capture 
technologies."
"""
final_summary = ask_gemini(prompt4)
print("\nGemini Response 4:")
print(textwrap.fill(final_summary, width=80))
```

**Fifth Prompt** - Extract key points:
```python
prompt5 = "Now extract the three main points from the summary you just provided."
key_points = ask_gemini(prompt5)
print("\nGemini Response 5:")
print(textwrap.fill(key_points, width=80))
```

**Sixth Prompt** - Create final summary:
```python
prompt6 = "Combine everything into a concise two-sentence summary."
key_points = ask_gemini(prompt6)
print("\nGemini Response 6:")
print(textwrap.fill(key_points, width=80))
```

## How It Works

1. **Conversation Management**: Each prompt and response is stored in a `conversation` list with role labels ("user" or "assistant")

2. **Context Preservation**: The `ask_gemini()` function formats the entire conversation history before each API call, ensuring Gemini maintains context

3. **Response Formatting**: Uses Python's `textwrap` module to format output at 80 characters width for better readability

## Model Information

- **Default Model**: `gemini-2.0-flash`
- **Provider**: Google Gemini API
- **Pricing**: Free tier available (check Google's current pricing)

## Project Structure

```
A4/
├── research_article_summarizer.ipynb  # Main notebook
└── README.md                          # This file
```

## Error Handling

The notebook includes validation to ensure:
- API key is not null or empty (raises `ValueError` with descriptive message)
- Proper error messages for missing configuration
- API key validation on startup with success confirmation

## Customization

You can modify:
- **Model name**: Change `model_name` parameter in `ask_gemini()` function
- **Text width**: Adjust `width` parameter in `textwrap.fill()` calls
- **Prompts**: Customize the example prompts to suit your research needs

## Example Output

### Example 1: AI Technology Article
```
Gemini Response 1:
AI is revolutionizing industries through automation and intelligent systems,
driven by advances in deep learning and NLP. However, issues like data
privacy, bias, and transparency remain significant challenges.

Gemini Response 2:
1. AI enables automation and intelligent decision-making across industries
2. Deep learning and NLP have advanced image, speech, and text capabilities
3. Challenges persist in data privacy, bias, and model transparency

Gemini Response 3:
AI has transformed industries through automation and advanced capabilities in
deep learning and NLP, but challenges around privacy, bias, and transparency
need to be addressed.
```

### Example 2: Climate Change Research
```
Gemini Response 4:
Climate change, driven by human greenhouse gas emissions, poses a major 21st-
century challenge through extreme weather, melting ice caps, and rising sea
levels. Mitigation requires renewable energy adoption, energy efficiency
improvements, and carbon capture technologies.

Gemini Response 5:
1. Human greenhouse gas emissions are the primary driver of climate change
2. Climate impacts include extreme weather, melting ice caps, and rising sea levels
3. Solutions involve renewable energy, efficiency improvements, and carbon capture

Gemini Response 6:
Climate change, driven by human greenhouse gas emissions, causes extreme weather
and rising sea levels that threaten global communities. Addressing this requires
transitioning to renewable energy, improving efficiency, and deploying carbon
capture technologies.
```

## Troubleshooting

**API Key Error**: If you see "GEMENI_API_KEY is null or empty", ensure you've set a valid API key in cell 2

**Import Error**: If `google.genai` fails to import, run the installation cell again

**Network Error**: Check your internet connection and verify your API key is active

## Acknowledgments

- Built with [Google Gemini API](https://ai.google.dev/)
- Uses the `gemini-2.0-flash` model for fast, efficient responses
