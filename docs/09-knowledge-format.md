# 09 · Knowledge format

Knowledge can be edited in the console or uploaded as a structured file. Three formats are accepted: **CSV**, **JSON** and a **text block** format. The console provides a downloadable template and an export of the current knowledge in the same layout, so the cycle *export, edit, upload* works for any amount of content.

## Columns

| Column | Required | Meaning |
|---|---|---|
| `question` | Yes | The question or topic, written as a visitor would ask it |
| `answer` | Yes | The reply. Use `||` between several variants |
| `keywords` | No | Comma-separated phrases that should also lead to this answer |
| `category` | No | Category name. Created automatically if new. Decides which officer is notified |
| `audience` | No | `all` or a comma-separated list such as `Student,Staff` |
| `escalate` | No | `yes` to notify the officer whenever the answer is used. Default `no` |
| `status` | No | `active` or `draft`. Default `active` |
| `intent` | No | `faq` (default) or a conversational type: `greeting`, `smalltalk`, `capabilities`, `thanks`, `farewell`, `links`, `handoff` |
| `id` | No | Leave empty for new rows. Exports fill it in so that updates match the right entry |

Header names are flexible: `q`, `title` for question; `response`, `reply` for answer; `tags` for keywords; `department` for category.

## Placeholders

| Placeholder | Becomes |
|---|---|
| `{org_name}`, `{org_email}`, `{org_phone}`, `{org_website}`, `{org_address}` | Organisation details from Settings |
| `{org_tagline}`, `{org_description}` | Organisation text from Settings |
| `{bot_name}` | The assistant's name |
| `{name}` | The visitor's first name, or "there" |
| `{greeting}` | Good morning, afternoon or evening, from the organisation's time zone |
| `{time}`, `{date}` | Current time and date |
| `[links]` (on its own line) | Attaches the organisation's useful links as buttons |

## Examples

**CSV**

```csv
question,keywords,answer,category,audience,escalate,status,intent
How do I reset my password?,"forgot password, cannot login","Choose 'Forgot password' on the login page. A reset link is sent to your e-mail.||If it does not arrive, check your spam folder.",Account help,all,no,active,faq
Good morning,"good morning, morning","{greeting} How can I help you today?||Morning, {name}! What can I do for you?",Conversation,all,no,active,greeting
```

**Text blocks** (a line of three dashes separates entries)

```text
Q: What are your opening hours?
K: opening hours, working hours, are you open
A: Please check {org_website} for our current hours, or contact {org_email}.
C: General
AUD: all
ESC: no
STATUS: active
---
Q: How do I contact support?
K: contact, phone number, email address
A: You can reach {org_name} at {org_email} or {org_phone}.
```

**JSON**

```json
{
  "entries": [
    { "question": "How do I reset my password?",
      "keywords": "forgot password, cannot login",
      "answer": "Choose 'Forgot password' on the login page.",
      "category": "Account help", "audience": "all",
      "escalate": "no", "status": "active", "intent": "faq" }
  ]
}
```

## Import modes

| Mode | Behaviour |
|---|---|
| **Add new only** | Entries whose question already exists are skipped |
| **Update existing and add new** | Matched by `id`, otherwise by identical question text |
| **Replace everything** | Deletes all current entries (and what was learned for them) first. Requires an explicit confirmation |

Every upload shows a preview with errors (rows that will be skipped) and warnings (for example an audience name that is not in the visitor category list) before anything is saved. The import is transactional: if it fails, nothing changes.

## Limits

* Files up to 5 MB. UTF-8 is expected; Windows-1252 is detected and converted.
* Delimiters in CSV are detected automatically (comma, semicolon, tab, pipe).

## Writing entries that work well

| Do | Why |
|---|---|
| Write the question the way a visitor would ask it | Matching starts with the visitor's own words |
| Add 3 to 6 keyword phrases, including abbreviations and local terms | Covers other ways of asking |
| Keep answers short, then link out | Short replies read well and sound natural when spoken |
| Use `||` for two or three variants of friendly replies | Avoids repetition |
| Use placeholders for contact details | One change in Settings updates every answer |
| Use `draft` while writing | Keeps unfinished work away from visitors |
| After a request is solved, create an entry from it | The next visitor will not need to wait |
