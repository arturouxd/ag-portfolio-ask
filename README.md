# AG Portafolio — AI Ask backend

Tiny free server that powers the portfolio Ask box. Visitor asks anything
(English/Spanish, any phrasing); the AI answers only from `knowledge.md`.

- **Host:** Render free web service (sleeps when idle; first answer may take ~30s to wake)
- **AI:** Groq free tier, model `openai/gpt-oss-120b` (same as Write Local; override with `GROQ_MODEL`)
- **Key:** `GROQ_API_KEY` in Render Environment settings ONLY. Never in code, chat, or screenshots.
- **Limits:** 10 questions/hour and 30/day per visitor IP, 500 characters per question.

## Deploy (one time, Arturo)
1. Create GitHub repo `ag-portfolio-ask` (public is fine — no secrets in it) and push this folder.
2. Render dashboard → New → Web Service → connect that repo.
   - Build command: (leave empty / `true`)
   - Start command: `python3 server.py`
   - Plan: **Free** (check it does not default to a paid plan; no card)
3. Render → Environment → add `GROQ_API_KEY` = a Groq key (paste only there).
4. Service name should be `ag-portfolio-ask` so the URL is
   `https://ag-portfolio-ask.onrender.com` — the portfolio already points there.
   If Render gives a different URL, update `ASK_ENDPOINT` in the portfolio `index.html`.
5. Test: open `https://ag-portfolio-ask.onrender.com/health` — should say `"ok": true`.

## v3 (Dec 19, 2026)
- knowledge.md: added ~40 common hiring/portfolio questions with approved short answers (EN, key ES), plus v8 El Nomad/ByDesign chapter facts.
- server.py: warm-direct voice rules, lead-with-answer + proof, useful next step, no consultant jargon.
- Deploy: push backend repo, then Render -> Manual Deploy -> Deploy latest commit (public-repo connection does not auto-deploy).

## Update the facts
Edit `knowledge.md`, push, Render redeploys. That file is the only source the AI may use.

## Local test (no key needed for health/validation)
```
python3 server.py
curl localhost:10000/health
curl -X POST localhost:10000/ask -H 'Content-Type: application/json' -d '{"question":"What is Write Local?"}'
```
Without a key, `/ask` returns a graceful "not connected yet" message — by design.

## Drive-connected brain (v4 test)
Set Render env `KNOWLEDGE_URL` to the Google Doc plain-text export URL:
`https://docs.google.com/document/d/<DOC_ID>/export?format=txt`
Server caches 5 minutes, validates content, falls back to local
`knowledge.md` on any failure. `/health` reports knowledge_source drive/local.
Doc must be shared "anyone with link can view" for Render (no Google login)
to read it — facts in it are portfolio-public, but anyone with link can read;
editing stays restricted to people Arturo gives edit access. Approved facts only.
Groq calls retry once automatically on transient failure.
