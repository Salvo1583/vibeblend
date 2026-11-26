<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=VibeBlend&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Decisioni%20di%20gruppo%20anonime%2C%20pianificate%20dall%27AI&descSize=18&descAlignY=58" alt="VibeBlend" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. Una demo è disponibile su richiesta.

## 🧭 Panoramica

Nei gruppi di amici le decisioni si bloccano sul "ma quindi?". Nessuno vuole ammettere di avere un budget basso o che un'attività non gli va.

**VibeBlend** risolve il problema. Una persona crea un'uscita e incolla il link nel gruppo WhatsApp. Ognuno risponde **in anonimo** in 30 secondi: budget, cosa gli va e un campo libero "Che dici?". L'AI mette insieme le risposte e propone **il piano**, che torna subito nella chat.

Niente app da installare, niente login, e nessuno vede mai cosa hanno scritto gli altri.

## ✨ Funzionalità principali

- 🔗 **Web app via link**: un link pubblico per il gruppo e un link privato con cui l'organizzatore condivide, segue e chiude l'uscita
- 👻 **Modalità fantasma**: nessun nome nel database, solo un token casuale in un cookie; ognuno risponde una volta e può modificare fino alla chiusura
- 🧠 **Pipeline AI che protegge la privacy**: il testo libero diventa note impersonali all'invio e **non viene mai salvato**; il piano nasce solo dai dati aggregati
- 💶 **Algoritmo del budget equo**: una media asimmetrica che pesa 10 volte di più lo sforamento del budget di qualcuno, con un tetto del 20% sopra il budget più basso e gli extra fino alla mediana
- ✅ **Piani verificati dal codice, non dall'AI**: se il prezzo stimato sfora il budget il piano viene rigenerato; un secondo piano compare solo se il 40% ha detto no all'attività principale
- 🛡️ **Filtro sui contenuti** del testo libero: si critica l'idea, mai la persona
- 📲 **Condivisione su WhatsApp in un tocco**, dove ognuno conferma con il proprio nome

## 🏗️ Come funziona

```mermaid
flowchart LR
    A[Risposte anonime<br/>budget · categorie · testo libero] --> X[AI: estrae e filtra le note<br/>testo originale scartato]
    X --> G[Codice: aggrega<br/>algoritmo budget · conteggi]
    G --> P[AI: genera il piano<br/>solo dall'aggregato]
    P --> V{Codice: regole<br/>di budget e piano}
    V -->|non valido| P
    V -->|ok| W([Piano condiviso su WhatsApp])
```

## 🧰 Tecnologie

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![LLM](https://img.shields.io/badge/LLM-JSON_validato-D97757?style=flat)

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
