<!-- RLR · Ricardo López Reyero -->
# Noticias CapitalTorreon para agentes · News in Spanish for AI agents

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ricardolopezreyero-noticias-agentes-9f13ec57/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ricardolopezreyero-noticias-agentes-9f13ec57)

**En vivo / Live: [noticias.capitaltorreon.com](https://noticias.capitaltorreon.com)** · [Para IA / For agents](https://noticias.capitaltorreon.com/agentes) · [OpenAPI](https://noticias.capitaltorreon.com/openapi.json) · [llms.txt](https://noticias.capitaltorreon.com/llms.txt)

World news from 3,000+ outlets and science papers, explained in Spanish. Full stories with their timeline, the points where outlets differ, an agenda of what is coming, and open data on unicorns and funding rounds. Free, no key. The only condition is naming the source with its link.

Noticias de más de 3,000 medios del mundo y estudios científicos, explicados en español. Gratis y sin llave. La única condición es citarnos con la liga.

## Connect / Conectar

**MCP** (streamable HTTP): `https://noticias.capitaltorreon.com/mcp`

Claude Code:

```bash
claude mcp add --transport http noticias https://noticias.capitaltorreon.com/mcp
```

Any other client / Cualquier otro cliente:

```json
{ "mcpServers": { "noticias": { "url": "https://noticias.capitaltorreon.com/mcp" } } }
```

Claude Code plugin (MCP + skill):

```bash
claude plugin marketplace add ricardolopezreyero/noticias-agentes
```

```bash
claude plugin install noticias-capitaltorreon@capitaltorreon
```

Gemini CLI:

```bash
gemini extensions install https://github.com/ricardolopezreyero/noticias-agentes
```

Skill only / Solo el skill:

```bash
npx skills add ricardolopezreyero/noticias-agentes
```

Small context? Use `https://noticias.capitaltorreon.com/mcp?ligero`, with the seven main tools.

## Or just GET / O una sola llamada

| Qué / What | Liga |
| --- | --- |
| Lo más importante de hoy / Today's top news | [`/api/v1/resumen?formato=texto`](https://noticias.capitaltorreon.com/api/v1/resumen?formato=texto) |
| Buscar noticias / Search news | [`/api/v1/noticias?q=chips&n=5`](https://noticias.capitaltorreon.com/api/v1/noticias?q=chips&n=5) |
| Una historia completa / A full story | [`/api/v1/historias`](https://noticias.capitaltorreon.com/api/v1/historias) |
| Lo que viene / What is coming | [`/api/v1/agenda`](https://noticias.capitaltorreon.com/api/v1/agenda) |
| Papers explicados / Papers explained | [`/api/v1/papers?n=5`](https://noticias.capitaltorreon.com/api/v1/papers?n=5) |

Python, JavaScript, Go, Rust and more: [/agentes/codigo](https://noticias.capitaltorreon.com/agentes/codigo).

## Open data / Datos abiertos

Updated every Monday in [`datos/`](datos) and all day at [/datos](https://noticias.capitaltorreon.com/datos). License: CC BY 4.0.

| Archivo | Qué trae / What it holds |
| --- | --- |
| [`unicornios.csv`](datos/unicornios.csv) | Companies that reached US$1 billion: date, valuation, country, sector, investors, what became of them |
| [`inversionistas.csv`](datos/inversionistas.csv) | Funds, companies and people who invested in them: type, base, number of unicorns and rounds |
| [`rondas.csv`](datos/rondas.csv) | Funding rounds announced since November 2026: amount, stage, country, investors |
| [`papers.csv`](datos/papers.csv) | Science papers with a one-sentence explanation in Spanish and the link to the original |
| [`historias.csv`](datos/historias.csv) | Big news stories: how many outlets and notes covered them, and since when |
| [`medios.csv`](datos/medios.csv) | News outlets by country and language |

```python
import pandas as pd
u = pd.read_csv("https://noticias.capitaltorreon.com/datos/unicornios.csv")
print(u.groupby("pais").size().sort_values(ascending=False).head(10))
```

Cite as / Cómo citar: «Fuente: Noticias CapitalTorreon», https://noticias.capitaltorreon.com/datos

## Where else / Dónde más

[MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.ricardolopezreyero/noticias) · [Glama](https://glama.ai/mcp/connectors/io.github.ricardolopezreyero/noticias)

[![Noticias CapitalTorreon MCP connector](https://glama.ai/mcp/connectors/io.github.ricardolopezreyero/noticias/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.ricardolopezreyero/noticias)

Hecho en Torreón, Coahuila, México, por Ricardo López Reyero.
