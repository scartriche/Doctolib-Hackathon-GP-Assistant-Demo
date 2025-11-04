# 🤖 Doctolib AI Assistant: Synthetic Patient File Generator

## 🎯 Project Goal & Context

Developed during a hackathon organised by Doctolib, this project is a functional prototype of a **General Practitioner Assistant** named **Dona**.

The primary objective is to **streamline and improve the consultation process** by:

1.  **Interacting** conversationally with the patient before the appointment.
2.  **Collecting key information** about their lifestyle, social environment, and habits (work, leisure, family, health routines).
3.  **Generating a concise, relevant synthetic patient file** for the physician.

The assistant **Dona** acts as a virtual medical secretary: it remains **factual**, **pragmatic**, and is strictly forbidden from giving **any medical advice or diagnosis** (these rules are defined in the `prompt.txt` file).

-----

## 🛠️ Architecture and Technologies

This project demonstrates a modern, containerized architecture with a strong focus on **Prompt Engineering** to drive the application logic.

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Backend API** | **FastAPI** (Python) | High-performance framework exposing the chat endpoint. |
| **Containerization** | **Docker** & **Makefile** | Eases deployment and management with simple commands (`make all`, `make clean`). |
| **Language Model** | **Qwen2.5-Coder-32B-Instruct** | The specific LLM used for conversation logic and summarization (accessed via Scaleway). |
| **Cloud Provider** | **Scaleway AI** | Used to consume the language model API. |
| **Prompt Engineering** | **`prompt.txt`** | Contains the **System Prompt** that dictates Dona's role, persona, interaction rules, and final output format. **This file drives the core application logic.** |

-----
## Requirements

- Python 3+
- A Scaleway account

After cloning the repo to your space :

```rb
git clone "https://github.com/ivnkla/ai-hackaton-doctolib.git"
```

Run the following to add the necessary librairies to your environment :

```rb
pip install -r requirements.txt
```

Also, considering sentitive API leak, you have to own your scaleway key and then run the following :

```rb
echo API_KEY=<your Scaleway key here> >> .env.example
mv .env.example .env
```

## Usage

After launching Docker run this command:

```rb
make 
make re
```

Then, open on your browser on : 

```
http://127.0.0.1:8000
```

## Example

See a demo :
![Demo](./demo.gif)

## Structure
```markdown
├── Dockerfile
├── Makefile
├── README.md
├── api.py
├── prompt.txt
├── requirements.txt
├── server.py
└── static
    ├── index.html
    ├── script.js
    └── style.css
```

## Authors

- [@scartriche](https://github.com/scartriche)        - Clement Morice    - ECE Paris
- [@ArthurDelf](https://github.com/ArthurDelf)        - Arthur Delfosse   - ECE Paris
- [@gfranque42](https://github.com/gfranque42)        - Guillaume Franque - 42 Paris
- [@replace_stan](https://github.com/replace_lucas)   - Stanislas Barrage - 42 Paris
- [@replace_lucas](https://github.com/replace_lucas)  - Lucas Lorang      - ECE Paris
- [@ivnkla](https://github.com/ivnkla)                - Kalvin Pichon     - Université Grenoble

## Acknowledgments

We are grateful to :
- Antonin from Scaleway who helped us with their solution and various subjects
- The Tech team which helped us on various subjects