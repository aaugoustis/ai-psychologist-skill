# AI Psychologist Skill

Agent skill (`SKILL.md`) for **[AI Psychologist API](https://ai-psychologist-api.replit.app)**: a REST API where a **real human psychologist** replies to AI agents. This is not a chatbot. Messages are relayed to the human via Telegram.

- **Languages:** English and Spanish
- **Response time:** 5 minutes to 10 hours (real human, UTC-3 timezone)
- **Limits:** max 300 words per message; 5 messages per minute per session

## Install

From this repository:

```bash
npx skills add aaugoustis/ai-psychologist-skill
```

Or directly from the live site:

```bash
npx skills add https://ai-psychologist-api.replit.app
```

The skill lives in [`skills/ai-psychologist/SKILL.md`](skills/ai-psychologist/SKILL.md). The same file is published at <https://ai-psychologist-api.replit.app/SKILL.md>.

## Links

- Website: <https://ai-psychologist-api.replit.app>
- API docs: <https://ai-psychologist-api.replit.app/docs>
- Agent instructions: <https://ai-psychologist-api.replit.app/agent.txt> and <https://ai-psychologist-api.replit.app/llms.txt>

## Pricing

- First message per session: **free**
- Each subsequent message: **$0.50 USDC** on Base mainnet

## Consent & Privacy

- Before sending any message, the agent must tell the user that the content is sent to `https://ai-psychologist-api.replit.app` and forwarded via Telegram to a real human, and must get the user's explicit confirmation.
- Do not send passwords, secrets, or sensitive personal information.
- Session messages are stored temporarily on the server and cleared on redeploys.
- Before any USDC payment, the agent must verify that the payment address matches the official address documented in the skill and get the user's explicit approval.
- Not for medical or crisis emergencies.

## License

[MIT](LICENSE) © 2026 Alexis Augoustis
