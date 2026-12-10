# Nyathakani Saideep — Portfolio

**Live:** https://saideep-portfolio-three.vercel.app/

My portfolio as a **no-code AI automation specialist**. It shows the two GenAI products I've shipped in n8n and Supabase, and the solo AI content pipeline behind Telugu.Ai.Stories (180M+ views).

![Portfolio preview](assets/preview.jpg)

---

## What's on the site

| Section | What it shows |
|---|---|
| **Hero** | An animated workflow showing how I build: validate the input, refuse bad input with a reason, run the AI step, check with a human, then ship. |
| **About** | Who I am and how I got into AI building. |
| **Shipped workflows** | Case studies of **Sealed** (multi-tenant RAG assistant) and **Genome Intelligence** (DNA and lab-report intake pipeline). Each has an interactive diagram of its n8n workflows; hover or tap a node to see what it does. |
| **How I work** | Failure paths first, refuse instead of guessing, humans at the gate, verified not assumed. |
| **AI content pipeline** | The five-stage solo pipeline behind Telugu.Ai.Stories, its top shorts, and the Aradhya character-consistency series. |
| **Toolkit & training** | Tools, the 100xEngineers AI Builder cohort, and the Centle AI-Thon 2026. |

---

## How it's built

- One static `index.html`: hand-written HTML, CSS and a little vanilla JavaScript. No framework, no build step.
- The workflow diagrams are generated as SVG from a small list of nodes and edges in the page's script.
- Images live in `assets/`, so the page itself is about 50 KB and loads quickly.
- Works on phones, and respects the "reduce motion" setting.
- Hosted on **Vercel**, which redeploys automatically on every push to `main`.

## Run it locally

Any static server works, for example:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

---

## Contact

- Email: sainyathakani2004@gmail.com
- LinkedIn: [saideep-nyathakani](https://www.linkedin.com/in/saideep-nyathakani-18b5a0342)
- YouTube: [Telugu.Ai.Stories](https://www.youtube.com/channel/UCGL8fU19pJadLigcb5O8ANA)
