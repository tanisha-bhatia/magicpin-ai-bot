# 🤖 Magicpin AI Bot

An AI-powered assistant that helps merchants improve their business performance using data-driven insights and contextual WhatsApp messaging.

---

## 🚀 Overview

This bot analyzes merchant data (views, calls, CTR) and trigger signals (performance drop, spike, research insights) to generate **actionable, personalized messages** that guide merchants on what to do next.

---

## 🧠 Key Features

* Context-aware messaging (merchant + category + trigger)
* Data-driven insights (views → calls → conversion)
* Trigger-based decisions (perf_dip, perf_spike, research)
* Human-like communication (not generic)
* Multi-step conversation handling (intent, auto-reply, hostile)

---

## ⚙️ Tech Stack

* Python
* FastAPI
* Rule-based AI logic
* LLM Judge (OpenRouter)

---

## 📂 Structure

magicpin-ai-bot/

├── app/bot.py

├── dataset/

├── examples/

├── judge_simulator.py

└── README.md

---

## ▶️ Run
~~~
uvicorn app.bot:app --port 8080
~~~
~~~
python judge_simulator.py
~~~

---

## 📊 Result

Score: 41+/50
(Data-driven, contextual, high-engagement messaging)
<img width="1229" height="391" alt="Image" src="https://github.com/user-attachments/assets/0cb38522-6b56-4565-907c-7f0b5b1cb79c" />

---

## 🧠 Insight

Effective AI messaging requires:

* Understanding context
* Explaining the problem
* Suggesting clear action
* Using human-like tone
