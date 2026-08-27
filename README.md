# 🔍 TruthLens

### AI-Powered Fraud Intelligence Platform

TruthLens is an **AI-powered fraud intelligence platform** designed to help users identify and understand potential scams before they become victims.

Unlike basic fraud detection systems that simply say **"Scam Detected"**, TruthLens follows a **Detect → Explain → Act** approach.

It analyzes suspicious **messages, URLs, screenshots, and audio**, generates a **0–100 risk score**, explains the reasons behind the risk, identifies the likely scam type, and recommends the safest next action.

---

## 🚨 Problem

Online fraud is becoming increasingly sophisticated.

Scammers use:

- Phishing links
- Fake payment requests
- Impersonation messages
- Fraudulent offers
- Fake customer-support messages
- Suspicious screenshots
- Social-engineering calls and audio

Many existing fraud detection tools only tell users whether something is suspicious without explaining **why** or **what the user should do next**.

---

## 💡 Our Solution

**TruthLens** provides an intelligent fraud analysis system that helps users make safer decisions.

### 🔄 Detect → Explain → Act

**1. Detect 🔎**  
Analyze the submitted content and detect potential fraud indicators.

**2. Explain 🧠**  
Provide a clear explanation of why the content may be suspicious.

**3. Act 🛡️**  
Recommend the safest next step for the user.

---

## ✨ Key Features

### 💬 Message Analysis
Analyze suspicious SMS, WhatsApp messages, emails, and other text content.

### 🔗 URL Analysis
Analyze suspicious URLs and identify potential phishing or malicious websites.

### 🖼️ Screenshot Analysis
Analyze screenshots containing suspicious messages, payment requests, offers, or other potential scams.

### 🎙️ Audio Analysis
Analyze suspicious audio and identify potential fraud and social-engineering indicators.

### 📊 Risk Score

TruthLens generates a **0–100 fraud risk score** to help users quickly understand the potential level of danger.

| Risk Score | Risk Level |
|------------|------------|
| 0–20 | 🟢 Low |
| 21–40 | 🟡 Moderate |
| 41–60 | 🟠 Suspicious |
| 61–80 | 🔴 High |
| 81–100 | 🚨 Critical |

### 🧠 Explainable Detection

Instead of simply reporting a scam, TruthLens explains the suspicious indicators detected in the content.

### 🏷️ Scam Classification

The system can identify likely scam categories such as:

- Phishing
- Payment Fraud
- Impersonation
- Investment Scam
- Job Scam
- OTP Scam
- Fake Support Scam
- Social Engineering

### 🛡️ Safety Recommendation

TruthLens provides actionable recommendations such as:

- Don't click the link
- Don't share OTPs or passwords
- Verify the sender
- Don't transfer money
- Report the suspicious account
- Contact the official organization

---

## 🏗️ System Architecture

```text
                 ┌──────────────────┐
                 │      User        │
                 └────────┬─────────┘
                          │
                          ▼
                 ┌──────────────────┐
                 │    TruthLens     │
                 │   Web Interface  │
                 └────────┬─────────┘
                          │
                          ▼
              ┌────────────────────────┐
              │      FastAPI Backend    │
              └────────────┬───────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Message AI       URL Analysis      Media AI
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                  ┌─────────────────┐
                  │ Fraud Detection │
                  │   & Analysis    │
                  └────────┬────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │   Risk Score    │
                  │      0–100      │
                  └────────┬────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Explanation + Scam  │
                │ Type + Action       │
                └─────────────────────┘
