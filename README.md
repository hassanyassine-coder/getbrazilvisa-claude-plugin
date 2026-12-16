# GetBrazilVisa for Claude

Brazil visas (digital nomad, retirement, family, investor), filed by a licensed immigration lawyer.

An intake and case-tracking assistant for Brazil visas. Find the right visa (the digital nomad visa VITEM XIV, retirement, family reunion or investor), answer the application questions from your chat, read your first assessment, follow your case, message your immigration lawyer and send documents. Camila Araujo Mota (OAB/CE 50.065), a licensed Brazilian immigration lawyer, reviews and files every case that goes ahead. Everything is also sent to your email. You sign and pay yourself, in the GetBrazilVisa app at app.getbrazilvisa.com.

Camila reviews every case herself before anything is signed. The first read of your answers is automatic and says so. Nothing here is legal advice until Camila takes your case.

## What this plugin contains

One file that matters: `.mcp.json`, which connects Claude to the GetBrazilVisa remote MCP server at `https://api.getbrazilvisa.com/mcp` (streamable HTTP). The plugin runs no local code, installs no packages and has no hooks.

## Install

In Claude Code:

```
/plugin marketplace add hassanyassine-coder/getbrazilvisa-claude-plugin
/plugin install getbrazilvisa@getbrazilvisa
```

Then run `/mcp` to see the `getbrazilvisa` server and sign in when you want to work on your own case.

Prefer to add the server by hand? Any MCP client that supports remote servers can use:

```json
{"mcpServers":{"getbrazilvisa":{"url":"https://api.getbrazilvisa.com/mcp"}}}
```

## Sign-in and data

Four tools work without signing in: `list_visas`, `recommend_visa`, `get_visa_questions` and `get_reviews`. Everything about your own case needs you to sign in with your email and a 6-digit code (OAuth 2.1 with PKCE). The plugin sends what you ask about to the GetBrazilVisa server and nowhere else. The connector never takes payments: you sign and pay yourself in the GetBrazilVisa app.

## Things to try

1. Which Brazilian visa fits me? I work remotely for a US company.
2. Start my application for the Brazil digital nomad visa.
3. What's the status of my GetBrazilVisa case?
4. Did Camila reply?
5. Help me send my passport and bank statements.

## Links

- Website: https://getbrazilvisa.com
- Docs: https://getbrazilvisa.com/assistants
- Privacy: https://getbrazilvisa.com/privacy
- Terms: https://getbrazilvisa.com/terms
- Support: https://getbrazilvisa.com/assistants#support or hassanyassine@getbrazilvisa.com

## License

MIT
