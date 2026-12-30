<img src="assets/header.svg" width="100%" alt="Juan Pablo Reyes, software developer">

I build web and mobile applications in Tunja, Colombia. I trained in Software Analysis and Development (ADSO) at SENA, and I'm working towards AI engineering.

## Projects

### Crisis Core

A medical simulator that runs in the browser. A patient is having a heart attack, evacuation is 4:28 away, and the player has to keep him alive with quick actions and typed orders.

<a href="https://juanreyes20.github.io/crisis-core/"><img src="assets/crisis-core.png" width="100%" alt="Crisis Core during a cardiac arrest: the mission log, the action buttons and the patient's vital signs."></a>

#### One game, second by second

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/game-dark.svg">
  <img src="assets/game-light.svg" width="100%" alt="Pulse and blood pressure during one game. The heart stops at 1:10. With CPR and a shock the patient recovers and is evacuated at 4:28. With no orders he dies at 1:43.">
</picture>

This chart comes from running the game's own engine twice: once with the right orders, and once with none.

- **Patient engine:** the rules live in pure functions, separate from the interface. The same orders at the same time always give the same result.
- **Typed orders:** the game tells an order from a question, so asking about penicillin doesn't administer it.
- **Delivery:** GitHub Actions runs 22 tests and publishes the game after every change.

<img src="assets/crisis-core-report.png" width="100%" alt="Crisis Core on a phone, and the final report of a game: the patient survived, rank A, 100 out of 100 points.">

React, TypeScript, Vite and Tailwind CSS. The game is in Spanish and also works on phones.

**[Play Crisis Core](https://juanreyes20.github.io/crisis-core/)** &nbsp; [View the code](https://github.com/JuanReyes20/crisis-core)

### Crono-Logic

The analysis and design of an AI assistant for tasks, calendar and reminders, by voice or text. A pilot project by a team of four at SENA.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/crono-logic-dark.svg">
  <img src="assets/crono-logic-light.svg" width="100%" alt="Component design of Crono-Logic: a mobile app, an AI engine, a backend, external services and a database.">
</picture>

This is a summary of the team's component diagram. The repository holds the [requirements](https://github.com/JuanReyes20/Crono-Logic-Innovate-AI-Assistant/blob/main/Documentacion/Informe-Proyecto/Requisitos-Funcionales-No-Funcionales.md), the [use cases and user stories](https://github.com/JuanReyes20/Crono-Logic-Innovate-AI-Assistant/blob/main/Documentacion/Informe-Proyecto/Casos-de-Uso-e-Historias-de-Usuario.md), and the class, component and deployment diagrams, all in Spanish.

[View the documentation](https://github.com/JuanReyes20/Crono-Logic-Innovate-AI-Assistant)

## Technologies

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="100%" alt="React, Next.js, TypeScript, Flutter and Supabase">
</picture>

## En español

Desarrollo aplicaciones web y móviles en Tunja, Colombia. Me formé en Análisis y Desarrollo de Software (ADSO) en el SENA y me estoy preparando en ingeniería de IA.