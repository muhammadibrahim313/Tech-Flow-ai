<div align="center">

# TechFlow AI

**Shop on WhatsApp by sending a voice note in your own language.**

This repo holds the Streamlit dashboard that presents the TechFlow AI idea: the problem, how the voice ordering flow works, the tech stack and the plan.

<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly">
<img src="https://img.shields.io/badge/WhatsApp-voice_commerce-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">

</div>

## The idea

A lot of people who could shop online don't, because shopping apps expect them to type, often in English. Almost all of them already use WhatsApp and send voice notes every day.

TechFlow AI lets a customer send a voice note like "Mujhe laptop chahiye" or "Show phones under $500". The message is transcribed with Whisper, an OpenAI model works out what they want, and the bot replies with matching products and confirms the order, all inside WhatsApp through Twilio.

```
voice note on WhatsApp ──> Twilio ──> Whisper (speech to text) ──> LLM (intent, products) ──> reply and order
```

## What's in this repo

`user_dashboard.py` is a single Streamlit app with eight sections you move through from the sidebar:

| Section | What it shows |
|---|---|
| Home | The pitch in one screen |
| Problem | Who gets left out of online shopping and why |
| Solution | The three-step voice ordering flow |
| Live Demo | Sample voice requests in Urdu, English and Bengali |
| Tech Stack | Twilio, Whisper, the LLM layer and the database |
| Market | Market size charts |
| Impact | Who it helps |
| Future | The rollout plan |

The charts use sample numbers for the presentation. The WhatsApp bot and webhook code are not in this repo.

## Run it locally

```bash
git clone https://github.com/muhammadibrahim313/Tech-Flow-ai.git
cd Tech-Flow-ai
pip install streamlit plotly pandas numpy
streamlit run user_dashboard.py
```

The dashboard only needs those four packages. `requirements.txt` is the full environment from the original project, including the bot's packages.

## Contact

Reach me on [LinkedIn](https://www.linkedin.com/in/ibrahimqasmi313/) or [Kaggle](https://www.kaggle.com/ibrahimqasimi), or open an issue.
