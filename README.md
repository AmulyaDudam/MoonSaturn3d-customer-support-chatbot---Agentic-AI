# MoonSaturn3D Customer Support Chatbot

An AI-powered Telegram customer support chatbot workflow built with n8n, Google Gemini, and Simple Memory.

## Project Overview

This project demonstrates a Telegram-based chatbot for the MoonSaturn3D clothing brand. Customers send messages to the Telegram bot, the n8n AI Agent processes the messages using a Google Gemini Chat Model, and the response is sent back through Telegram.

The workflow also connects Simple Memory to the AI Agent to support conversational context.

## Workflow

The workflow shown in the screenshot contains these components:

1. **Telegram Trigger** — receives incoming Telegram messages.
2. **AI Agent** — processes the incoming message and generates a response.
3. **Google Gemini Chat Model** — provides the language model connected to the AI Agent.
4. **Simple Memory** — connects memory to the AI Agent to retain conversational context.
5. **Send a text message** — sends the generated response back through Telegram.

### Workflow sequence

`Telegram Trigger → AI Agent → Send a text message`

The AI Agent is connected to both the Google Gemini Chat Model and Simple Memory.

## Technologies and Integrations

- n8n
- Telegram Bot
- Google Gemini Chat Model
- AI Agent
- Simple Memory

## Key Features

- Receives customer messages through Telegram.
- Uses an AI Agent to process incoming messages.
- Uses Google Gemini as the connected chat model.
- Connects Simple Memory to support conversational context.
- Sends generated text responses back through Telegram.

## Workflow Screenshot

![MoonSaturn3D customer support chatbot workflow](screenshots/telegram-customer-support-workflow.webp)

The supplied screenshot shows a successful n8n execution.

## Setup and Configuration

The current repository contains the workflow screenshot and documentation. An n8n workflow JSON export was not provided, so an importable workflow file is not included.

To recreate the workflow in n8n:

1. Add a **Telegram Trigger** node and connect your Telegram bot credentials.
2. Add an **AI Agent** node and connect it to the Telegram Trigger.
3. Add a **Google Gemini Chat Model** node and connect your own Gemini credentials.
4. Connect the Gemini Chat Model to the AI Agent's Chat Model input.
5. Add **Simple Memory** and connect it to the AI Agent's Memory input.
6. Add a Telegram **Send a text message** node and configure it to send the AI Agent's response to the relevant chat.
7. Test the workflow with sample Telegram messages before publishing or activating it.

Node parameters, prompt instructions, Gemini model version, memory settings, and Telegram message mappings are not visible in the screenshot and are therefore not specified here.

## Learning Outcomes

- Building an AI Agent workflow in n8n.
- Connecting a Telegram bot to an AI workflow.
- Integrating Google Gemini Chat Model with an AI Agent.
- Connecting Simple Memory to an AI Agent.
- Sending generated responses back through Telegram.

## Security

- Store Telegram bot tokens and Google Gemini credentials in n8n's credential manager.
- Do not commit API keys, bot tokens, OAuth credentials, or private customer conversations to GitHub.
