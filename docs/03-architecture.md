# 03 · Architecture

La'DUO is a conventional, dependency-light web application: PHP on the server, MySQL or MariaDB for storage, plain JavaScript and CSS in the browser. There is no framework, no package manager and no build step, which keeps it easy to host, audit and maintain.

<p align="center"><img src="images/01-architecture-5-layer-3d.svg" alt="Five-layer architecture" width="100%"></p>

## The five layers

| # | Layer | Responsibility | Main parts |
|---|---|---|---|
| 5 | **Experience** | Where people meet the product | Desktop and mobile browsers, microphone (speech-to-text), speaker (text-to-speech), administrator browser |
| 4 | **Presentation** | What people see | Landing page, start gate, chat interface, admin console (11 modules), installer |
| 3 | **API and services** | Small, guarded JSON endpoints | Message, feedback and hand-off endpoints, authentication and sessions, security guard (CSRF tokens, rate limits) |
| 2 | **Intelligence core** | Understanding, deciding, learning | Text normaliser, small-talk matcher, knowledge ranker, learning engine, hand-off router |
| 1 | **Data and integrations** | Persistence and the outside world | MySQL or MariaDB, SMTP mailer, file storage, knowledge files, settings store |

Rules that keep the layers independent:

* Presentation never contains knowledge; it renders what the database holds.
* The API layer performs validation and security checks, then calls the intelligence core. It never matches text itself.
* The intelligence core reads knowledge and learning data and returns a structured decision. It has no idea how that decision is displayed.
* Integrations (mail, files) are reached only through the services that need them.

## Request lifecycle

<p align="center"><img src="images/02-conversation-pipeline-3d.svg" alt="Conversation pipeline" width="100%"></p>

1. The browser sends the visitor's message to the message endpoint with a CSRF token.
2. The endpoint checks the session, the message length and the rate limit, and stores the message.
3. The intelligence core normalises the text, tries small talk, ranks the knowledge base and decides between answering, suggesting and falling back.
4. The reply is stored with its confidence and outcome, then returned as JSON with suggestions, links and flags (feedback allowed, hand-off offered).
5. The browser shows the reply and, if voice is on, speaks it.
6. If the visitor taps Yes or Not really, the feedback endpoint updates statistics and the learning tables.
7. If the visitor asks for a human, the hand-off endpoint creates a request and e-mails the officer.

## Components

| Component | Purpose |
|---|---|
| **Bootstrap** | Loads configuration, starts a hardened session, sets the time zone |
| **Database layer** | A thin wrapper over PDO with prepared statements and typed binding |
| **Helpers** | Escaping, URLs, CSRF tokens, flash messages, settings, encryption of secrets, voice accent presets |
| **Authentication** | Administrator login with throttling, session regeneration and role checks |
| **Conversation engine** | Normalisation, small-talk matching, ranking, decisions, rendering of answers, learning |
| **Mailer** | A built-in SMTP client (STARTTLS, SSL or none) with a fallback to the host's mail function; branded HTML e-mail templates |
| **Knowledge import and export** | Parsing and validating CSV, JSON and text files; preview; transactional commit; export and templates |
| **Statistics** | Dashboard figures, knowledge-gap queries |
| **Chat client** | Message rendering, feedback, hand-off form, speech synthesis and recognition |
| **Admin client** | Confirm dialogs, bulk selection, charts, uploads, voice preview |

## Pages and endpoints

| Area | Items |
|---|---|
| **Public pages** | Landing page, start gate, chat |
| **Public endpoints** | Message, feedback, hand-off (all JSON, POST only) |
| **Admin pages** | Dashboard, knowledge base, entry editor, import and export, learning, categories and officers, requests, conversations, useful links, settings, admin users, profile, login and logout |
| **Installer** | A one-time wizard, removed after use |

## Key design decisions

| Decision | Reason |
|---|---|
| **Knowledge in the database, not in code** | The organisation can change answers without a developer, and can export them at any time |
| **Curated answers instead of generated text** | Predictable, auditable replies; no risk of invented facts |
| **Lexical and meaning-aware matching rather than a hosted AI service** | Works on ordinary hosting, keeps visitor text on the organisation's own server, no per-message cost |
| **Learning is reviewable** | Automated learning is useful only if people can see and correct it |
| **Human hand-off as a first-class feature** | A support tool must never leave a visitor stranded |
| **Browser speech APIs for voice** | No audio is sent to the server; voice works without extra infrastructure |
| **Own SMTP client** | No library to install; works on shared hosting, with a clear error message when delivery fails |
| **PHP and MySQL** | Available almost everywhere, including low-cost shared hosting |
| **Plain JavaScript** | No build tooling, easy to read and to host |

## Extension points

* **Channels.** The message endpoint is channel-neutral JSON, so a web widget or messaging channel could call the same engine.
* **Matching.** The ranking step could be supplemented by an optional external service for unsure cases (see the [roadmap](11-roadmap.md)).
* **Notifications.** Hand-off currently uses e-mail through one mailer class; other transports can be added beside it.
* **Branding.** Colours, logo and copy come from settings, not from templates.
