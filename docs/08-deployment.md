# 08 · Deployment

<p align="center"><img src="images/05-deployment-topology-3d.svg" alt="Deployment topology" width="100%"></p>

La'DUO needs a web server with PHP, a MySQL-compatible database and a way to send e-mail. That is all.

## Requirements

| Item | Requirement |
|---|---|
| **PHP** | 8.0 or newer with the PDO MySQL, mbstring, OpenSSL and JSON extensions |
| **Database** | MySQL 5.7+ or MariaDB 10.3+, InnoDB, `utf8mb4` |
| **Web server** | Apache with `.htaccess` support (recommended). Nginx works if the protected folders are denied in its configuration |
| **Mail** | An SMTP account (any provider) or a host with a working mail function |
| **Browser for visitors** | Any modern browser. Voice replies work in current Chrome, Edge, Safari and Firefox; voice input works in Chrome, Edge and Safari |
| **Transport security** | HTTPS strongly recommended; required for voice input outside localhost |

## Installation

1. **Upload** the application folder to the web server (for example into a sub-folder or the site root).
2. Make sure the web server can **write** to three folders: the configuration folder (for the installer to save its settings), the storage folder (temporary files and logs) and the uploads folder (logos).
3. Open the **installer address** in a browser. It checks the requirements and shows what is missing.
4. Enter the **database details**, your **organisation name**, and the **administrator** name, e-mail and password.
5. Choose whether to load a **sample knowledge set** to try the bot straight away. The generic conversational starter pack is always loaded.
6. **Delete the installer folder** when it finishes.
7. **Sign in** at the admin address and follow the checklist on the dashboard.

## First-day configuration

| Task | Where |
|---|---|
| Name, tagline, description, logo, time zone | Settings, Organisation |
| Welcome message, thresholds, visitor categories | Settings, Assistant |
| Accent, speed, pitch, voice default | Settings, Voice |
| Default officer inbox, SMTP details, test message | Settings, Email and officers |
| Colours, meta tags | Settings, Branding and SEO |
| Officers per topic | Categories and officers |
| Useful links | Useful links |
| Knowledge | Import and export, or Knowledge base |

### Typical SMTP settings

| Provider type | Port | Security |
|---|---|---|
| Most modern providers | 587 | STARTTLS |
| Providers that require implicit TLS | 465 | SSL |
| Internal relays | 25 | None |

Always use the **Save and send test** button, and read the error message if the test fails; it reports the stage that failed (connection, encryption, authentication or rejection).

## Operations

| Topic | Guidance |
|---|---|
| **Backups** | Back up the database and the uploads folder. Export the knowledge base to a file now and then as an extra copy |
| **Upgrades** | Replace the application files, keeping the generated configuration file and the uploads folder |
| **Monitoring** | Check the requests inbox daily. The error log in the storage folder records server problems |
| **Capacity** | A standard shared host serves a typical organisation. For heavy traffic, move the database to its own server, use a managed SMTP service, and use shared session storage before adding web servers |
| **Housekeeping** | Review and delete old conversations according to your retention policy |

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Installer shows a red cross | A required PHP extension or a writable folder is missing. Fix and refresh |
| "Unexpected response from the server" in chat | A server-side error. Read the error log in the storage folder |
| Requests are created but no e-mail arrives | SMTP is not configured or rejected the message. Open the request: the delivery status and error are shown, and **Retry sending** is available |
| The bot gives the fallback message to everything | The knowledge base is empty or all entries are drafts. Load the starter pack or add entries |
| No voice | Voice replies are off, the device is muted, or the browser has no voice for the accent. Use the Preview button in Settings |
| The microphone does nothing | The browser blocked it, the site is not on HTTPS, or the browser lacks speech recognition |
| Cannot sign in after several attempts | Failed-login throttling. Wait 15 minutes |
| Colours or fonts look wrong | The visitor's network blocks the font or icon provider. The application falls back to system fonts |

## Offline and restricted networks

The interface loads web fonts and an icon set from public content networks. On networks that block them, text falls back to system fonts and icons may not appear. For a fully offline site, host those two assets locally.
