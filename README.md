# 🎙️ Swiggy Voice AI

**An AI-powered voice commerce platform built on top of Swiggy MCP APIs — order food and groceries just by talking.**

Swiggy Voice AI replaces screens, taps, and typing with natural, multi-turn voice conversations delivered through a dedicated smart voice device. It's built to make digital ordering effortless for elderly users, multilingual households, foreigners, and anyone who finds traditional app-based ordering a hassle.

---

## 🌟 Vision

Traditional food-ordering apps require users to:

- Navigate multiple screens
- Understand app flows
- Type queries manually
- Read menus and filters
- Handle language barriers

**Swiggy Voice AI replaces all of this with conversational ordering.**

> *"Order two masala dosas from a nearby vegetarian restaurant."*
>
> *"Get groceries for breakfast tomorrow under ₹500."*

The AI assistant understands intent, asks clarifying follow-up questions, builds the cart, and places the order — all through Swiggy MCP APIs.

---

## ✨ Core Features

| Feature | Description |
|---|---|
| 🎤 **Voice-First Ordering** | Complete hands-free interaction — no screen required |
| 🌐 **Multilingual Support** | English, Hindi, and regional languages |
| 🧠 **Conversational AI** | Maintains context across multi-turn interactions |
| 🎯 **Smart Recommendations** | Suggests restaurants, dishes, and groceries based on preference, budget, cuisine, time of day, and history |
| ♿ **Accessibility-First Design** | Built for elderly users, first-time digital users, foreigners, users with literacy barriers, and visually impaired users |

---

## 🏗️ System Architecture (HLD)

```
+-----------------------+
|   Smart Voice Device  |
|   Mic + Speaker       |
+-----------+-----------+
            |
            v
+-----------------------+
|  Speech-to-Text Layer |
+-----------+-----------+
            |
            v
+-----------------------+
|    AI Orchestrator    |
|  LLM + Context Engine |
+-----------+-----------+
            |
    +-------+--------+
    |                |
    v                v
+---------+   +----------------+
| Swiggy  |   | Recommendation |
| MCP API |   |    Engine      |
+---------+   +----------------+
    |
    v
+-----------------------+
|  Cart / Checkout Flow |
+-----------------------+
    |
    v
+-----------------------+
|    Order Tracking     |
+-----------------------+
```

---

## 🔧 Low-Level Design (LLD)

### 1. Smart Voice Device
Captures user voice, streams audio, and plays assistant responses.

**Possible hardware:** ESP32 · Raspberry Pi · Custom Linux board

### 2. Speech Processing Service
Handles speech-to-text conversion, language detection, and noise filtering.

**Input:** Raw audio stream
**Output:** Structured text query

```json
{
  "language": "hi",
  "text": "Mujhe dosa order karna hai"
}
```

### 3. AI Conversation Engine
Handles intent detection, context management, multi-turn conversations, and order workflow orchestration.

**Example intents:**
- `SearchRestaurant`
- `AddToCart`
- `Checkout`
- `TrackOrder`
- `RepeatLastOrder`

### 4. Recommendation Engine
Uses user preferences, time of day, cuisine history, budget, ratings, and delivery time to make suggestions.

> *"You usually order South Indian food in the morning. Would you like dosa again?"*

### 5. Swiggy MCP Integration Layer
Handles restaurant search, menu retrieval, cart management, address handling, payment flow, and order tracking.

---

## 🛵 Happy Flow — Food Ordering

| Step | Actor | Action |
|---|---|---|
| 1 | User | *"Order biryani."* |
| 2 | AI | *"Would you prefer chicken, veg, or mutton biryani?"* |
| 3 | System | Fetches nearby restaurants, ratings, delivery time, and price range via Swiggy MCP API |
| 4 | AI | *"I found Meghana Biryani and Sharief Bhai. Which one would you like?"* |
| 5 | User | *"Meghana."* → AI: *"Added Chicken Biryani to your cart."* |
| 6 | AI | *"Your total is ₹320. Shall I place the order?"* |
| 7 | System | Order placed through Swiggy MCP APIs |
| 8 | AI | *"Your order will arrive in 28 minutes."* |

## 🛒 Grocery Ordering Flow

```
User Voice
   |
   v
Intent Detection
   |
   v
Instamart Product Search
   |
   v
AI Recommendation
   |
   v
Cart Creation
   |
   v
Checkout
   |
   v
Delivery Tracking
```

---

## 🗺️ Roadmap

**Phase 1**
- [ ] Dedicated voice hardware
- [ ] Food ordering
- [ ] Grocery ordering
- [ ] English + Hindi support

**Phase 2**
- [ ] Regional language support
- [ ] Personalized memory
- [ ] AI recommendations
- [ ] Smart reorder system

**Phase 3**
- [ ] Alexa integration
- [ ] Google Assistant support
- [ ] Smart home integration
- [ ] Wearable integration

---

## 🛠️ Tech Stack

**Backend:** Python · FastAPI · Node.js
**AI Layer:** LLM orchestration · Conversational memory · Intent classification
**Infra:** Docker · Kubernetes · Cloud deployment
**Voice Stack:** Speech-to-text · Text-to-speech · Audio streaming
**Security:** OAuth-based authentication · Secure MCP token handling · Encrypted communication · User consent-based ordering

---

## ⚡ Scalability

Designed to support:

- Multi-device interactions
- Real-time voice streaming
- High concurrency
- Context-aware sessions

---

## 💬 Example Conversation

```
User: "Order groceries for breakfast."
AI:   "How many people should I order for?"
User: "Three."
AI:   "I found bread, milk, eggs, and fruits under ₹450. Shall I place the order?"
```

---

## 🔭 Long-Term Vision

Build a **universal conversational commerce platform** where users interact naturally with services instead of navigating apps manually.

Swiggy Voice AI aims to make food and grocery ordering **accessible, inclusive, and effortless for everyone.**

---

<p align="center">Made with ❤️ for a screen-free ordering experience</p>
