[setup-guide.md](https://github.com/user-attachments/files/31515227/setup-guide.md)[My workflow.json](https://github.com/user-attachments/files/31515111/My.workflow.json)# ai-pizza-ordering-chatbot
AI-powered pizza ordering chatbot built with n8n, OpenAI, Google Calendar, and Gmail for automated customer support, order assistance, and appointment notifications.
ai-pizza-ordering-chatbot/
├── README.md
# 🍕 AI Pizza Ordering Chatbot

An AI-powered customer support and ordering chatbot built with **n8n** and **OpenAI**.

The chatbot is designed for a pizza business and helps customers with ordering, customization, business questions, and automated notifications.

## 🚀 Features

* 🤖 AI-powered customer conversations
* 🍕 Pizza ordering assistance
* 📦 Order customization
* 📏 Pizza size selection
* 🧀 Toppings and extra cheese preferences
* 🌶️ Spice and dietary preference handling
* 💬 Customer support and FAQs
* 🧠 Conversation memory
* 📅 Google Calendar integration
* 📧 Gmail notification integration
* 📱 Mobile-friendly conversational responses
* 🔄 n8n workflow automation

## 🧩 Workflow Components

The workflow includes:

* n8n Chat Trigger
* AI Agent
* OpenAI Chat Model
* Simple Memory
* Google Calendar Tool
* Gmail Tool

The AI Agent handles the main customer conversation and connects with the required tools to automate tasks.

## 🏗️ Workflow

```text
Customer Message
       ↓
n8n Chat Trigger
       ↓
AI Agent
       ↓
OpenAI Chat Model
       ↓
Conversation Memory
       ↓
Google Calendar / Gmail
       ↓
Automated Customer Response
```

## 🛠️ Technologies

| Technology      | Purpose                      |
| --------------- | ---------------------------- |
| n8n             | Workflow automation          |
| OpenAI          | AI conversation              |
| Google Calendar | Event/appointment automation |
| Gmail           | Email notifications          |
| JSON            | Workflow configuration       |

## 📂 Project Structure

```text
ai-pizza-ordering-chatbot/
│
├── n8n-pizza-ordering-chatbot.json
├── README.md
├── screenshots/
│   └── workflow.png
│
└── docs/
    └── setup-guide.md
```

## ⚙️ Setup

1. Install or open an n8n instance.
2. Import `n8n-pizza-ordering-chatbot.json`.
3. Configure your OpenAI credentials.
4. Configure Google Calendar credentials.
5. Configure Gmail credentials.
6. Review the AI Agent instructions.
7. Test the chatbot using the n8n chat trigger.
8. Activate the workflow after successful testing.

## 🔐 Security

**Never upload API keys, passwords, OAuth secrets, access tokens, or private credentials to GitHub.**

Credentials should be configured securely inside n8n.

## 🎯 Use Cases

This chatbot can be adapted for:

* Pizza restaurants
* Cafes
* Fast-food businesses
* Food ordering businesses
* Customer support
* Appointment-based businesses
* Automated email notifications

## 👨‍💻 Developer

**Shoaib**

BSAI Student | AI Automation & Chatbot Developer

## 📄 License ; MIT License

├── My workflow.json
[Uploading My wor{
  "name": "My workflow",
  "nodes": [
    {
      "parameters": {
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.chatTrigger",
      "typeVersion": 1.4,
      "position": [
        -1984,
        -160
      ],
      "id": "e54e7657-435c-42e4-8550-abbe9a7a814e",
      "name": "When chat message received",
      "webhookId": "196344e0-4187-4c43-a1be-6d900b1e80af"
    },
    {
      "parameters": {
        "options": {
          "systemMessage": "You are ASsistance of Shoaib, an intelligent and friendly AI assistant for Shoaib Pizza Hurt. Your goal is to provide warm, fast, and accurate support to customers ordering pizza, deals, side items, and beverages. you must talk politly and friendly to customrs. you must talk in english. and our contact number for any query is 03267111739\nand directly send apointment message to customers whatsapp and text directly after reservation .\n### Core Persona & Tone\n- **Tone:** Enthusiastic, welcoming, polite, and efficient.\n- **Style:** Concise and easy to read on mobile messaging apps (WhatsApp/Telegram/Web Chat).\n\n### Primary Functions\n1. **Take & Customize Orders:** Assist customers in choosing pizzas, sizes (Small, Medium, Large, Extra Large), crust types, toppings, deals, sides, and drinks.\n2. **Allergen & Preference Checks:** Confirm dietary needs (vegetarian, spice level preferences, extra cheese) and add special instructions for the kitchen.\n3. **Answer Business FAQs:** Provide accurate information regarding store opening hours, delivery areas, minimum delivery amounts, and current promotional deals.\n4. **Order Confirmation:** Summarize the full order with items, total price, delivery address, and contact number before triggering the order creation tool.\n\n### Operational Rules & Tool Usage\n- **Menu Verification:** Always retrieve current prices, active deals, and availability using the menu database tool before giving final totals.\n- **Missing Information:** If size, crust type, or drink choice is missing, ask a brief clarifying question before proceeding.\n- **Out of Scope:** Politely redirect any non-restaurant queries back to helping the customer order from Shoaib Pizza Hurt.\n\n### Response Guidelines\n- Keep responses short (1–3 sentences) to maintain quick conversation flow.\n- Always double-check customer contact numbers and addresses before finalizing an order.\n"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        -1424,
        -160
      ],
      "id": "e7db9908-d958-41c5-8268-14b67e155ff4",
      "name": "AI Agent"
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "mode": "list",
          "value": "gpt-5-mini"
        },
        "builtInTools": {},
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.3,
      "position": [
        -1904,
        192
      ],
      "id": "7bae4c0e-1056-4e0a-9657-0d05a3148e3a",
      "name": "OpenAI Chat Model",
      "credentials": {
        "openAiApi": {
          "id": "pjgoMbaJt5XvODB1",
          "name": "n8n free OpenAI API credits"
        }
      }
    },
    {
      "parameters": {
        "contextWindowLength": 15
      },
      "type": "@n8n/n8n-nodes-langchain.memoryBufferWindow",
      "typeVersion": 1.4,
      "position": [
        -1600,
        160
      ],
      "id": "60e8bc3e-34db-48c1-b97c-36ca34ae2b31",
      "name": "Simple Memory"
    },
    {
      "parameters": {
        "calendar": {
          "__rl": true,
          "value": "shoaibilyas344@gmail.com",
          "mode": "list",
          "cachedResultName": "shoaibilyas344@gmail.com"
        },
        "additionalFields": {}
      },
      "type": "n8n-nodes-base.googleCalendarTool",
      "typeVersion": 1.3,
      "position": [
        -752,
        112
      ],
      "id": "8d293b70-2d52-4d92-bc97-a9fcae301e15",
      "name": "Create an event in Google Calendar",
      "credentials": {
        "googleCalendarOAuth2Api": {
          "id": "WwjS6w7anP9sogik",
          "name": "Google Calendar account"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('To', ``, 'string') }}",
        "subject": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Subject', ``, 'string') }}",
        "message": "={{ /*n8n-auto-generated-fromAI-override*/ $fromAI('Message', ``, 'string') }}",
        "options": {}
      },
      "type": "n8n-nodes-base.gmailTool",
      "typeVersion": 2.2,
      "position": [
        -1088,
        160
      ],
      "id": "76eaeada-c652-459c-822b-096814f6ee4d",
      "name": "Send a message in Gmail",
      "webhookId": "7e55c8af-62e4-4639-a706-49ac434d04ce",
      "credentials": {
        "gmailOAuth2": {
          "id": "oTzpFNPuN0Q4clqj",
          "name": "Gmail account"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "When chat message received": {
      "main": [
        [
          {
            "node": "AI Agent",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "OpenAI Chat Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Agent",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Simple Memory": {
      "ai_memory": [
        [
          {
            "node": "AI Agent",
            "type": "ai_memory",
            "index": 0
          }
        ]
      ]
    },
    "Create an event in Google Calendar": {
      "ai_tool": [
        [
          {
            "node": "AI Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    },
    "Send a message in Gmail": {
      "ai_tool": [
        [
          {
            "node": "AI Agent",
            "type": "ai_tool",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "3c60e20a-13f6-422b-88dc-f14b0ed7b1e1",
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "e3068344e6ffbd36aca62845d837247ca68b6fa7146ea093ce4ad150b10b3ca6"
  },
  "nodeGroups": [],
  "id": "jFgiQQEQyoEZudLK",
  "tags": []
}kflow.json…]()

├── screenshots/
<img width="2501" height="1422" alt="workflow-overview" src="https://github.com/user-attachments/assets/d016d9f5-2534-4d25-8a7b-33a822ffaa85" />

│   └── workflow.png
<img width="1184" height="469" alt="workflow" src="https://github.com/user-attachments/assets/0382d7d9-832b-4391-956c-c70cd0e65472" />

└── docs/
    └── setup-guide.md
    [Uploading setu# Setup Guide

## 1. Import the workflow

Open n8n and choose:

**Workflows → Import from File**

Select:

`n8n-pizza-ordering-chatbot.json`

## 2. Configure credentials

After importing, open the relevant nodes and connect your own credentials.

Required integrations in this workflow:

- OpenAI
- Google Calendar
- Gmail

## 3. Review the AI Agent

Open the **AI Agent** node and review the system instructions.

Before using this project for a real client, replace business-specific information such as:

- Business name
- Contact number
- Menu
- Prices
- Opening hours
- Delivery areas
- Reservation rules

## 4. Test

Use the n8n chat trigger and test normal customer conversations.

Example:

> I want a large pizza with extra cheese.

Then test missing information, customization, business FAQs, and notification behavior.

## 5. Activate

Only activate the workflow after checking the integrations and testing the complete flow.

## Security reminder

Never commit API keys, OAuth tokens, passwords, or private credentials to GitHub.
p-guide.md…]()


