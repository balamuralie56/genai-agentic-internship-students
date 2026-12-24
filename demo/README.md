# Adsys GenAI Orientation: Colab demos

Run in Google Colab. No API key, no payment, no install on your computer.
The AI model is a free open model (Qwen2.5-3B-Instruct from Hugging Face) that runs inside your own Colab session.

## How to start
1. Open a notebook with its **Open in Colab** badge (first cell).
2. **Runtime > Change runtime type > T4 GPU**.
3. **Runtime > Run all**. The first run downloads the model (about 3 to 5 minutes).
4. Change the yellow form fields and run the cell again.

| File | What it shows | For |
| --- | --- | --- |
| Orientation_Demo_Hub_All_In_One | All six demos with ONE model load | Presenting |
| Orientation_Topic2_AI_GenAI_Agentic_Explained | AI vs GenAI vs Agentic AI explained step by step (spam filter, tokens, agent loop) | Learning / Orientation topic 2 |
| Demo1_Resume_Reviewer | Your resume (PDF, Word or TXT) in: score, fixes, then ask questions about it | Students |
| Demo2_Study_Quiz_Maker | Your notes (PDF, Word or TXT) in: quiz, auto-marking, then ask about any concept | Students |
| Demo3_Lesson_Plan_Maker | Topic in, lesson plan and worksheet out | Teachers, mentors |
| Demo4_Research_Paper_Summariser | Paper in, structured summary out | Scholars |
| Demo5_News_Agent | An agent that searches and writes a brief | Everyone |
| Demo6_Chat_With_Your_PDF | Plain AI vs PDF AI, with page proof | Everyone |

## Uploading your own file
- Tick the *use my own* box and run the cell: an Upload button appears under it.
- If the button does not appear or fails: click the folder icon on the left, Upload, wait until it finishes, type the file name in FILE_NAME and run again.
- Scanned or photo PDFs have no text to read: use a PDF with selectable text, a .docx, or a .txt.

## Notes
- Free Colab has daily GPU limits. If the GPU is not available, the notebooks fall back to a smaller model on CPU (slower).
- If the answers look like broken text, change `MODEL_NAME` in the first form to `microsoft/Phi-3.5-mini-instruct` and run again.
- The sample resume and the sample paper are made up. Never paste real personal or confidential data into any AI tool.
- AI can be wrong. Demo 6 shows why: it answers only from the PDF and shows the page.
