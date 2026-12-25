# Rapport AGI

**AI for better customer conversations.**

Rapport AGI is a practice environment for customer service teams. You play the support agent, and an AI plays an upset customer whose purchased product 'Power Widget Pro' has stopped working. Every message you send is checked before the customer sees it.

If a message is rude, unprofessional or shares personal information, it gets blocked, and you see why.

## What it checks

| Content | Flags |
|---|---|
| Text | Personal information, unfriendly tone, unprofessional tone |
| Images and video | People or personal information, disturbing content, low quality |
| Audio | Transcribes speech, then checks it like text |

## How it works

1. You send a message or file in the Gradio chat.
2. The FastAPI backend passes it to the matching moderation agent.
3. The agent returns structured flags and a written reason.
4. Safe content goes to the AI customer, who replies. Flagged content is blocked.
5. Phoenix records each step.

## Built with

Python, Pydantic AI, Google Gemini, Gradio, FastAPI, Arize Phoenix, Pydantic Evals

<img width="1425" height="830" alt="image" src="https://github.com/user-attachments/assets/4960bc57-2617-4e0c-9445-8299504f2650" />
<img width="1425" height="830" alt="image" src="https://github.com/user-attachments/assets/2892e2f4-a078-4199-8eb1-10600f892af5" />

