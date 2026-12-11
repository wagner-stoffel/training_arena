# Training Arena

**Interactive games for instructor-led corporate training.**

Training Arena is a self-contained, browser-based MVP designed to demonstrate how game mechanics can support participation, discussion and knowledge reinforcement in face-to-face training. The application is available in Brazilian Portuguese.

## Demonstration

Download [index.html](index.html) using GitHub's download control, or clone this repository and open the file in a modern browser. No installation, account, server, internet connection or external dependencies are required.

## Four game mechanics

| Activity | Mechanics | Learning objective |
| --- | --- | --- |
| Quiz Arena | Five questions, four options, 30-second countdown, automatic scoring and session ranking | Reinforce knowledge through competition and feedback |
| Decision Challenge | Three workplace scenarios with immediate consequences and recommended decisions | Discuss judgement, communication and prioritisation |
| Memory Match | Six concept–definition pairs, shuffled cards, time, attempts and score | Reinforce terminology and associations |
| O Pedido que Sumiu (The Missing Order) | Inspect three of six documents, select two pieces of evidence, diagnose the issue and propose an intervention | Practise collaborative investigation and process analysis |

## Technical design

- Single HTML5 file with embedded CSS and vanilla JavaScript.
- Responsive interface with light and dark themes.
- Full-screen mode where supported by the browser, optional generated audio and volume controls.
- Participant or team identification, progress indicators, scoring and activity results.
- Local, sequential team play; quiz ranking is held in memory for the current page session.
- Content and visual identity can be customised through configuration arrays, the brand object and CSS variables in `index.html`.

## Scope

This is a commercial proof of concept, not a production learning management system. It does not provide networked multiplayer, authentication, persistent reporting, administrative authoring or LMS integration. Learning outcomes have not been measured in a controlled evaluation.

## Portfolio

[Project portfolio](https://github.com/wagner-stoffel/portfolio)

Developed by Wagner Stoffel.
