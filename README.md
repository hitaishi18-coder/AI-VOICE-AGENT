# 12 Voice Agent: Reasoning AI with Real-Time Audio

Welcome to **12 Voice Agent**, a sophisticated AI project that demonstrates two distinct ways of building interactive voice systems. This project bridges the gap between traditional AI agents and multi-modal audio interaction, featuring a specialized reasoning "Reasoning Loop" (COT) and real-time Text-to-Speech (TTS) capabilities.

---

## 🌌 The Theory: How Voice Agents Think

Building an effective voice agent requires orchestrating several complex systems simultaneously:
1.  **Speech-to-Text (STT)**: Converting raw audio signals from the microphone into text tokens that an LLM can understand.
2.  **Reasoning (Chain of Thought)**: Unlike simple chatbots, a *reasoning agent* doesn't just blurt out an answer. It breaks down user requests into individual steps (START → PLAN → TOOL → OBSERVE → OUTPUT), allowing it to solve complex math or interact with the physical world before speaking.
3.  **Tool Augmentation**: The ability for the AI to "hand over" control to external scripts (like checking weather or running system commands).
4.  **Text-to-Speech (TTS)**: Converting the AI's final thought back into a natural, human-like voice.

---

## 🛠️ Project Structure

The project consists of two core implementation files:

### 1. `main.py` (The Simple Agent)
This is a standard implementation of a voice-to-text-to-voice system. It listens for a command, sends the transcript to an LLM, and receives a text response. It's designed to be fast and straightforward.

### 2. `cursor.py` (The Reasoning Agent)
This is the "brain" of the project. It implements a full **ReAct (Reasoning + Acting)** framework:
-   **START**: Captures your voice query.
-   **PLAN**: The AI writes down its internal logic before acting.
-   **TOOL**: It can execute Python functions like `get_weather` or `run_command` on your OS.
-   **OUTPUT**: Once satisfied, it uses a high-fidelity TTS model (**Orpheus-v1**) to speak the final answer back to you.

---

## 📦 Key Imports & Technologies

| Import | Purpose |
| :--- | :--- |
| `openai` | Accessing LLMs and TTS APIs (v2.x) |
| `speech_recognition` | Microphone handling and Google Web Speech API for STT |
| `pydantic` | Data validation and JSON parsing for structured agent outputs |
| `python-dotenv` | Securely managing API keys via `.env` files |
| `requests` | Fetching external data (weather info) |
| `asyncio` | Managing non-blocking audio playback and API calls |

---

## 🚀 How to Run

### Step 1: Environment Setup
Ensure you have Python installed. We recommend creating a virtual environment.
```powershell
# Create a venv
python -m venv venv

# Activate it (Windows)
.\venv\Scripts\activate
```

### Step 2: Install Dependencies
Every necessary import is available in the current environment. To reinstall or sync:
```powershell
pip install -r requirements.txt
```
*Note: Ensure you have `PyAudio` installed for microphone access.*

### Step 3: Configure API Keys
Create a `.env` file in the root directory and add your credentials:
```env
OPENAI_API_KEY=your_key_here
# If using custom providers like Canopy or Groq, set the BASE_URL accordingly
```

### Step 4: Launch the Agents
To run the basic agent:
```powershell
python main.py
```
To run the advanced Reasoning Agent with TTS:
```powershell
python cursor.py
```

---

## 🧠 Main Logic Breakdown (`cursor.py`)

1.  **System Prompt**: Defines the persona of an expert AI using the START-PLAN-OUTPUT loop.
2.  **Audio Loop**: Constantly monitors the microphone using `r.listen(source)`.
3.  **Parsing Step**: Uses OpenAI's `.parse()` with a Pydantic model (`MyOutputFormat`) to force the LLM to output valid JSON.
4.  **Tool Execution**: If the LLM identifies a `TOOL` step, the code dynamically calls the Python function from the `available_tools` dictionary.
5.  **Voice Output**: The `tts()` function streams audio from Canopy Labs and plays it immediately.

---

> [!IMPORTANT]
> This project requires a working microphone and an active internet connection for Speech-to-Text and LLM queries.


<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/510a09fd-1eb6-4d51-9b4c-11a8116778af" />

