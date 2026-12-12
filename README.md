# AI Receptionist Call Scripts

Free, copy-ready call scripts for AI receptionists and AI voice agents, in **English**, **Hinglish** and **Hindi**.

Use them to write the prompt for any voice agent, to train a human receptionist, or as a starting point for your own call flows. They cover 7 industries and 3 kinds of calls.

Maintained by the team behind [VoiceForge AI](https://incfrog.ai), a platform for building AI phone agents.

## What's inside

| Call type | English | Hinglish | Hindi |
|---|---|---|---|
| AI receptionist (inbound) | [english](scripts/receptionist/english.md) | [hinglish](scripts/receptionist/hinglish.md) | [hindi](scripts/receptionist/hindi.md) |
| Appointment reminder (outbound) | [english](scripts/appointment-reminder/english.md) | [hinglish](scripts/appointment-reminder/hinglish.md) | [hindi](scripts/appointment-reminder/hindi.md) |
| Lead follow-up (outbound, to people who asked first) | [english](scripts/lead-follow-up/english.md) | [hinglish](scripts/lead-follow-up/hinglish.md) | [hindi](scripts/lead-follow-up/hindi.md) |

Plus a [system prompt template](prompts/receptionist-system-prompt.md) that turns a script into instructions for a voice agent.

Industries covered in every script: dental and medical clinics, real estate, insurance, loans and finance, home services, education and coaching, and a general version for any other business.

## How to use a script

1. Pick the call type and language.
2. Fill in the placeholders in `[square brackets]`: business name, agent name, opening hours, the team member to hand off to, and your service.
3. Keep only the questions for your industry.
4. In Hinglish and Hindi, pick the feminine or masculine verb form (`rahi/raha`) to match your agent's voice.
5. Paste the result into your voice agent's prompt, or use it as-is for a human team.

## Good practice for AI phone agents

- Ask one question at a time and confirm details back before booking.
- Always give the caller a way to reach a person.
- When the agent does not know an answer, it should offer a callback, not guess.
- For outbound calls, only call people who contacted you or agreed to be called, offer an opt-out on every call, and follow your country's calling rules.

## Want to run these on real phone calls?

[VoiceForge AI](https://incfrog.ai) lets you build an AI phone agent from a script like these, test it, and connect your own Twilio or Vobiz number. There is a free plan for testing in the browser, and pay as you go is $0.15 per minute, with Twilio or Vobiz billing you directly for numbers and carrier minutes. Agencies can run agents for their clients. See [pricing](https://incfrog.ai/pricing) or [sign up](https://incfrog.ai/sign-up).

Ready-made agents are in the [agent templates](https://incfrog.ai/templates).

## Contributing

Corrections, new industries and new languages are welcome. Open an issue or a pull request.

## License

[MIT](LICENSE). Use the scripts in your own and your clients' projects, free.
