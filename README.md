# Named Entity Recognition with spaCy

This is a simple Natural Language Processing (NLP) project that demonstrates Named Entity Recognition (NER) using the `spaCy` library in Python.

It identifies and highlights named entities like persons, organizations, locations, dates, and more from:
- A sample sentence
- A custom paragraph
- Live news articles fetched from the News API

## 🚀 Features
- Uses spaCy's `en_core_web_sm` model
- Highlights multiple entity types (PERSON, ORG, GPE, DATE, etc.)
- Live NER from news articles using requests and BeautifulSoup
- Easy to use, educational Jupyter Notebook format

## 📁 Files
- `NLP_Project.ipynb`: Main notebook containing code, examples, and output
- `README.md`: Project description
- `.gitignore`: To ignore environment or system files (optional)

## 🔧 Installation
Make sure you have Python and pip installed. Then run:

```bash
pip install spacy requests beautifulsoup4
python -m spacy download en_core_web_sm
