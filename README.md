# Local SLM Ollama Lab

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Flocal-slm-ollama-lab-181717?style=flat-square&logo=github)](https://github.com/kalyan870/local-slm-ollama-lab) [![Primary language](https://img.shields.io/badge/Primary%20language-CSS-2563eb?style=flat-square)](https://github.com/kalyan870/local-slm-ollama-lab) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://local-slm-ollama-lab.vercel.app/)

<p align="center"><strong>A browser-based control panel for connecting to a local Ollama server, managing models, chatting, and running lightweight comparisons.</strong></p>
**Live link:** [https://local-slm-ollama-lab.vercel.app/](https://local-slm-ollama-lab.vercel.app/)

<p align="center">Vanilla JavaScript · Ollama REST API · Local-first</p>

## Live preview

![Live preview of Local SLM Ollama Lab](docs/screenshots/live-preview.png)

[Open the live app →](https://local-slm-ollama-lab.vercel.app/)

## Hosted demo preview

The public static page labels its benchmark values as simulated. It cannot connect to a visitor's localhost Ollama server until the user runs Ollama locally and configures the allowed origin.

![Local SLM Lab dashboard with simulated benchmark estimates clearly labeled](docs/screenshots/local-slm-simulated-benchmark.webp)

## Project overview

The static dashboard talks directly to an Ollama instance at the configured URL (default `http://localhost:11434`). The client code reads installed/running models, sends chat and generation requests, and supports model pull and delete actions. The selected Ollama URL is saved in browser local storage.

## What it does

- Connects to an Ollama server and lists available/running models
- Starts chat and text-generation requests
- Pulls and deletes models through Ollama's API
- Runs browser-side benchmark flows and reports their returned timing/results
- Remembers the configured endpoint in this browser

## Architecture

![local-slm-ollama-lab architecture map](docs/images/local-slm-ollama-lab-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/local-slm-ollama-lab-architecture.svg)


```mermaid
flowchart LR
  U[Browser dashboard] --> JS[JavaScript API client]
  JS -->|HTTP requests| O[Ollama on your machine]
  O --> M[Installed local models]
  M --> O --> JS --> U
  U --> S[localStorage: endpoint preference]
```

## Run locally

1. Install Node.js.
2. Install and start [Ollama](https://ollama.com/) on the same computer.
3. From the repository root, run `npm install` if needed, then `npm run dev` (the script serves the static files on port 3000).
4. Open `http://localhost:3000` and check that the endpoint points to `http://localhost:11434`.
5. If the browser reports a connection or CORS error, configure Ollama's allowed origins for the dashboard's origin and restart Ollama.

The browser app does not install Ollama or download models automatically. Model downloads use the Ollama server you connect to.

## Deployment notes

This repository includes a Vercel static-site configuration. A public static deployment cannot reach a visitor's `localhost` automatically: users need to run Ollama locally and allow the deployed website origin in their Ollama CORS settings. Never expose a remote Ollama server to the public internet without access controls.

## Project structure

- `index.html` — dashboard markup
- `css/style.css` — visual system and responsive layout
- `js/api.js` — Ollama REST client
- `js/models.js`, `js/chat.js`, `js/benchmark.js` — model, chat, and benchmark interactions
- `vercel.json` — static deployment routing
