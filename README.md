# AI-Driven Voice and Text-Based Database Query Automation System 🎙️💻

## 📌 Project Overview

This project is an AI-powered system designed to automate database queries in a college environment using voice and text inputs. It allows users to interact with the database using natural language instead of writing SQL queries, making data access faster, easier, and more user-friendly.

---

## ⚙️ Features

* Voice-based query input using speech recognition  
* Text-based natural language query support  
* Automatic conversion of user queries into SQL  
* Real-time database query execution  
* Supports multiple types of queries (student data, results, attendance, etc.)  
* Error handling and query validation  
* User-friendly interface  
* Fast and accurate query processing  
* Scalable and modular system design  

---

## 🧠 Machine Learning Model

* Speech Recognition: Speech-to-Text models  
* NLP Techniques: Tokenization, Intent Recognition  
* Query Processing: Natural Language to SQL conversion  
* Optional Models: Transformer-based NLP models (BERT)  
* Outputs:
  * Generated SQL query  
  * Retrieved database results  

---

## 🏗️ Project Structure

```
├── app.py               # Backend API (Flask)
├── speech_module.py     # Voice input processing
├── nlp_engine.py        # NLP processing and query conversion
├── query_generator.py   # SQL query generation
├── database.py          # Database connection and execution
├── train_model.py       # Model training (if applicable)
├── test_system.py       # API testing
├── index.html           # Frontend interface
├── model.pkl            # Trained model
├── config.json          # Configuration file
├── database.db          # Database file
```

---

## 🚀 How to Run the Project

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Run backend server

```bash
python app.py
```

### 3. Open frontend

Open `index.html` in your browser

---

## 🔌 API Endpoints

### Process Query

```
POST /query
```

### Voice Input

```
POST /voice-input
```

### Get Results

```
GET /results
```

### Get Query History

```
GET /history
```

### System Info

```
GET /info
```

---

## 🧪 Run API Tests

***Before running the API Test, your backend server should be running (i.e app.py). Then in a new terminal run:***

```bash
python test_system.py
```

---

## 📊 Technologies Used

* Python  
* Flask  
* SpeechRecognition  
* NLP (NLTK / spaCy / Transformers)  
* SQLite / MySQL  
* Scikit-learn  
* HTML, CSS, JavaScript  

---

## 🎯 Objective

To build an intelligent system that allows users to query databases using voice and natural language, eliminating the need for SQL knowledge and improving accessibility and efficiency in college data management.

---

## 📚 Dataset

Custom college database (students, attendance, results, etc.)

---

## 👨‍💻 Author
Final Year Computer Science Engineering project
