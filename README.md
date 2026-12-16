<p align="center">
  <img src="docs/images/00-banner.svg" alt="La'DUO: automated support chatbot" width="100%">
</p>

# La'DUO

**An automated support assistant that talks, listens, learns, and knows when to call a human.**

La'DUO answers visitors' questions from a knowledge base that the organisation owns and edits, by text or by voice. It remembers which answers actually helped, and anything it cannot solve is e-mailed to the right officer, with the full conversation attached. It is configured entirely from an admin console, so the same application can serve a university, a clinic, a bank, a shop or a public office without changing a line of code.

> Author: **Dosumu Ololade (DUO)** · Version 2.0 · This repository holds the **documentation and design material** only.

---

## At a glance

| | |
|---|---|
| **What it is** | A web-based support chatbot with a full admin console, built for organisations that want to own their knowledge and their data |
| **Who it serves** | Visitors (students, customers, staff, patients), support officers, and administrators |
| **How people talk to it** | Typing, or speaking. Replies can be read aloud in an accent the organisation chooses |
| **Where the knowledge lives** | In the database, edited in the console or uploaded as CSV, JSON or text. Never in code |
| **How it improves** | Every Yes or Not really teaches it; administrators review what it learned and what it could not answer |
| **What happens when it cannot help** | A numbered request goes by e-mail to the designated officer with the whole conversation |
| **Technology** | PHP 8, MySQL or MariaDB, plain JavaScript and CSS. No framework, no build step |

---

## The experience in pictures

### Visitors: type or speak, rate answers, never reach a dead end
<p align="center"><img src="docs/images/06-ui-visitor-chat-3d.png" alt="3D mockup of the visitor chat on desktop and phone" width="100%"></p>

### Officers: the unsolved question arrives with the full story
<p align="center"><img src="docs/images/07-ui-officer-console-3d.png" alt="3D mockup of the officer console and the notification e-mail" width="100%"></p>

*Mockups use a fictional organisation and illustrative content.*

---

## What makes La'DUO different

1. **Voice both ways, with a chosen accent.** Visitors can speak questions and hear replies. The administrator picks the accent: African, American, British, Russian, French and more, with English as the default language.
2. **Knowledge you own.** Every answer is a database record. Download a template, fill it in, upload it back, or export everything at any time. There is no lock-in and nothing hidden in code.
3. **A bot that learns, under human control.** One tap on Yes remembers the visitor's wording. One tap on Not really demotes a wrong match. Administrators can approve, reject or promote everything it learned.
4. **Understands different wordings of the same idea.** Contractions, word forms, built-in synonym groups and typo repair mean "is your family okay?" and "how are your folks?" reach the same answer.
5. **Always a human fallback.** Nothing found, or an answer rated unhelpful, and the visitor can forward the question in one tap. It lands as a tracked request with a reference number.
6. **Conversational from day one.** More than 250 starter entries cover greetings, feelings, small talk, jokes, games and common support questions, so the bot can hold a conversation before any organisation-specific knowledge exists.
7. **Any organisation, one installation each.** Name, logo, colours, useful links, visitor categories, officers per topic, voice and e-mail are all settings.
8. **Insight, not guesswork.** The dashboard shows what people ask, how often the bot solves things without help, and which questions have no answer yet.
9. **Secure by design.** CSRF protection, prepared statements, hashed passwords, login throttling, encrypted mail credentials, rate limits and validated uploads.

<p align="center"><img src="docs/images/08-feature-wall-3d.svg" alt="Feature wall" width="100%"></p>

---

## Architecture in one picture

<p align="center"><img src="docs/images/01-architecture-5-layer-3d.svg" alt="Five-layer 3D architecture" width="100%"></p>

Five independent layers: **Experience**, **Presentation**, **API and services**, **Intelligence core**, and **Data and integrations**. Each talks only to its neighbours, so any layer can be replaced or extended without disturbing the rest. See [Architecture](docs/03-architecture.md).

---

## Documentation

| Document | What you will find |
|---|---|
| [01 · Overview](docs/01-overview.md) | The problem, the solution, the audiences and the value |
| [02 · Features](docs/02-features.md) | The complete feature catalogue |
| [03 · Architecture](docs/03-architecture.md) | Layers, components, request lifecycle, design decisions |
| [04 · Conversation engine](docs/04-conversation-engine.md) | How the bot understands, decides and learns |
| [05 · Data model](docs/05-data-model.md) | The ten tables and their relationships |
| [06 · Admin console](docs/06-admin-console.md) | Every console module and the two roles |
| [07 · Security and privacy](docs/07-security-and-privacy.md) | Protections, data handling, limits |
| [08 · Deployment](docs/08-deployment.md) | Requirements, installation, operations |
| [09 · Knowledge format](docs/09-knowledge-format.md) | CSV, JSON and text file specification |
| [10 · Design language](docs/10-design-language.md) | Colours, typography, 3D interface principles |
| [11 · Roadmap](docs/11-roadmap.md) | Ideas under consideration |
| [12 · Presentation guide](docs/12-presentation-guide.md) | Slide outline and talking points for an international audience |

All diagrams are in [`docs/images`](docs/images) as SVG (crisp at any size) with PNG copies in [`docs/images/png`](docs/images/png) for slide decks.

---

## Status and scope

* This repository contains documentation and design assets. The application source code is maintained separately.
* "Any organisation" means each organisation runs **its own installation** with its own database. La'DUO is not a multi-tenant SaaS.
* Replies are written in English. The voice accent changes how they sound, not what they say.
* La'DUO matches questions against a curated knowledge base using lexical and meaning-aware matching. It is **not** a large language model and does not generate free-form answers. An optional AI-assist layer is described in the [roadmap](docs/11-roadmap.md) as an idea only.

---

<p align="center"><b>La'DUO</b> &middot; &copy; 2026 <em>Powered by <a href="https://dosumuololade.netlify.app">DUO</a></em>. All Right Reserved</p>
