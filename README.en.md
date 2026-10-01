<picture>
  <source media="(max-width: 600px)" srcset="./assets/cover-mobile.svg">
  <img src="./assets/cover.svg" alt="Phishing Awareness Simulator — NexysT. Security awareness." width="100%">
</picture>



# Phishing Awareness Simulator

A cybersecurity training concept that uses fictional messages to practise identifying phishing and social engineering warning signs. The proposed learning path connects scenario observation, the participant's decision and educational feedback.

**NexysT · Security awareness · Controlled simulation · Documentation and visual demonstration**

[Português](./README.md) · [Demonstration](#demonstration) · [Concept](#training-concept) · [Scope](#scope-and-technologies)

## Demonstration

<p align="center">
  <img src="./demo.gif" alt="Visual demonstration of the Phishing Awareness Simulator concept" width="100%">
</p>

The GIF presents the documented visual concept. This repository contains documentation and graphics; it does not include an executable version of the application, an installation command or an interactive environment available to try.

## Training concept

The project was documented for an organisational context, with visual references to familiar communication environments. Its aim is to train attention to senders, context, unexpected requests and link destinations through a four-step learning path:

1. **Recognise:** observe a fictional message in a familiar interface.
2. **Question:** evaluate the sender, urgency, requests and link destinations.
3. **Decide:** record an assessment of the proposed scenario.
4. **Learn:** understand the warning signs behind the answer and the applicable precautions.

### Planned contexts

| Simulated environment | Exercise focus |
| :--- | :--- |
| Email with an interface inspired by Outlook | Sender, subject, attachments and destination pages. |
| Messages with an interface inspired by Teams | Trust between colleagues, professional context and unexpected requests. |
| Messages with an interface inspired by WhatsApp | Unknown numbers, urgency and requests sent through messages. |

These are contexts described in the project documentation. The repository does not contain third-party interfaces or an executable version of each scenario.

### Documented functional organisation

| Area | Documented concept |
| :--- | :--- |
| Rooms | Training in groups or campaigns with participant approval. |
| Cases | A question bank organised by topic and difficulty. |
| Reinforcement | Reassessing a scenario after feedback. |
| Statistics | Results summarised by person, question and room. |
| Administration | Content and access management planned in the original documentation. |

The original specification organises the difficulty groups into **5, 6 and 7 cases**, respectively. These values describe the intended organisation and may evolve with the project.

## Scope and technologies

~~~text
Phishing-Awareness-Simulator/
├── README.md        Presentation and documentation
├── README.en.md     English documentation
├── demo.gif         Visual demonstration
└── assets/
    ├── cover.svg    Project cover
    └── flow.svg     Learning path
~~~

**Frontend, backend, database, deployment scripts and an interactive demonstration environment are not included.** The available materials document the concept; they do not allow the application implementation to be verified.

Previous documentation identifies **Next.js, React, TypeScript, Tailwind CSS and Supabase** as planned technologies. Without source code, dependencies, versions, configuration and deployment status cannot be confirmed from this repository.

### Privacy and responsible use

An awareness implementation should use fictional cases, define clear rules for participation data and avoid collecting real passwords or codes during training. These materials explain an educational scenario and do not represent official services of the platforms mentioned.

### Documented next steps

- Document a complete training path with fictional cases.
- Add explained screenshots and context for each demonstration.
- Prepare publishable code if authorisation is available and sensitive organisational information can be removed.
- Define accessibility and privacy criteria for a distributable implementation.

[NexysT](https://github.com/NexysT)
