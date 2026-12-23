# Orientation demo: checklist (do tonight, 20 minutes)

## 1. Install the local model (needs internet, one time)
1. Install Ollama from https://ollama.com and make sure it is running (icon in the system tray).
2. Open PowerShell and run:
   - `ollama list` (see what you already have)
   - `ollama pull llama3.2:3b` (chat model, about 2 GB)
   - `ollama pull nomic-embed-text` (PDF search model, small)
3. Test: `ollama run llama3.2:3b "Say hello in one line"`. Type `/bye` to leave.

## 2. Open and rehearse the notebook
1. Open `Adsys_Orientation_Live_Demo.ipynb` in VS Code (or Jupyter) with a Python kernel that has pip.
2. Run the cells from the top. The install cell runs once.
3. The preflight cell must say **READY**. Note the seconds it prints.
4. Run **every** cell once. Answers are saved in `demo_cache.json` in the same folder.
5. Take screenshots of both demos.

## 3. Before the session (5 minutes before)
1. Close heavy apps (browser tabs, video editors). Plug in the charger.
2. Start Ollama. Restart the notebook kernel. Run the setup and preflight cells again.
3. Run Demo 1 question 1 once to warm up (the first reply is the slowest).
4. Share the notebook window. Increase the font size (Ctrl and +).

## 4. If something fails live
- The notebook shows "(live call failed... showing the saved answer)". Say: "This is the saved result from my earlier run."
- If nothing works: set `REPLAY_ONLY = True` in the setup cell, restart the kernel, run again, or show your screenshots.
- If the PC is too slow: use `ollama pull llama3.2:1b` and set `CHAT_MODEL = "llama3.2:1b"` in the setup cell.

## What to say about "free model"
"This AI model is running on this laptop. It needs no internet and no account. Free tools like this are what we will use in the internship too."
