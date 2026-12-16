# 10 · Design language

La'DUO's interface is built to feel confident and friendly: warm brand colours, generous depth, and motion that explains rather than decorates.

<p align="center"><img src="images/06-ui-visitor-chat-3d.png" alt="Visitor chat in 3D" width="100%"></p>

## Brand

The identity comes from the logo: a speech bubble split in coral and amber, smiling, with a spark.

| Asset | Use |
|---|---|
| Logo with wordmark and descriptor "Automated support · Chatbot" | Light backgrounds, headers, e-mail, start page |
| Bubble mark alone | Dark backgrounds, avatars, favicons, the admin sidebar |
| Brand gradient (coral to amber) | Primary buttons, chat header, user messages, highlights |

## Colour

| Role | Name | Hex |
|---|---|---|
| Primary | Coral | `#FE4D53` |
| Secondary | Amber | `#FBAF01` |
| Ink | Black | `#000000` |
| Surface | White | `#FFFFFF` |
| Dark surface | Charcoal | `#15151B` |
| Page background | Mist | `#F4F5F9` |
| Borders | Line | `#E6E8F0` |
| Accent: voice and info | Violet | `#7B5CFA` |
| Accent: success and learning | Teal | `#12B5A6` |
| Accent: links and data | Sky | `#2D8CFF` |
| Accent: highlights | Pink | `#F0489B` |

Coral and amber can be changed per organisation in Settings. Accents are used to separate categories (feature tiles, charts, statuses), never as large backgrounds.

## Typography

| Use | Typeface | Notes |
|---|---|---|
| Headlines and numbers | **Bricolage Grotesque** | Characterful and legible at large sizes |
| Interface and body | **Figtree** | Clear, friendly, strong at small sizes |
| Fallback | System UI fonts | Used automatically if web fonts are blocked |

## The 3D principles

1. **Depth means interaction.** Raised elements can be pressed. Buttons have a soft bevel and a coloured edge; they rise on hover and sink on press.
2. **Depth is layered, not heavy.** Cards use two or three soft shadows instead of one dark one. Tinted shadows echo the element's colour.
3. **Tilt rewards attention.** Feature and statistic cards tilt a few degrees toward the pointer. The landing-page chat device follows the mouse. These effects switch off on touch screens and for visitors who prefer reduced motion.
4. **Icon tiles look like objects.** Icons sit on small raised tiles with a highlight and a coloured base edge.
5. **Diagrams are isometric.** Architecture and flow diagrams use one consistent isometric grid, with layer colours matching the product.
6. **One orchestrated moment per screen.** The landing page plays a short conversation once. Elsewhere, motion is limited to meaningful state changes: message arrival, typing, listening, speaking.

## Components

| Component | Treatment |
|---|---|
| **Buttons** | Gradient primary, white and ghost secondary, dark and amber variants; pill and rounded sizes |
| **Chat bubbles** | Visitor messages in the brand gradient, assistant messages white with a light edge; small avatar for the assistant |
| **Feedback chips** | Rounded pills that turn green or red when chosen |
| **Switches** | Large, 3D toggle with a gradient track |
| **Forms** | Rounded fields with icons, a strong focus ring in the brand colour |
| **Tables** | Each row is a rounded, lifted strip that rises slightly on hover |
| **Statuses** | Colour-coded pills (active, draft, open, in progress, resolved) |
| **Charts** | Smooth area lines in brand colours, drawn natively, no chart library |
| **Voice states** | A live waveform while listening or speaking; the microphone pulses |

## Responsive behaviour

| Screen | Behaviour |
|---|---|
| Wide desktop | Side panel and chat side by side; admin sidebar fixed |
| Tablet and small laptop | Grids reduce to two columns; admin sidebar becomes a slide-over |
| Phone | Single column; chat side panel becomes a drawer; composer sits at the bottom with safe-area padding; tap targets are large |

## Accessibility

* Visible focus rings on every control.
* Buttons and chips are real buttons and links, so keyboard and screen-reader users can reach them.
* The conversation area is announced as a live log.
* Motion respects the visitor's reduced-motion preference.
* Colour is never the only signal: feedback, statuses and outcomes also carry text.
* Voice features are an addition to, never a replacement for, typing.
