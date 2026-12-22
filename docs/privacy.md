# Privacy

This page describes how the product behaves. The [privacy policy](https://terraform-board-hub.vercel.app/privacidade) and the [terms of use](https://terraform-board-hub.vercel.app/termos) also apply. Both are in Portuguese.

## Where things live

| Data | Your device | Your account | AI provider |
| --- | --- | --- | --- |
| Name, email and access records | | Yes | |
| Tasks, calendar, finance, health, chats | Yes | Yes | Only what a question needs |
| Notes, spreadsheets, images | Yes | Yes | Only what a question needs |
| Text of documents | Yes | Yes | Only the relevant parts |
| Original document files | Yes | No | No |
| AI provider keys | Encrypted cookie | No | Only the provider's own key |
| Files sent by Terra Drop | Yes | No | No |
| Conversations with a local model | Yes | Yes, as chat history | No |

The last row deserves a note. A local model answers without the internet, but the conversation is part of your hub and syncs with your account like any other chat.

## When you use a cloud model

The question and the related parts of your hub go to the provider you chose, under your key and its rules. Read its policy on retention and training, especially on free tiers.

## When you connect a tool over MCP

That tool can read tasks, calendar, document passages and finance summaries, and will usually send them to its own model. Give each tool its own key and revoke the ones you no longer use.

## Deleting

What you delete disappears from the hub right away. The copy in the service is removed the next time your hub saves something after 30 days. The delay exists so that a device that was offline learns about the deletion instead of bringing the item back.

Uninstalling an app doesn't delete your account. To access, correct or delete your data, including under Brazil's LGPD (Law 13.709/2018), write to **contato.zacklab@gmail.com**.
