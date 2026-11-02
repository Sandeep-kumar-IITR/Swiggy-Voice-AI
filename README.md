# Swiggy Voice AI — Concept and Architecture

This repository documents an idea for a voice-first interface to food and grocery ordering. The aim is to let a user search, compare options and manage an order through a natural conversation rather than navigating several screens.

The current repository contains the concept and proposed architecture, not a complete working product. The features below describe the intended design.

## Intended user flow

1. The user speaks a request, such as asking for dinner options within a budget.
2. Speech recognition converts the audio into text.
3. A conversation layer identifies the task and asks for missing details.
4. An integration layer retrieves restaurants, menus or grocery items.
5. The assistant summarizes the choices and asks the user to confirm changes.
6. Checkout or payment actions require explicit user confirmation.

## Proposed components

- Speech-to-text and text-to-speech.
- Conversation state and intent handling.
- Tool integration for search, cart management and order status.
- Preference-aware recommendations.
- Confirmation and error-handling steps for actions with financial consequences.

## Architecture sketch

```mermaid
flowchart TD
    User --> Audio[Voice input]
    Audio --> STT[Speech recognition]
    STT --> Agent[Conversation and task orchestration]
    Agent --> Tools[Commerce API tools]
    Tools --> Agent
    Agent --> TTS[Spoken response]
    TTS --> User
```

## Implementation plan

- [ ] Build a text-only ordering flow against a mock API.
- [ ] Add tool schemas and input validation.
- [ ] Add conversation state and clarification handling.
- [ ] Integrate speech-to-text and text-to-speech.
- [ ] Add explicit confirmation before cart, checkout or payment changes.
- [ ] Add tests for ambiguous requests, failed tool calls and interrupted sessions.

## Engineering considerations

Voice interfaces need clear confirmation for address, item quantity, substitutions and payment. The system should never place an order based only on an ambiguous utterance. API credentials must remain on the server and should not be exposed to the client.

## Author

Sandeep Kumar · [GitHub](https://github.com/Sandeep-kumar-IITR)
