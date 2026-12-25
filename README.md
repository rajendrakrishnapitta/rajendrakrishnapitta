# Rajendra Krishna Pitta

I’m a Technical Engagement Manager at SAP with a background in SAP Basis, cloud operations, and disaster recovery for SAP S/4HANA on AWS. I recently earned the **SAP Certified – Generative AI Developer** credential.

## Enterprise architecture interests

Two questions guide my exploration of generative AI in SAP business processes.

- Which decisions should an AI agent make, and which should require human approval?
- How should a business process continue when an AI service is unavailable?

## Featured project · [Mukti](https://github.com/rajendrakrishnapitta/mukti)

Mukti is a web app for exploring philosophy through guided reading, reflection, and AI conversations.

- **[AI dialogue](https://github.com/rajendrakrishnapitta/mukti/blob/main/api/chat.js)** — I updated the chat API to try another configured provider when a model is unavailable. The switch happens only before the response starts streaming.
- **[Guided reading](https://github.com/rajendrakrishnapitta/mukti/blob/main/src/views/JourneyView.tsx)** — I built a React and TypeScript view that saves reading progress and reflection notes in the browser so readers can pick up where they left off.
- **[Continuous integration](https://github.com/rajendrakrishnapitta/mukti/blob/main/.github/workflows/ci.yml)** — I added a GitHub Actions workflow that builds the app and checks that the philosopher profiles match the catalog on every push and pull request.
