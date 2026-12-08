# Recruiter chat

Use Node.js 20.12 or newer. Run the setup command once to save your OpenAI API key locally.

```sh
bash server/setup-local-key.sh
```

Then start the local preview whenever you need it.

```sh
node server/index.mjs
```

Open http://127.0.0.1:4173. The server loads `.env.local` at startup. The setup command creates it with owner-only permissions, and Git ignores it. An explicitly exported `OPENAI_API_KEY` takes precedence. The optional `OPENAI_MODEL` variable overrides the default model. The site holds recent messages in browser memory and sends them to OpenAI with response storage disabled. The local rate limiter applies within one process.

## Updating the knowledge base

Add a Markdown file in `knowledge/` using a lowercase hyphenated filename and a first-line title starting with `# `. Restart the server to reload it. Every record in that directory is included in model context, so add only content ready for recruiters.

For project records, include the business problem, Jinze’s own contribution, the tools used, and a documented outcome. Review the initial ÖBB reporting story before sharing. Confirm the type of report, the work Jinze owned, and what changed after launch if there is an outcome he can share.

The legacy browser knowledge file is excluded from the local server’s asset list. The existing Sites manifest still describes the former static deployment. The API needs a server-backed deployment and a configured secret before it can serve a hosted preview.
# myPersonalSite
# myPersonalSite
# myPersonalSite
# myPersonalSite
