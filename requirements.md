# Requirements and Setup Notes

## Services and accounts

- An n8n instance.
- A Telegram bot and its bot token.
- Google Gemini API access.
- Telegram and Google Gemini credentials configured securely in n8n.

## n8n components shown in the screenshot

- Telegram Trigger
- AI Agent
- Google Gemini Chat Model
- Simple Memory
- Telegram Send a text message

## Configuration outline

1. Configure the Telegram Trigger with your bot credentials.
2. Connect the trigger output to the AI Agent.
3. Configure the Google Gemini Chat Model with your own Gemini credentials.
4. Connect the Gemini model to the AI Agent's Chat Model input.
5. Add Simple Memory and connect it to the AI Agent's Memory input.
6. Configure the Telegram Send a text message node to send the agent's response to the originating chat.
7. Test incoming messages and generated replies.

## Details not available from the screenshot

The exact Gemini model/version, AI Agent prompt, Simple Memory parameters, Telegram field mappings, and JSON workflow export were not provided. Configure these based on your own n8n setup.

## Security

Keep Telegram bot tokens, Gemini API keys, OAuth tokens, and private customer data out of the public repository. Use n8n's credential manager.
