# Transformer Lab

An interactive, step-by-step visualization of the full encoder-decoder transformer from the ["Attention Is All You Need"](https://arxiv.org/abs/1706.03762) paper. A batch of two sentence pairs is tokenized and walked through every stage — multi-head self-attention, add & norm, feed-forward, masked self-attention, cross-attention, backpropagation, and autoregressive text generation — with real matrices shown at each step.

Built with **FastAPI** and a single self-contained HTML page. No external JS libraries or build tools required.

---

## Features

- **Training mode** — follow two sentence pairs through all 16 steps of a forward pass, loss computation, and weight update. Watch the loss drop in real time.
- **Generation mode** — freeze the trained weights and generate a translation token by token using greedy decoding.
- Real matrix values at every stage (Q, K, V, attention scores, softmax weights, logits, gradients).
- Dark mode support via `prefers-color-scheme` and a manual toggle.

---

## Project Structure

```
transformer/
├── main.py              # FastAPI app
├── templates/
│   └── index.html       # Full visualization (self-contained)
├── requirements.txt
├── vercel.json          # Vercel deployment config
└── .gitignore
```

---

## Running Locally

1. **Clone the repo and create a virtual environment**

   ```bash
   git clone <your-repo-url>
   cd transformer
   python -m venv venv
   ```

2. **Activate the virtual environment**

   ```bash
   # Windows
   venv\Scripts\activate

   # macOS / Linux
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Start the dev server**

   ```bash
   uvicorn main:app --reload
   ```

5. Open [http://localhost:8000](http://localhost:8000) in your browser.

---

## Deploying to Vercel

1. Push the project to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Vercel detects `vercel.json` automatically — no extra configuration needed.
4. Click **Deploy**.

The `vercel.json` routes all requests to `main.py` using the `@vercel/python` runtime, which serves the FastAPI `app` as a serverless function.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Backend | [FastAPI](https://fastapi.tiangolo.com/) |
| Templating | [Jinja2](https://jinja.palletsprojects.com/) |
| Frontend | Vanilla JS + CSS (no frameworks) |
| Deployment | [Vercel](https://vercel.com/) |

---

## License

MIT
