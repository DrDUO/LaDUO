# 05 · Data model

La'DUO stores everything in ten tables: knowledge, learning, conversations, requests, configuration and access. Nothing about the organisation is hard-coded.

<p align="center"><img src="images/04-data-model.svg" alt="Data model" width="100%"></p>

## Conversation, knowledge and learning

### `knowledge`: the brain
| Column | Meaning |
|---|---|
| `id` | Identifier |
| `intent` | `faq` for questions, or `greeting`, `smalltalk`, `capabilities`, `thanks`, `farewell`, `links`, `handoff` for conversational entries |
| `question` | The question or topic, written the way a visitor would ask it |
| `keywords` | Comma-separated phrases that should also lead to this entry |
| `answer` | The reply. May hold several variants separated by `||` and placeholders |
| `category_id` | Optional link to a category (and therefore to an officer) |
| `audience` | `all`, or a comma-separated list of visitor categories |
| `escalate` | If set, the officer is also notified whenever the entry is used |
| `status` | `active` (visible to the bot) or `draft` |
| `source` | `manual`, `import` or `learned` |
| `hits`, `helpful`, `unhelpful` | Usage and feedback counters |
| `created_by`, `created_at`, `updated_at` | Audit fields |

### `learned_queries`: memory
| Column | Meaning |
|---|---|
| `knowledge_id` | The entry the wording relates to (deleted with the entry) |
| `query_text` | A readable copy of the visitor's wording |
| `signature` | The wording reduced to sorted word stems; used for matching |
| `polarity` | `+1` confirmed helpful, `-1` marked as a wrong match |
| `weight` | How many times the same signature was seen |
| `status` | `approved` or `rejected` by an administrator |

### `conversations` and `messages`
| Table | Holds |
|---|---|
| `conversations` | One row per chat: a random token, the visitor category, optional name and e-mail, whether voice was enabled, IP address, browser string, start and last activity |
| `messages` | Each turn: role (`user` or `bot`), text, the knowledge entry used, confidence, outcome, and the visitor's feedback (`+1` or `-1`) |

Outcomes recorded on bot messages: `answered`, `suggest`, `fallback`, `smalltalk`, `links`, `handoff`, `escalated`, `learned`.

## Hand-off

### `categories`: topic and officer
| Column | Meaning |
|---|---|
| `name` | Unique category name |
| `description` | Short description |
| `officer_name`, `officer_email` | The designated officer for this topic |
| `color`, `icon` | Appearance in the console |

### `escalations`: requests
| Column | Meaning |
|---|---|
| `ref` | Unique reference such as `LD-8F2A41` |
| `conversation_id`, `category_id` | Origin and routing |
| `user_name`, `user_email`, `audience` | Who asked |
| `query`, `details`, `bot_response` | What was asked, what the visitor added, what the bot said |
| `officer_email` | Where it was sent |
| `status` | `open`, `in_progress`, `resolved` |
| `mail_sent`, `mail_error` | Delivery result, so failures are visible and can be retried |
| `admin_note` | Private note for the team |
| `created_at`, `resolved_at` | Timeline |

## Configuration and access

| Table | Purpose |
|---|---|
| `settings` | Key and value pairs (more than 30 keys): organisation, assistant, voice, mail, brand, search appearance, synonyms, visitor categories |
| `links` | Useful links: label, address, description, icon, order, visibility |
| `admins` | Console accounts: name, e-mail, password hash, role (`admin` or `editor`), status, last sign-in |
| `login_attempts` | Failed sign-ins, used to throttle attacks |

## Relationships

* A conversation has many messages. A message may point to the knowledge entry that produced it.
* A knowledge entry may belong to one category and has many learned phrasings.
* A request belongs to a conversation and a category.
* Deleting a conversation removes its messages. Deleting an entry removes its learned phrasings. Deleting a category leaves its entries uncategorised.

## Conventions

* All text is stored as UTF-8 (`utf8mb4`), so any language and symbol is safe.
* Times are written by the application in the organisation's configured time zone.
* The SMTP password is stored encrypted; passwords of administrators are stored as hashes.
