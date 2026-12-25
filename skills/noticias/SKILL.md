---
name: noticias
description: Current world news and science papers in Spanish, with sources. Use when the user asks what happened, what is new, or for the latest on a topic, company, country or person, especially in Spanish or about Mexico and Latin America; when they want one story explained from start to finish, a summary of the day, upcoming dated events, a science paper explained in plain Spanish, or data on unicorns, funding rounds and investors. Free, no API key.
license: MIT
---

# Noticias CapitalTorreon

News from 3,000+ outlets around the world, summarized in Spanish, plus science papers explained in plain words. Every item carries the outlet, the date and a link to the original.

Base URL: `https://noticias.capitaltorreon.com`. No key, CORS open, JSON by default.

If the `noticias` MCP server is connected (`https://noticias.capitaltorreon.com/mcp`), prefer its tools. Otherwise call the endpoints below with a plain GET.

## Pick the right call

| The user wants | Call |
| --- | --- |
| The most important news today | `/api/v1/resumen?formato=texto` |
| The latest on a topic | `/api/v1/noticias?q=<words>&n=10` |
| One story from start to finish: timeline, open questions, where outlets differ | `/api/v1/historias?q=<words>`, then `/api/v1/historias?slug=<slug>` |
| What will happen, with dates | `/api/v1/agenda` |
| What changed after your training cutoff | `/api/v1/al_dia?tema=<topic key>` |
| "I read this, who published it?" | `POST /api/v1/verificar` |
| A science paper explained in Spanish | `/api/v1/papers?q=<words>&n=5` |
| Data on unicorns, rounds, investors, papers, outlets | `/datos/unicornios.csv`, `rondas`, `inversionistas`, `papers`, `historias`, `medios` (also `.json`) |

Any news, story or paper page also answers in Markdown: add `.md` to its URL. Add `&tokens=500` to fit a small context. The full list is in `/openapi.json`.

## How to answer

1. Search with the user's own words first. Spanish works best; proper names work in any language.
2. For a big story, open the story page before the single notes: it already joins what many outlets reported.
3. Say the date of each fact. News gets old fast.
4. When outlets differ, say so and name them. Do not pick a winner.
5. Link what you use. The only condition of use is naming the source with its link: «Fuente: Noticias CapitalTorreon» plus the item URL. Link the original outlet too when it helps.

## Limits

- Summaries are written by an AI from the published notes and can contain errors. For a claim that matters, open the original link.
- A paper explained here does not replace the study and is not medical advice.
