# 11 · Roadmap

These are **ideas under consideration**, not commitments and not features of the current version. They are grouped by the problem they would solve.

## Understanding more

| Idea | Value | Notes |
|---|---|---|
| **Optional AI assist for unsure cases** | Catches paraphrases that share no words with the knowledge base, such as "do your relatives keep well?" | Would be an admin switch. Would send the visitor's message and a few candidate answers to an external service, so it brings cost, latency and data-sharing considerations. Answers would still come only from the organisation's knowledge base |
| **Answer feedback with reasons** | Learn why an answer failed (wrong topic, out of date, unclear) | Extends the Not really button |
| **Entry suggestions** | Draft new entries from clusters of unanswered questions | Administrator reviews every suggestion |
| **Synonym suggestions** | Propose synonym groups from learned phrasings | Reduces manual tuning |

## Reaching more people

| Idea | Value |
|---|---|
| **Embeddable widget** | Add the assistant to any page of the organisation's own website with one snippet |
| **Messaging channels** | The same engine behind WhatsApp, SMS or social messaging |
| **Multilingual knowledge** | Entries and replies in several languages, with language detection |
| **Native-language voices** | Reply text and voice in the same language |

## Working better with humans

| Idea | Value |
|---|---|
| **Officer logins and assignment** | Let officers work inside the console, take ownership and reply from it |
| **Reply from the console** | Send the officer's response through the system and keep the thread |
| **Service-level reminders** | Highlight requests that have waited too long |
| **Two-factor sign-in** | Stronger protection for administrator accounts |

## Seeing more

| Idea | Value |
|---|---|
| **Analytics export** | Scheduled reports and CSV of key measures |
| **Topic trends** | See what visitors are asking about this week |
| **Weekly digest** | A short e-mail of gaps, requests and learning to review |

## Running more

| Idea | Value |
|---|---|
| **Approval workflow** | Edited answers go live after a second person approves |
| **Knowledge versioning** | See and restore earlier versions of an entry |
| **Public API and webhooks** | Connect La'DUO to ticketing, CRM and messaging tools |
| **Multi-tenant hosting** | Serve many organisations from one installation |
| **Single sign-on** | Use the organisation's identity provider for administrators |

## Principles for choosing what comes next

1. The organisation keeps ownership of its knowledge and data.
2. A human is always reachable.
3. Learning stays reviewable.
4. It must run on ordinary hosting unless the organisation chooses otherwise.
