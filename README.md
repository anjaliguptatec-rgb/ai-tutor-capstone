# AI Tutor – Interactive Study Assistant

A rule-based AI Tutor that answers questions across multiple subjects through a browser-based chat interface. Originally built as a Capstone Project during Google's 5-Day AI Agents Intensive Course (via Kaggle), then rebuilt as a deployed web app.

**🔗 Live Demo:** https://anjaliguptatec-rgb.github.io/ai-tutor-capstone/

---

## 📌 Overview

This project simulates a study assistant that:
- Accepts a question typed by the user in a chat interface
- Matches keywords in the question to a subject area
- Returns a relevant explanation for that subject
- Falls back gracefully when no rule matches

It intentionally uses **rule-based logic rather than machine learning**, to demonstrate how conditional logic and keyword matching can power a simple, functional assistant — a common first step before introducing ML/NLP techniques.

## 🧠 Subjects Covered

| Subject | Example Question |
|---|---|
| Math | "Can you help me with algebra?" |
| Science | "Explain photosynthesis" |
| History | "Tell me about the Industrial Revolution" |
| Python | "What is a loop in python?" |
| AI & ML | "What is machine learning?" |
| Geography | "What is the capital of France?" |

## 🛠️ Tech Stack

- **HTML, CSS, JavaScript** — chat interface and rule-matching logic (`index.html`)
- **Python (Jupyter Notebook)** — original prototype logic (`capstone-project-ai-tutor.ipynb`)
- **GitHub Pages** — deployment

## 📁 Project Files

| File | Description |
|---|---|
| `index.html` | Deployed web app — chat interface with rule-based tutor logic |
| `capstone-project-ai-tutor.ipynb` | Original Python prototype from the Capstone Project |
| `README.md` | Project documentation |

## 🚀 Run It Locally

No installation or build step needed:
1. Download `index.html`
2. Open it in any browser

Or just use the [live demo](https://anjaliguptatec-rgb.github.io/ai-tutor-capstone/) — no setup required.

## 🔍 How It Works

Each subject has a set of associated keywords. When a question is submitted:
1. The text is lowercased and checked against each subject's keyword list
2. The first matching subject's prepared explanation is returned
3. If nothing matches, a fallback message asks the user to rephrase or try a listed subject

```js
function getResponse(question) {
  const q = question.toLowerCase();
  for (const topic of knowledgeBase) {
    if (topic.keywords.some(k => q.includes(k))) {
      return { subject: topic.subject, text: topic.answer };
    }
  }
  return { subject: "General", text: fallback };
}
```

## 📚 What This Project Demonstrates

- Translating a Python prototype into a deployed, user-facing web app
- Frontend development with HTML/CSS/JS (no frameworks)
- Basic UI/UX design for a chat-style interface
- Deploying static sites with GitHub Pages

## 🔮 Possible Improvements

- Replace keyword matching with lightweight NLP (e.g. intent classification)
- Add a wider knowledge base per subject
- Store conversation history
- Add voice input/output

## 📜 License

Created for educational purposes as part of a Capstone Project.
