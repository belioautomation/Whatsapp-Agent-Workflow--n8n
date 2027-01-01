# WhatsApp AI Agent

An n8n-powered WhatsApp assistant that receives incoming text messages, generates concise responses with Google Gemini, keeps conversation context per sender, and replies to the same WhatsApp user.

> **Portfolio project:** demonstrates conversational AI, workflow orchestration, messaging API integration, and session-based memory in n8n.

![n8n](https://img.shields.io/badge/Workflow-n8n-orange)
![AI](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4)
![Channel](https://img.shields.io/badge/Channel-WhatsApp-25D366)
![License](https://img.shields.io/badge/License-MIT-green)

## What it does

1. Receives an incoming WhatsApp message through the WhatsApp Trigger.
2. Passes the message text to an n8n AI Agent.
3. Uses Google Gemini to generate a concise response.
4. Uses the sender's WhatsApp ID as the memory session key, so messages from the same sender share a conversation context.
5. Sends the generated response to that same sender.

## Workflow architecture

```mermaid
flowchart TD
    A["WhatsApp user"] --> B["WhatsApp Trigger"]
    B --> C["AI Agent"]
    C --> D["Google Gemini Chat Model"]
    C <--> E["Simple Memory<br/>Session key = sender ID"]
    C --> F["Send message"]
    F --> A
```

## Screenshots

The screenshots below show the workflow and its main components.

| Workflow overview | WhatsApp Trigger |
|---|---|
| ![Workflow overview](Screenshots/workflow.png) | ![WhatsApp Trigger](Screenshots/whatsapp-trigger.png) |

| AI Agent | Google Gemini Chat Model |
|---|---|
| ![AI Agent](Screenshots/ai%20agent.png) | ![Google Gemini Chat Model](Screenshots/Google%20Gemini%20Chat%20Model.png) |

| Conversation memory | Message interaction |
|---|---|
| ![Simple Memory](Screenshots/Simple%20Memory.png) | ![Send a message](Screenshots/send%20a%20message%20to%20chatbot.png) |

## Technology stack

- **n8n** — workflow orchestration
- **WhatsApp Business Platform / WhatsApp API** — inbound and outbound messaging
- **Google Gemini** — response generation
- **n8n AI Agent** — coordinates the model and memory
- **Simple Memory** — maintains conversation context using a sender-based session key

## Repository structure

```text
.
├── README.md
├── Whatsapp Agent.json
└── Screenshots/
    ├── Google Gemini Chat Model.png
    ├── Simple Memory.png
    ├── ai agent.png
    ├── send a message to chatbot.png
    ├── whatsapp-trigger.png
    └── workflow.png
```

## Requirements

Before importing the workflow, prepare:

- An n8n instance with the WhatsApp Trigger, WhatsApp, AI Agent, Simple Memory, and Google Gemini Chat Model nodes available.
- A configured WhatsApp Business Platform account and the required app/webhook access.
- A Google Gemini API credential configured in n8n.
- A WhatsApp credential configured in n8n with permission to receive and send messages.

The workflow export does not include usable API secrets. Credentials must be created or selected inside your own n8n instance.

## Setup

1. Download or clone this repository.
2. In n8n, import `Whatsapp Agent.json`.
3. Open **WhatsApp Trigger** and select your WhatsApp trigger credential.
4. Open **Google Gemini Chat Model** and select your Google Gemini credential.
5. Open **Send message** and select your WhatsApp credential. Confirm the configured phone number ID belongs to your WhatsApp Business account.
6. Configure the WhatsApp webhook and subscribed message events as required by your WhatsApp Business setup.
7. Review the sender expressions:
   - **Simple Memory → Session Key:** `{{ $('WhatsApp Trigger').item.json.messages[0].from }}`
   - **Send message → Recipient Phone Number:** `{{ $('WhatsApp Trigger').item.json.messages[0].from }}`
8. Test with a WhatsApp number you control, then activate the workflow when the test succeeds.

## Testing checklist

Use a test WhatsApp account and verify each behavior in n8n execution history.

| Test | Expected result |
|---|---|
| Send a text message to the connected WhatsApp number | The trigger receives the message |
| Send a follow-up message from the same sender | The AI Agent receives the same sender-based memory session |
| Send a message from a second test sender | A separate memory session is used |
| Receive an AI response | The reply is sent to the original sender |
| Inspect the workflow export | No API token or credential secret is embedded in the JSON |

This checklist describes the expected verification steps; it is not a claim that every test has been executed in your environment.

## Scope and limitations

- The current workflow is designed for incoming **text messages**. Image, audio, document, and other media handling are not implemented in this export.
- Conversation memory uses n8n Simple Memory. Its persistence and suitability for production depend on the n8n deployment and memory-node behavior; use a persistent external store for durable, multi-instance production workloads.
- The workflow is exported inactive. Configure credentials and test it in your own n8n environment before activation.
- Gemini model availability can change. Select a currently supported model in the Google Gemini Chat Model node if the exported model is no longer available in your account.

## Security considerations

- Never commit WhatsApp access tokens, Gemini API keys, or other secrets.
- Use n8n's credential manager rather than hard-coding credentials in node parameters.
- Restrict access to the n8n instance and workflow execution data.
- Test only with phone numbers and accounts you are authorized to use.
- Review applicable WhatsApp platform policies and consent requirements before using the workflow with real users.

## Potential enhancements

- Persistent conversation storage with PostgreSQL or Redis
- Human handoff and escalation
- Media message support
- Rate limiting and error handling
- Conversation analytics and monitoring
- Deployment documentation and automated regression tests

These are possible future enhancements, not features currently included in the exported workflow.

## Skills demonstrated

- n8n workflow automation
- AI Agent and LLM integration
- Google Gemini integration
- WhatsApp messaging API integration
- Session-based conversation memory
- JSON workflow configuration
- API credential and workflow security practices

## Author

**Belio C. Sinangote**

GitHub: [@belioautomation](https://github.com/belioautomation)

## License

This project is licensed under the MIT License. See the repository's license information for details.
