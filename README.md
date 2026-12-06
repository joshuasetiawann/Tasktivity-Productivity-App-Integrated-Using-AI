<div align="center">

# ✅ Tasktivity

**Plan your day, track progress, and turn completed tasks into momentum.**

![JavaScript](https://img.shields.io/badge/JavaScript-C99500?style=flat&logo=javascript&logoColor=white)
![Supabase Backend](https://img.shields.io/badge/Supabase-Backend-208B5C?style=flat&logo=supabase&logoColor=white)
![OpenRouter AI](https://img.shields.io/badge/OpenRouter-AI-6467F2?style=flat&logo=openrouter&logoColor=white)
![n8n Automation](https://img.shields.io/badge/n8n-Automation-EA4B71?style=flat&logo=n8n&logoColor=white)

</div>

---

Tasktivity is a personal productivity web app with task scheduling, AI-assisted planning and chat, and XP, levels, and streaks. The frontend is plain HTML, CSS, and JavaScript; Supabase, OpenRouter, and an optional n8n/Telegram workflow provide connected features.

## Features

- Daily tasks and schedules backed by Supabase.
- AI schedule generation and productivity chat through OpenRouter.
- XP rewards, levels, and daily streak tracking.
- An included n8n workflow for automation and Telegram integration.

## Open the interface locally

Requires Python 3 for the static server; no Node build step is needed.

```bash
git clone https://github.com/joshuasetiawann/Tasktivity-Productivity-App-Integrated-Using-AI.git
cd Tasktivity-Productivity-App-Integrated-Using-AI
python -m http.server 8000 --bind 127.0.0.1 --directory AI_Tasktivity
```

Open **http://127.0.0.1:8000**. The interface can be served immediately, but connected features require configuration.

## Configure services

| Service | Configuration |
| --- | --- |
| Supabase | Create the tables in the setup guide; configure the project URL and public/anon key |
| OpenRouter | Configure the model and an AI request path |
| n8n | Import [AI_TASKTIFY.json](AI_TASKTIFY.json) and configure its own credentials |
| Telegram | Configure bot/chat access in your n8n workflow |

Settings are currently read from [AI_Tasktivity/js/config.js](AI_Tasktivity/js/config.js). It ships with placeholders. **That file is delivered to the browser**, so it cannot keep a private AI API key secret. Before public deployment, move provider-key usage behind a server endpoint or a suitably protected workflow, and apply appropriate Supabase policies. Serving this prototype is not sufficient to make its integrations production-ready.

## Project map

| Path | Purpose |
| --- | --- |
| `AI_Tasktivity/index.html` | Interface entry point |
| `AI_Tasktivity/js/app.js` | Main application logic |
| `AI_Tasktivity/js/api.js` | Service requests |
| `AI_Tasktivity/js/ui.js` | Rendering helpers |
| `AI_Tasktivity/js/gamification.js` | XP, levels, and streaks |
| `AI_TASKTIFY.json` | n8n workflow export |

The [Indonesian setup and usage guide](DOKUMENTASI_TASKTIVITY.md) contains the database definitions and workflow walkthrough. Treat its browser-key examples as prototype configuration; the deployment limitation above applies.

There is no automated test command or package manifest in this snapshot.
