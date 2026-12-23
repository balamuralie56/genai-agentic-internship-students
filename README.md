# GenAI and Agentic AI Internship: 20-Day Kit

Student notebooks for a 20-day live GenAI and Agentic AI internship (1 hour a day). Each notebook has parameter labs that show how settings change results.
Free tools only: Google Colab and the free Gemini API tier.

## Days

| Day | Topic | Student notebook |
|---|---|---|
| 1 | AI, ML, DL, what an LLM is, Colab setup | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day01/day01_student.ipynb) |
| 2 | Neural networks, tokens, context window, temperature | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day02/day02_student.ipynb) |
| 3 | Python refresh: functions, dicts, JSON, files, pip | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day03/day03_student.ipynb) |
| 4 | NumPy and Pandas | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day04/day04_student.ipynb) |
| 5 | Mini ML with scikit-learn | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day05/day05_student.ipynb) |
| 6 | GenAI tools, cost, hallucination | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day06/day06_student.ipynb) |
| 7 | Prompt engineering I (temperature and top-p lab) | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day07/day07_student.ipynb) |
| 8 | Prompt engineering II, self-consistency, injection, image and video tools | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day08/day08_student.ipynb) |
| 9 | LLM APIs in Python: parameters, retries, budget guard | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day09/day09_student.ipynb) |
| 10 | Chatbot with memory, Streamlit app | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day10/day10_student.ipynb) |
| 11 | Embeddings and similarity search | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day11/day11_student.ipynb) |
| 12 | Chunking and vector stores | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day12/day12_student.ipynb) |
| 13 | Full RAG pipeline over a PDF | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day13/day13_student.ipynb) |
| 14 | LangChain basics (LCEL) | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day14/day14_student.ipynb) |
| 15 | Agentic AI I: the agent loop and tools | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day15/day15_student.ipynb) |
| 16 | Agentic AI II: planning, reflection, approval gates | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day16/day16_student.ipynb) |
| 17 | AI automation: batch, resume, schedule | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day17/day17_student.ipynb) |
| 18 | Hugging Face models and deploying online | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day18/day18_student.ipynb) |
| 19 | Project lab: health check, test set, demo prep | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day19/day19_student.ipynb) |
| 20 | Demo day, final quiz, roadmap | [Open](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/day20/day20_student.ipynb) |

## Orientation demo

[Open the live demo notebook](https://colab.research.google.com/github/balamuralie56/genai-agentic-internship-students/blob/main/demo/Adsys_Orientation_Live_Demo.ipynb): ask an AI a question, then ask questions about your own PDF.

## What is in each folder

`dayNN/dayNN_student.ipynb` is the notebook with blanks for you to fill in. Click Open to start in Google Colab (free, sign in with Gmail). Use File > Save a copy in Drive before editing.

## Rules that keep the notebooks working forever

1. Never put an API key inside a notebook. Use Colab Secrets (key icon, left side).
2. The first code cell of every notebook installs pinned library versions.
3. Sample data lives in this repo, not in anyone's Google Drive.
4. Before each batch, run every notebook on a fresh Colab runtime (see `shared/COLAB_CHECKLIST.md`).
5. Models and libraries change. If a model name stops working, update it in one place (the config cell on day 9).

## Offline note

Every API notebook runs in a MOCK mode when no `GEMINI_API_KEY` is set, so students without a key can still follow along. Add the key in Colab Secrets (key icon) before Day 9 to use real Gemini.
