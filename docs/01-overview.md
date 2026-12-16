# 01 · Overview

## The problem

Organisations answer the same questions every day: how to reset a password, what the opening hours are, where to find a form, why a payment has not shown. Each repeat costs staff time and leaves visitors waiting, especially outside office hours.

Ready-made chatbots help, but they usually bring three problems:

* **Locked-in knowledge.** Answers are buried in code or in a vendor's platform and are hard to export or audit.
* **Static behaviour.** The bot never gets better unless someone rewrites it, so the same misunderstandings repeat.
* **Dead ends.** When the bot is stuck, the visitor is stuck. The question rarely reaches a human with enough context to act on it.

## The solution

La'DUO is a support assistant built around three ideas.

1. **The organisation owns the knowledge.** Answers live in a database that administrators edit in a console or upload from a file. Nothing about the organisation is written in code.
2. **Feedback is the teacher.** Visitors rate answers with one tap. The assistant remembers the wording that worked, remembers the wording that did not, and administrators stay in control of what it keeps.
3. **A human is always one tap away.** When the assistant cannot solve a problem, it creates a numbered request, e-mails the designated officer with the full context, and lets the officer reply directly to the visitor.

<p align="center"><img src="images/06-ui-visitor-chat-3d.png" alt="Visitor chat in 3D" width="100%"></p>

## Who uses it

| Audience | What they do | What they get |
|---|---|---|
| **Visitors** (students, customers, staff, patients) | Type or speak a question, rate the answer, forward it to a human if needed | Fast answers at any hour, in their own words, with no account |
| **Support officers** | Receive requests by e-mail, handle them in the console | The question, the visitor's details and the conversation in one place |
| **Knowledge editors** | Maintain answers, review what the bot learned, fill gaps | A clear list of what visitors ask that has no answer yet |
| **Administrators** | Configure the organisation, voice, e-mail and accounts | Full control without touching code |

## Value

* **Availability.** Questions are answered at any hour, including nights and holidays.
* **Efficiency.** Routine questions are solved without staff. Officers see only what needs a person.
* **Quality that compounds.** Each conversation adds knowledge: new wordings, new gaps found, new entries written.
* **Ownership.** Knowledge can be exported in open formats at any time.
* **Accessibility.** Voice input and spoken replies help visitors who prefer to talk or who find typing difficult.
* **Brand fit.** Name, logo, colours, links and voice make the assistant feel like part of the organisation.

## How it is positioned

| | Typical FAQ page | Generic chatbot platform | **La'DUO** |
|---|---|---|---|
| Visitors talk in their own words | No | Yes | **Yes** |
| Voice in and out | No | Sometimes | **Yes, accent chosen by the organisation** |
| Knowledge exportable and editable by the organisation | Yes | Varies | **Yes, CSV, JSON and text** |
| Learns from visitor feedback | No | Varies | **Yes, with human review** |
| Hands unsolved questions to the right person | No | Varies | **Yes, by category, with context and a reference number** |
| Runs on a standard web host | Yes | Usually hosted by the vendor | **Yes, PHP and MySQL** |
| Generates free-form answers | n/a | Often | **No. It answers from curated knowledge** |

The last row is deliberate: answers come only from content the organisation has approved, which keeps replies predictable and auditable.

## Scope and honest limits

* Each organisation runs its own installation. There is no shared multi-tenant service.
* Replies are written in English. Voice accents change the sound, not the language of the text.
* Voices depend on each visitor's device and browser. If an exact accent is missing, the closest one is used.
* The assistant matches questions against curated knowledge. It does not invent answers.
