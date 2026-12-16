# 12 · Presentation guide

A ready outline for introducing La'DUO to an international audience: investors, partners, institutions or technical reviewers. Every slide uses an image from this repository (PNG copies are in `docs/images/png`).

## The pitch in three lengths

**10 seconds.** La'DUO is a support assistant that answers by text or voice from knowledge you own, learns from every conversation, and hands anything it cannot solve to the right person.

**30 seconds.** Organisations answer the same questions every day, and visitors wait. La'DUO answers routine questions instantly, in text or in a voice and accent you choose. It learns which answers helped, shows you what it could not answer, and sends the rest to the right officer by e-mail with the full conversation. It runs on ordinary hosting and the knowledge stays yours.

**2 minutes.** Add: the visitor needs no account; the bot understands different wordings, not just exact phrases; knowledge is a file you can download, edit and upload; administrators review everything it learns; every organisation sets its own name, colours, links and officers; there is a built-in conversational base so it feels natural on day one; and the whole system is a small PHP and MySQL application with a one-minute installer.

## Slide outline (14 slides)

| # | Slide | Message | Visual |
|---|---|---|---|
| 1 | **Title** | La'DUO: automated support that talks, listens, learns | `00-banner` |
| 2 | **The problem** | Repeated questions, waiting visitors, dead-end chatbots, locked-in knowledge | Three short statements |
| 3 | **The idea** | Own your knowledge, let feedback teach, keep a human one tap away | `08-feature-wall-3d` |
| 4 | **Visitor experience** | Type or speak, hear the answer, rate it, never reach a dead end | `06-ui-visitor-chat-3d` |
| 5 | **Officer experience** | The unsolved question arrives with the full story | `07-ui-officer-console-3d` |
| 6 | **How it understands** | Contractions, synonyms, typo repair, meaning-aware small talk | `02-conversation-pipeline-3d` |
| 7 | **How it learns** | Yes teaches, Not really corrects, humans review | `03-learning-loop-3d` |
| 8 | **Knowledge you own** | Template, upload, export, preview, three import modes | A screenshot of the import page, or the format table from [09](09-knowledge-format.md) |
| 9 | **Voice** | Admin-chosen accent, speed and pitch; speech runs in the browser | Voice settings and chat header from the visitor mockup |
| 10 | **Architecture** | Five independent layers | `01-architecture-5-layer-3d` |
| 11 | **Data model** | Ten tables; nothing in code | `04-data-model` |
| 12 | **Security and privacy** | CSRF, hashing, throttling, encryption, rate limits, no audio stored | The protections table from [07](07-security-and-privacy.md) |
| 13 | **Deployment** | One-minute install on ordinary hosting | `05-deployment-topology-3d` |
| 14 | **Roadmap and invitation** | Ideas ahead; how to pilot | The first table from [11](11-roadmap.md) |

## A five-minute live demo

1. **Landing page.** Point out the organisation's own name, tagline and links. Click *Start chatting*.
2. **Start page.** Choose a visitor category, enter an e-mail, switch **Voice replies** on.
3. **Greeting.** Type or say "good morning". The bot answers in the chosen accent.
4. **A real question.** Ask a question with a typo, for example "how do i reset my pasword". Show the answer and tap **Yes**.
5. **A different wording.** Ask "is your family okay?" to show meaning-aware small talk.
6. **A dead end, handled.** Ask something not in the knowledge base. Show the fallback and tap **Forward to a support officer**. Add a detail and send.
7. **Switch to the console.** Open **Requests**: the new request, the transcript, the delivery status.
8. **Close the loop.** Click **Create knowledge entry**, write the answer, save.
9. **Ask again.** Return to the chat and ask the same question: now it answers.
10. **Settings.** Show the **Voice** tab with Preview, then change the brand colour.

## Questions you should expect

| Question | Honest answer |
|---|---|
| *Is this AI or a large language model?* | It uses lexical and meaning-aware matching over a curated knowledge base, plus feedback learning. It does not generate free-form text, which keeps answers predictable. An optional AI assist is on the roadmap |
| *Can it handle other languages?* | Replies are in English today. Accents change the sound only. Multilingual knowledge is on the roadmap |
| *Where is the data?* | On the organisation's own server and database. Voice is processed in the visitor's browser; no audio is stored |
| *What does it cost to run?* | Ordinary web hosting and an e-mail account. There is no per-message charge |
| *How long to deploy?* | The installer takes about a minute. Building good knowledge takes as long as writing good answers; a conversational starter pack is included |
| *How do you stop it giving wrong answers?* | It answers only from approved entries, shows confidence-based behaviour (answer, suggest, fall back), and administrators review what it learned and what it could not answer |
| *What if the bot cannot help?* | One tap sends the question to the designated officer by e-mail, with a reference number, and tracks it in the console |
| *Can several organisations share one installation?* | No. Each organisation has its own installation and database. Multi-tenant hosting is a roadmap idea |
| *Does it work on phones?* | Yes. The same interface adapts to phones and tablets, including voice input where the browser supports it |
| *Is it secure?* | It applies standard protections (listed in [07](07-security-and-privacy.md)). It has not had an independent audit yet; one is advisable before handling sensitive data |

## Presenting tips

* Lead with the **visitor and officer pictures**; they explain the product in seconds.
* Use the **learning loop** to answer "how is this different from an FAQ page".
* Keep **voice** for the live demo: it is memorable. Test the device's voices beforehand using the Preview button.
* State the **limits** early. Credibility with an international audience comes from precision.
