# Clinical Encounter Copilot — GitHub MVP

A front-end prototype for an ambient clinical interview/documentation workflow.

## Features
- Responsive dark/light UI
- Simulated interview capture and transcript analysis
- Structured finding extraction
- Evidence-source panel for CDC, Joint Commission, HRS, AHA/ACC and licensed MCG workflows
- Editable clinical note draft
- Image attachment previews
- Follow-up task tracker
- No backend and no PHI persistence

## Run
Open `index.html`, or publish the repository with GitHub Pages.

## Important
This is a demonstration prototype, not a medical device or production clinical decision-support system. It does not provide autonomous diagnosis or treatment. Any real deployment handling PHI needs appropriate privacy/security architecture, authentication, audit logging, BAAs where applicable, organizational review, and validated/licensed clinical content. MCG content is proprietary and is not included in this repository.

## Suggested production roadmap
1. Secure backend + authentication + audit trail
2. HIPAA-appropriate speech-to-text architecture
3. Structured clinical extraction with provenance
4. Versioned evidence retrieval from authorized sources
5. FHIR integration
6. Clinician verification/sign-off workflow
7. Organization-specific documentation templates and governance
