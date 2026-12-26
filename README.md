# Christian Garzaro

**Applied AI Solutions Consultant** · Remote · AWS Certified AI Practitioner

See every project with a short video, and live demos for most of them, at **[cg-builds.com](https://cg-builds.com)**.

I've run Imacra, my own technical delivery firm, for about 10 years: client discovery, web apps and database integrations. Now I build local-first AI tools: agent loops, MCP servers, evals, grounded extraction and retrieval that run on your own machine, with cloud models as an option instead of a requirement.

## Featured projects

**[Toolcall Bench](https://github.com/cg-builds/toolcall-bench)**

Benchmarks how reliably local Ollama models make a correct first tool call, direct and through a streaming relay that rebuilds calls leaked as text. 1,920 scored runs; the relay took qwen3-coder:30b from 37.9% to 83.8%. Every number rebuilds from committed raw data with one command.

`Node` `Ollama` `Evals` `Zero dependencies`

**[Job Copilot](https://github.com/cg-builds/job-copilot)**

A local job-hunt app: fit scoring, cover letters, an application tracker and automated search across five job boards. The model proposes and code verifies: every quote, claim and number is checked against the resume. Local model by default, Claude optional.

`Node` `SQLite` `Local LLM` `Structured output`

**[Site Audit](https://github.com/cg-builds/site-audit)** · [demo](https://cg-builds.com/tools/site-audit/try/)

Audits a small business website the way a customer's phone sees it: 80 checks, each problem marked on a picture of the home page with its proof, a score you can tick fixes against, and a one page proposal from a local model that a claim checker keeps honest. 105 of 105 planted flaws found with no false alarms, then four fair tests on real local sites against frozen labels; the latest caught 9 of 16 flaws with no false alarm on 11 clean sites.

`Node` `Playwright` `Lighthouse` `SQLite` `Ollama` `Evals`

**[Outings](https://github.com/cg-builds/outings)**

Reads the public calendars of local libraries, museums and tourism sites and ranks events for one child by age, drive time, nap and past ratings. A local model reads only the pages with no feed, and a grounding check clears any field the source doesn't support. Extraction eval on 97 real listings across 4 local models. Also runs as a read-only [MCP server](https://github.com/cg-builds/outings-mcp) for local agents: qwen3:4b makes the right first tool call on 82 of 85 scored calls and 45 of 50 held-out ones.

`TypeScript` `Node` `SQLite` `Ollama` `MCP` `Evals`

**[Master view](https://github.com/cg-builds/master-view)** · [demo](https://cg-builds.com/tools/master-view/try/)

One self-hosted board for every project, read from the STATUS.md file in each git repo. It ranks what to work on each day, five small agents flag replies, job follow-ups and server trouble, and every change on the board is one git commit that Undo can revert.

`Python` `Git` `Docker` `Self-hosted`

**[Nudge](https://github.com/cg-builds/Nudge)**

Pulls every cheat sheet and reference note into one Git-tracked library and surfaces the ones that match the project you're in, through a PowerShell prompt line, MCP tools for coding agents and a hotkey popup. Hybrid keyword and embedding search on local Ollama, a secret scan on every import, and an eval harness for retrieval and model quality.

`TypeScript` `Node` `Rust / Tauri` `SQLite FTS5` `MCP` `Ollama`

**[Weather Wardrobe](https://github.com/cg-builds/weather-wardrobe)**

Reads the day's forecast and builds layered outfits from your own clothes. A local vision model tags clothing photos, a text model proposes outfits, and fixed style rules check colour, pattern and formality. Photos never leave your PC.

`Python` `Streamlit` `Ollama` `Vision`

**[Bookmarky](https://github.com/cg-builds/Bookmarky)**

A Chrome extension that keeps bookmarks in an encrypted vault in your own browser: PBKDF2 and AES-GCM through the Web Crypto API, addresses hidden until you reveal them, auto lock, and saving while locked with an RSA-sealed inbox. Optional local Ollama helper tidies titles and suggests folders. Plain JavaScript, no libraries.

`JavaScript` `Chrome extension` `Web Crypto` `Ollama`

## How I work

- Local first, so data stays on the user's machine
- The model proposes, code verifies: schema checks, grounding checks and rules around every model output
- Every project ships with docs that match the code, a short captioned demo video, and tests and recorded results for the AI work
- AI-assisted development with guardrails: shared agent instructions, a handoff file every agent reads, stop hooks and automated checks

## Contact

[cg-builds.com](https://cg-builds.com) · [LinkedIn](https://linkedin.com/in/christian-garzaro) · cg@imacra.com
