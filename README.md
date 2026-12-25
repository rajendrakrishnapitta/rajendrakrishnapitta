# Rajendra Krishna Pitta

I’m a Technical Engagement Manager at SAP with a background in SAP Basis, cloud operations, and disaster recovery for SAP S/4HANA on AWS. 

## Enterprise architecture interests

Two questions guide my exploration of generative AI in SAP business processes.

- Which decisions should an AI agent make, and which should require human approval?
- How should a business process continue when an AI service is unavailable?

## Featured projects

### [SAP HA Checks for AWS](https://github.com/rajendrakrishnapitta/sap-ha-checks-aws)

This Python tool checks high availability for SAP S/4HANA on Linux. It compares HANA System Replication roles with Pacemaker’s view, checks ASCS and ERS placement, and verifies that healthy SAP application servers span at least two AWS Availability Zones.

It uses AWS Systems Manager to collect host data and produces HTML and JSON reports. An offline demo lets you explore a role swap, a replication problem, or missing monitoring data without connecting to AWS.

### [Mukti](https://github.com/rajendrakrishnapitta/mukti)

Mukti is a web app for exploring philosophy through guided reading, reflection, and AI conversations.

- **[AI dialogue](https://github.com/rajendrakrishnapitta/mukti/blob/main/api/chat.js)** — I updated the chat API to try another configured provider when a model is unavailable. The switch happens only before the response starts streaming.
- **[Guided reading](https://github.com/rajendrakrishnapitta/mukti/blob/main/src/views/JourneyView.tsx)** — I built a React and TypeScript view that saves reading progress and reflection notes in the browser so readers can pick up where they left off.
- **[Continuous integration](https://github.com/rajendrakrishnapitta/mukti/blob/main/.github/workflows/ci.yml)** — I added a GitHub Actions workflow that builds the app and checks that the philosopher profiles match the catalog on every push and pull request.

### [BTP Incident Lens](https://github.com/rajendrakrishnapitta/btp-incident-lens)

This Node.js prototype helps SAP BTP operations teams investigate failed requests. It checks redacted logs against 22 error patterns, suggests what to verify next, and links each finding to an SAP reference.

The offline demo includes five sample incidents. One shows how to distinguish a Cloud Connector access restriction from a CSRF validation failure when both return HTTP 403.
