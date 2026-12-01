# Student Buddy

A **study web app** that turns a paragraph into something easier to learn: a picture of the concept, a short summary, a grammar pass, or a set of practice questions.

Flask · HTML/CSS · the [Genr.ai](https://genr.ai/) circuit API

[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)

---

## Why this project

Long notes are hard to revise from. Student Buddy keeps the student on one site and sends the text they paste to a generative API, then shows the result on the same page. The idea is a personal study desk: see it, shorten it, clean the writing, then quiz yourself.

---

## What you can do

| Tool | Route | What happens |
| --- | --- | --- |
| Home | `/` | Landing page with the four tools and the team |
| Concept visualization | `/visualize` | The text becomes an image prompt, then a 512×512 picture (`stable-diffusion-2`, one image) |
| Summarization | `/summarize` | The paragraph is shortened to about **15 words** |
| Grammar | `/grammar` | The paragraph is rewritten with grammar corrections |
| Questions | `/questions` | Up to **20** questions are generated from the text |

Each tool page is a form. The field is posted as `video_url` even though the content is pasted text, not a video link. Temperature is `0` on every call.

The home page also describes **Coding Katta** (translate code, estimate complexity). Those two buttons are placeholders (`href="#"`). There is no route for them in `app.py`.

---

## How a request moves

```text
Browser form
    │
    ▼
Flask route in app.py
    │
    ▼
POST https://v1.genr.ai/api/circuit-element/<tool>
    │
    ├── correct-grammar
    ├── summarize
    ├── generate-prompt  →  generate-image
    └── generate-questions
    │
    ▼
JSON "output" rendered in the template
    text tools → a textarea
    visualize  → an <img>
```

Visualization is two calls. `generate_prompt` turns the description into a prompt. `generate_image` sends that prompt to Stable Diffusion and the page displays the returned image URL.

If the API does not return HTTP 200, the view receives `None` and the output box stays empty.

---

## Repository map

| Path | Role |
| --- | --- |
| `app.py` | Flask app and the four API clients |
| `templates/index2.html` | Landing page |
| `templates/visualize.html` | Concept form and image |
| `templates/summarize.html` | Summary form |
| `templates/grammar.html` | Grammar form |
| `templates/questions.html` | Question form |
| `static/style/` | Page CSS |
| `static/js/app.js` | Menu, marquee, scroll animations |
| `static/images/` | Landing art, GIFs, team photos |
| `requirements.txt` | Pinned Flask and `requests` |

---

## Tech stack

- **App:** Python, Flask, Jinja templates
- **Front end:** HTML, CSS, a small vanilla JS file
- **AI:** remote Genr.ai endpoints (grammar, summary, prompt, image, questions)
- **Image model named in the request:** `stable-diffusion-2`

No model is trained or stored in this repo. The app is a client of that API.

---

## Quick start

```bash
git clone https://github.com/avinashdhakne/Student-Buddy.git
cd Student-Buddy
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Open [http://127.0.0.1:5000](http://127.0.0.1:5000).

`requirements.txt` pins Flask 2.2.3 and requests 2.28.2. The Genr.ai host must be reachable from your machine. Those endpoints are called with no API key in this code; if the provider now requires a key, the tools will not return text until that call is updated.

---

## Team

Built at Vishwakarma Institute of Technology, Pune.

| Name | Department (as listed on the site) |
| --- | --- |
| Avinash Dhakne | Computer Science and Engineering |
| Hrishikesh Dhale | Instrumentation and Control Engineering |
| Sachin Dhamne | Computer Science and Engineering |

---

## Author

**Avinash Dhakne**  
GitHub: [@avinashdhakne](https://github.com/avinashdhakne)

---

## License

No license file is currently attached. Add an **MIT** (or similar) `LICENSE` if you want others to reuse the project.
