# AI Device

A responsive, browser-only preview of a personal AI assistant interface. The chat interactions use sample replies; no AI service is connected yet.

## Run locally

From the repository root, start a static server:

```bash
python3 -m http.server 4173 --bind 0.0.0.0
```

Then open `http://localhost:4173`. To provide real AI responses, connect the chat form to a backend service.
