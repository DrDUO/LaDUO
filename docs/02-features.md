# 02 · Features

<p align="center"><img src="images/08-feature-wall-3d.svg" alt="Feature wall" width="100%"></p>

## Visitor experience

| Feature | Detail |
|---|---|
| **No account needed** | A start page asks who the visitor is (categories set by the admin), an optional name, an e-mail address (required or optional by setting), and whether to enable voice |
| **Text chat** | Auto-growing message box, Enter to send, typing indicator, timestamps, conversation resumes after a page refresh |
| **Voice replies** | Answers are read aloud in the chosen accent, with adjustable speed and pitch, a stop button and an on-screen speaking indicator |
| **Voice input** | A microphone button turns speech into a question and sends it. Recognition runs in English (or the chosen English variant) |
| **Quick suggestions** | Popular questions and useful links in a side panel, plus "did you mean" buttons when the bot is unsure |
| **One-tap feedback** | Yes or Not really under every knowledge answer |
| **Forward to a human** | A button that opens a short form, then creates a request and shows a reference number |
| **Responsive** | Designed for desktop, tablet and phone, including a slide-over panel on small screens |

## Conversation intelligence

| Feature | Detail |
|---|---|
| **Conversational base** | 250+ starter entries: greetings by time of day, feelings, thanks, goodbyes, jokes, facts, games, proverbs, encouragement and common support questions |
| **Meaning-aware matching** | Contractions expanded, word forms reduced, built-in synonym groups plus admin-defined ones, typo repair |
| **Small talk first** | Exact phrase matching, then a meaning-based pass for rephrased small talk |
| **Ranking** | Question, keywords and learned phrasings are scored with weights that favour distinctive words |
| **Three outcomes** | Confident answer, "did you mean" suggestions, or a friendly fallback with a hand-off offer |
| **Ambiguity handling** | When two answers score almost the same, the visitor chooses |
| **Audience scoping** | An answer can be limited to certain visitor categories |
| **Answer variants** | Several versions of a reply, chosen at random, so the bot does not sound repetitive |
| **Placeholders** | Organisation name, contact details, time, date and the visitor's name are filled in automatically |
| **Safety replies** | Short, general responses to emergencies and distress that point to local emergency services |

## Learning

| Feature | Detail |
|---|---|
| **Learns wording** | A Yes stores the visitor's phrasing as a learned phrasing of that answer |
| **Remembers mistakes** | A Not really records the phrasing as a wrong match and demotes it |
| **Feedback influence** | Answers with better ratings rank slightly higher, within strict limits |
| **Review console** | Approve, reject, delete or promote any learned phrasing into the entry's keywords |
| **Knowledge gaps** | A ranked list of questions the bot could not answer, with one-click "add answer" |
| **Weak answers** | Entries that are frequently rated unhelpful |

## Human hand-off

| Feature | Detail |
|---|---|
| **Officer per category** | Each topic can have its own officer and address, with a default inbox as fallback |
| **Context included** | The e-mail carries the question, extra details, the visitor's contact, and what the bot said |
| **Reference numbers** | Every request gets a code such as `LD-8F2A41` |
| **Reply goes to the visitor** | The Reply-To header is the visitor's address |
| **Optional receipt** | The visitor can receive a confirmation with the reference |
| **Auto-forward rule** | An entry can be flagged so the officer is also notified whenever it is used |
| **Tracking** | Status (open, in progress, resolved), internal notes, resend, and "create knowledge entry" from the request |

## Knowledge management

| Feature | Detail |
|---|---|
| **Console editor** | Search, filter, bulk activate, bulk draft and bulk delete |
| **File import** | CSV (comma, semicolon, tab or pipe), JSON, or a simple `Q:` / `A:` text format, up to 5 MB |
| **Preview before saving** | Row-by-row check with errors and warnings |
| **Three import modes** | Add new only, update existing, or replace everything |
| **Template and export** | Download a template, or export the current knowledge in the same format for editing and re-upload |
| **Categories** | Created automatically on import, each with colour, icon and officer |
| **Draft status** | Work on entries without exposing them to visitors |

## Administration and insight

| Feature | Detail |
|---|---|
| **Dashboard** | Conversations with trend, share solved without an officer, helpful rate, open requests, 14-day activity chart, reply outcomes, most-used answers, unanswered questions, latest requests, setup checklist |
| **Conversations** | Searchable transcripts with feedback marks, CSV export |
| **Settings** | Organisation, assistant behaviour, voice, e-mail and officers, branding and search appearance |
| **Roles** | Administrator (everything) and editor (knowledge, requests, conversations, learning, categories, links) |
| **Installer** | A browser-based wizard checks requirements, creates the database and administrator, and loads the starter knowledge |

## Branding and reach

| Feature | Detail |
|---|---|
| **Organisation identity** | Name, tagline, description, logo, address, phone, website |
| **Brand colours** | Primary and secondary colours applied across the interface |
| **Useful links** | Shown on the landing page, in the chat panel and on request ("useful links") |
| **Search appearance** | Editable meta description and keywords |
| **Visitor categories** | For example Student, Staff, Visitor, or Customer, Partner. Fully editable |
