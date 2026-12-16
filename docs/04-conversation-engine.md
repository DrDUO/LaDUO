# 04 · Conversation engine

This document explains how La'DUO turns a visitor's message into a reply, and how it improves over time. It describes behaviour and parameters; it contains no source code.

<p align="center"><img src="images/02-conversation-pipeline-3d.svg" alt="Conversation pipeline" width="100%"></p>

## 1 · Normalising the message

| Step | What happens | Example |
|---|---|---|
| **Clean** | Markup is removed, spaces collapsed, length capped at 500 characters | `  hello   <b>there</b>  ` → `hello there` |
| **Contractions** | Common contractions are expanded so every spelling is equal | `you're`, `youre`, `you are` → `you are` |
| **Endings** | `'ll`, `'re`, `'ve`, `'m`, `'d` are expanded while the apostrophe is still visible | `I'll help` → `I will help` |
| **Stop words** | Everyday filler words are ignored when matching questions | `how do I pay` → `pay` |
| **Word forms** | Plurals and endings are reduced, long words are shortened to a stable stem | `registration`, `registered`, `register` → one stem |
| **Synonyms** | Words with the same meaning are unified using about 50 built-in groups plus the administrator's own | `kids`, `children`, `child` → one token |
| **Typo repair** | Unknown words of five letters or more snap to the closest known word (one edit, or two for long words) | `registeration` → `registration` |

## 2 · Small talk

Greetings, thanks, feelings, jokes and similar entries use a dedicated matcher.

**Pass 1: exact phrase.** For messages of up to 8 words, the bot looks for a saved phrase word for word. A match counts when the phrase covers at least half of the message, so "hello, I need to reset my password" is not mistaken for a greeting. If the phrase is the **entire** message, it always wins over a knowledge answer.

**Pass 2: same meaning, different wording.** For messages of up to 10 words, the important words are compared, ignoring order and filler. Only saved phrases of three or more words take part, at least 75 percent of the phrase's important words must be present, and at least half of the message's. Ties between look-alike phrases are broken by the plain words, so "how is your family" beats "do you have a family" for "is your family okay?".

A confident knowledge answer always beats a meaning-based small-talk guess.

## 3 · Ranking the knowledge base

Each active question entry is scored from several facets:

* its **question**,
* each **keyword or phrase**,
* every **learned phrasing** that visitors confirmed.

For each facet the engine measures how much of the visitor's message it explains and how much of the facet the message covers, then combines the two. Words that appear in few entries count more than words that appear everywhere. The best facet is blended with the overall coverage of the message.

Adjustments:

| Adjustment | Effect |
|---|---|
| Learned phrasing | Counts slightly more than a written keyword |
| Rejected phrasing | The entry is demoted when a very similar wording was previously marked wrong |
| Feedback history | Better-rated answers gain a small, capped nudge |
| Audience | Entries scoped to the visitor's category get a small boost |
| Visitor category | Entries not meant for the visitor's category are excluded |

## 4 · Deciding

<p align="center">

| Score | Outcome |
|---|---|
| At or above the **confident** threshold (default 0.58) | **Answer**, with Yes or Not really buttons |
| Between the thresholds | **Did you mean...?** with up to three question buttons |
| Below the **minimum** threshold (default 0.30) | **Friendly fallback** with a hand-off button |
| Two different entries within 0.04 of each other | **The visitor chooses** between them |

</p>

Both thresholds are adjustable in the console. Messages with no readable words (for example only emoji) receive a gentle request to rephrase.

Every reply is guaranteed to contain text. If a setting is blank, the built-in default is used; the browser also shows a safe message if a reply ever arrives empty.

## 5 · Rendering the answer

* **Variants.** An answer can hold several versions separated by `||`. One is chosen at random.
* **Placeholders.** `{greeting}`, `{name}`, `{bot_name}`, `{org_name}`, `{org_email}`, `{org_phone}`, `{org_website}`, `{org_address}`, `{org_tagline}`, `{org_description}`, `{time}` and `{date}` are filled in.
* **Links.** A line containing `[links]` attaches the organisation's useful links as buttons.
* **Auto-forward.** If the entry is flagged, a request is also created and the visitor is told its reference.

## 6 · Learning

<p align="center"><img src="images/03-learning-loop-3d.svg" alt="Learning loop" width="100%"></p>

| Event | What is stored | Effect on the next conversation |
|---|---|---|
| Visitor taps **Yes** | The visitor's wording as a learned phrasing of that entry, plus a helpful count | Similar wording scores higher and is answered directly |
| Visitor taps **Not really** | The wording as a rejected phrasing, plus an unhelpful count; a hand-off is offered | That entry is demoted for very similar wording |
| Administrator **approves, rejects, deletes or promotes** | A learned phrasing is kept, ignored, removed, or turned into a keyword of the entry | Humans decide what the bot keeps |
| **Knowledge gap** | Questions that ended in a fallback, grouped by wording | One click creates a new entry |

Safeguards:

* Echoes of the entry's own question or keywords are not stored as new learning.
* Each entry keeps at most 60 learned phrasings per direction; the least-used are discarded first.
* The influence of feedback on ranking is small and capped, so a few votes cannot take over the results.
* Learned phrasings are stored as sorted word stems, not as raw conversations.

## 7 · Voice

| Direction | How it works |
|---|---|
| **Speaking** | The browser's speech synthesis reads the reply in the chosen accent, in short chunks, skipping web addresses. For African English accents the engine falls back through close neighbours (for example Nigerian, South African, Kenyan, then British) if an exact voice is not installed |
| **Listening** | The browser's speech recognition converts speech to text. It listens in English: the chosen English variant, or US English when the accent is another language |
| **Control** | Voice on or off per visitor; speed, pitch and accent set by the administrator |

Voices come from the visitor's device and browser, so availability varies. The interface tells the visitor when a close match is used.
