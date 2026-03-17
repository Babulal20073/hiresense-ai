# 🤖 AI Interview Simulator & Evaluation Platform

## 🚀 Overview

Preparing for technical interviews is often inconsistent and lacks real-time, personalized feedback. This project aims to bridge that gap by simulating a realistic interview environment powered by AI.

The platform allows users to practice technical and conceptual interviews by interacting with an intelligent system that generates questions, evaluates responses (both verbal and coding), and provides structured feedback. It is designed to mimic real interview scenarios while offering insights that help users improve over time.

---

## 💡 Motivation

While there are many platforms for practicing coding problems, very few provide a **holistic interview experience** — combining communication, coding ability, and real-time evaluation.

This project was built to explore how **Generative AI + Full Stack Systems** can be used to:

* simulate interview environments
* evaluate user performance
* provide actionable feedback

It also reflects an effort to move beyond simple AI wrappers and build a **complete, interactive system**.

---

## 🧠 Key Features

* 🎯 **Customizable Interview Flow**
  Choose role, difficulty, and interview type to simulate different scenarios.

* 🎙️ **Voice-Based Responses**
  Users can answer verbally, with speech converted into text using AI.

* 💻 **Integrated Code Editor**
  Solve coding questions directly in the browser using a real-time editor.

* 🤖 **AI-Powered Evaluation**
  Responses are analyzed for correctness, clarity, and depth using LLMs.

* 📊 **Performance Insights**
  Generates technical and confidence scores along with detailed feedback.

* 🗂️ **Session History**
  Track previous interviews and monitor improvement over time.

---

## 🏗️ System Architecture

This project follows a modular architecture to separate responsibilities and improve scalability:

* **Frontend (React)**
  Handles UI, user interaction, and data visualization.

* **Backend (Node.js + Express)**
  Acts as the API gateway, managing authentication, sessions, and database operations.

* **AI Service (Python + FastAPI)**
  Handles heavy AI tasks such as:

  * question generation
  * answer evaluation
  * speech-to-text processing

* **Database (MongoDB)**
  Stores user data, interview sessions, and performance metrics.

This separation ensures that AI workloads remain independent from core application logic.

---

## ⚙️ Tech Stack

**Frontend**

* React (Vite)
* Tailwind CSS
* Redux Toolkit
* Monaco Editor
* Chart.js

**Backend**

* Node.js
* Express.js
* MongoDB (Mongoose)
* JWT Authentication

**AI Layer**

* FastAPI (Python)
* Ollama (Mistral LLM)
* OpenAI Whisper (Speech-to-Text)

---

## 🔄 How It Works

1. User selects interview preferences (role, difficulty, type)
2. System generates questions dynamically using LLM
3. User responds via:

   * voice input OR
   * code editor
4. AI service evaluates responses
5. Feedback, scores, and suggestions are returned
6. Results are stored for future reference

---

## 📈 Key Learning Outcomes

Through this project, I explored:

* Designing **AI-integrated full-stack systems**
* Implementing **microservice-style architecture**
* Handling **real-time user input (voice + code)**
* Working with **LLMs for generation and evaluation**
* Building **scalable and modular backend systems**

---

## 🚀 Future Improvements

* Real-time adaptive questioning based on performance
* Support for multiple programming languages
* Improved scoring models with fine-tuned evaluation
* Deployment with scalable cloud infrastructure
* Collaborative mock interview sessions

---
