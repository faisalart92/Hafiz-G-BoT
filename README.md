<div align="center">

<img src="assets/terminal.svg" width="100%" alt="HAFIZ G BOT"/>

# ✨ HAFIZ G BOT ✨

### PREMIUM WHATSAPP ASSISTANT

</div>

HAFIZ G BOT is a rebranded build of the supplied TECH-GOD project. It retains the existing WhatsApp bot code and its available command modules; this package does not claim that every command has been independently tested.

## Features present in the supplied project

- WhatsApp connection using a session ID / pairing service
- AI command integrations (provider keys are configured by the operator)
- Media and download command modules
- Group utility and moderation command modules
- Owner controls, status tools and anti-delete options
- Render / Docker deployment files

## Deploying

1. Create your own WhatsApp session using a pairing service you trust.
2. Add the environment variables below to your hosting provider.
3. Set `BOT_NAME` to `HAFIZ G BOT`.
4. Set `SUDO` and `PHONE_NUMBER` to your own WhatsApp numbers, including country code.
5. Add your own `SESSION_ID` and any API keys you intend to use.
6. Deploy with `npm install` followed by `npm start` (or use the included Dockerfile).

## Required configuration

| Variable | Purpose |
|---|---|
| `SESSION_ID` | WhatsApp session credential — keep private |
| `SUDO` | Owner number(s), comma separated, with country code |
| `PHONE_NUMBER` | Connected bot number with country code |
| `BOT_NAME` | `HAFIZ G BOT` |
| `PREFIX` | Command prefix; default `.` |
| `GEMINI_API_KEY` | Optional AI provider key |
| `OPENAI_API_KEY` | Optional AI provider key |
| `GROQ_API_KEY` | Optional AI provider key |
| `OPENROUTER_API_KEY` | Optional AI provider key |
| `ANTI_DELETE` | `both`, `chat`, `group` or `false` |
| `ANTI_DELETE_STATUS` | `true` or `false` |
| `AUTO_READ_MESSAGES` | `true` or `false` |
| `AUTO_CALL_REJECT` | `true` or `false` |

See `.env.example` for the complete variable template. Do not upload real credentials or session files to a public GitHub repository.

## Android / local hosting

The supplied README originally referred to Termux. You can run this project in an Android Linux terminal that supports Node.js, but this ZIP does not include a Git client or guarantee that every Android terminal supports the required native packages. For hosting, a Node.js/Docker host is recommended.

## Important security and compatibility notice

Several supplied JavaScript files are heavily obfuscated, including the main entry point and configuration logic. Their complete behavior cannot be confidently audited from the readable source. This rebrand changes visible project metadata, configuration examples, deployment naming and the readable menu text; it does **not** de-obfuscate or certify the underlying code. Review the source and test it with a separate WhatsApp number before using it on your primary account. Never share `SESSION_ID`, owner numbers or API keys.

## Brand

**HAFIZ G BOT — PREMIUM WHATSAPP ASSISTANT**
