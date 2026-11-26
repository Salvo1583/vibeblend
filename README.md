<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=VibeBlend&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Anonymous%20group%20decisions%2C%20planned%20by%20AI&descSize=18&descAlignY=58" alt="VibeBlend" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. A demo is available on request.

## 🧭 Overview

Groups of friends get stuck on "so... what do we do?". Nobody wants to admit a low budget or that they don't feel like the activity everyone else seems to want.

**VibeBlend** fixes that. One person creates an outing and drops a link in the group chat. Everyone answers **anonymously** in 30 seconds: budget, what they feel like, and a free-text "what do you say?". The AI blends the answers and proposes **the plan**, which goes straight back to the chat.

No app to install, no login, and nobody ever sees what anyone else wrote.

## ✨ Key features

- 🔗 **Link-based web app**: a public link for the group and a private link for the organizer to share, follow and close the outing
- 👻 **Ghost mode**: no names in the database, only a random token in a cookie, so each person answers once and can edit until closing
- 🧠 **Privacy-first AI pipeline**: free text is turned into impersonal notes on submit and **never stored**; the plan is generated only from aggregated data
- 💶 **Fair budget algorithm**: an asymmetric mean that weighs going over someone's budget 10× more than going under, capped at 20% above the lowest budget, with extras up to the median
- ✅ **Plans checked by code, not by the AI**: if the estimated price breaks the budget the plan is regenerated; a second plan appears only when 40% of people said no to the main activity
- 🛡️ **Content filter** on free text: criticize the idea, never the person
- 📲 **One-tap share to WhatsApp**, where everyone confirms with their own name

## 🏗️ How it works

```mermaid
flowchart LR
    A[Anonymous answers<br/>budget · categories · free text] --> X[AI: extract and filter notes<br/>original text discarded]
    X --> G[Code: aggregate<br/>budget algorithm · counts]
    G --> P[AI: generate plan<br/>from aggregate only]
    P --> V{Code: budget<br/>and plan rules}
    V -->|fails| P
    V -->|ok| W([Plan shared on WhatsApp])
```

## 🧰 Tech stack

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-JSON_validated-D97757?style=flat)

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
