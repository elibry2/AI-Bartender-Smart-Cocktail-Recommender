###### 🍹 AI Bartender: Smart Cocktail Recommender

###### 

###### !\[Status](https://img.shields.io/badge/Status-Work\_In\_Progress-yellow)

###### !\[Python](https://img.shields.io/badge/Python-3.x-blue)

###### !\[ML](https://img.shields.io/badge/Machine\_Learning-Scikit--Learn-orange)

###### 

###### > 🚧 \*\*Project Status: Active Development\*\*

###### > The current version implements a baseline recommendation algorithm using TF-IDF. I am currently working on integrating a neural network approach (BERT) to improve semantic search capabilities.

###### 

###### \## 🎯 Project Overview

###### 

###### \*\*AI Bartender\*\* is a machine learning recommendation engine designed to solve the "what should I drink?" dilemma. Unlike simple keyword filters, this model analyzes cocktail recipes to find hidden similarities between ingredients and flavor profiles, suggesting drinks that mathematically match the user's preferences.

###### 

###### This project demonstrates the evolution from classical NLP techniques (TF-IDF) to modern Transformer models.

###### 

###### \## 🚀 Current Features (MVP)

###### 

###### The \*\*Baseline Model\*\* is fully functional and includes:

###### 

###### \* \*\*🔍 Content-Based Filtering:\*\* Recommends cocktails based on ingredient similarity.

###### \* \*\*📐 TF-IDF Vectorization:\*\* Converts textual recipe data into sparse vectors for analysis.

###### \* \*\*wv Cosine Similarity:\*\* Calculates the geometric distance between recipes to rank recommendations.

###### \* \*\*🏷️ Feature Engineering ("Taste Tags"):\*\* Developed a custom heuristic algorithm to automatically classify recipes. The system infers flavor profiles (e.g., if a recipe contains \*lemon\* or \*lime\*, it is tagged as \*sour/citrus\*), enriching the dataset.

###### \* \*\*📊 Visualization:\*\* Built-in visualization of model confidence and similarity scores using \*\*Seaborn\*\*.

###### 

###### \## 🛠 Tech Stack

###### 

###### \* \*\*Language:\*\* Python

###### \* \*\*Data Processing:\*\* Pandas, NumPy, ast

###### \* \*\*Machine Learning:\*\* Scikit-learn (TfidfVectorizer, Cosine Similarity)

###### \* \*\*Visualization:\*\* Matplotlib, Seaborn

###### \* \*\*In Progress:\*\* Sentence-Transformers (BERT) for semantic embeddings.

###### 

###### \## 🧠 How It Works

###### 

###### \### 1. Data Enrichment

###### Raw data is cleaned, and a custom `get\\\_taste\\\_tags` function enriches the feature space:

###### ```python

###### \# Feature Engineering Logic Example

###### if 'lemon' in ingredients or 'lime' in ingredients:

######     tags.append('sour citrus')

###### if 'sugar' in ingredients or 'honey' in ingredients:

######     tags.append('sweet')

