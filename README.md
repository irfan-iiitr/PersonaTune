# 💬 Chat with Friend – Fine-Tuned WhatsApp Roleplay Chatbot

Fine-tune a large language model (like `microsoft/phi-3-mini-4k-instruct`) on real WhatsApp chats between two person to create a personalized chatbot. The bot replies in Friend's style—casual, flirty, and emotionally expressive—perfect for building personal LLMs.

---

## 🧪 Demo

![Chat Screenshot 1](images/WhatsApp%20Image%202025-07-31%20at%2022.28.47_106e5d19.jpg)
![Chat Screenshot 2](images/WhatsApp%20Image%202025-07-31%20at%2022.29.09_686e5307.jpg)
![Chat Screenshot 3](images/WhatsApp%20Image%202025-07-31%20at%2022.36.48_0cd2b615.jpg)

---

## ✨ Features

- Upload and convert raw WhatsApp `.txt` chats to JSON format
- Fine-tune models using Hugging Face Transformers + PEFT (LoRA)
- Realistic, emoji-filled, WhatsApp-style responses
- Chat interface powered by Gradio
- Error logging and debugging built into the UI

---

## 📥 Step 1: Convert WhatsApp Chat to JSON

Upload your WhatsApp chat export (named something like `WhatsApp Chat with ____.txt`).
The resulting `dataset.json` will contain entries like:

```json
{
  "instruction": "Reply like Prachi",
  "Keshav": "aaj tum kyu late ho gayi class mein?",
  "Prachi": "aree baba sorry 😔 thoda traffic tha.. agli baar time pe aaungi promise 💕"
}
```


## 🚀 Example Chat Output

**User (Keshav):** tumne khana khaya?
**Prachi:** haan abhi abhi khaya! tumne? 😋

**User:** aaj college cancel hai
**Prachi:** sachiiiiii!? 🤩 fir milte hai na mall mein??

---

## 📚 Future Enhancements

- Multi-turn memory (track previous chats)
- Upload multiple chat histories
- Voice or emoji auto-suggestions
- Web deployment (Streamlit/Spaces)

---

## 🤖 Model Suggestions

Works best with:
- `microsoft/phi-3-mini-4k-instruct` (fast + lightweight)
- `mistralai/Mistral-7B-Instruct-v0.2` (larger, better at context)
- `meta-llama/Llama-3-8B-Instruct` (if resources allow)



