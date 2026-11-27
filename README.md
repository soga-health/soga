# Soga

An SMS-driven healthcare record system: patients give and withhold consent by text message, and medical records are anchored on Hedera. Built as an MVP during the University of Zurich *Deep Dive into Blockchain* (DDiB) programme, July 2026.

**Status:** MVP on Hedera **testnet**. Not formally evaluated. Not for real patient data.

## What it does

- **Records.** Doctor reports, medical orders, prescriptions and lab tests are encrypted (AES-256-GCM) by the backend and written to Hedera Consensus Service (HCS) topics. The network sees only ciphertext and hashes.
- **Consent.** A doctor requests access to a record. The backend generates a one-time code and sends it to the patient by SMS (Twilio). The patient gives the code to the doctor, the doctor enters it, and only then does the backend decrypt and serve the record.
- **No smartphone app.** Patients interact by SMS only (for example, texting a keyword to receive their Soga ID).
- **Reminders.** Scheduled jobs send SMS reminders for appointments and medication.

## Architecture

- Backend: Payload CMS (Node.js / TypeScript) with MongoDB for off-chain data (patients, facilities, doctors, visits, OTP logs).
- Ledger: Hedera Consensus Service via `@hashgraph/sdk`. Static topics per patient (reports, orders, prescriptions) and one topic per category of lab test.
- Messaging: Twilio SMS, with a webhook for incoming messages.
- Design details: see [`soga.md`](./soga.md).

## Known limitations and open questions

These follow from the design above and have not been studied yet:

- Decryption happens on the server with a key the server holds, so access control depends on a trusted backend. What the ledger adds beyond tamper-evidence, and what survives a compromised server, is open.
- The consent code travels over SMS (neither confidential nor authenticated) and reaches the doctor through the patient. Binding a code to one doctor, one record and one time window needs analysis.
- An immutable ledger keeps ciphertext forever: a leaked key exposes the whole history, and topic metadata is public. Key management, revocation and deletion are not solved.
- The SMS flow used a Twilio number in South Africa during the programme, so it is not currently reproducible elsewhere. A simulated SMS gateway for local demos is planned.

## Running locally

See `.env.example` for the required variables (MongoDB, Payload secret, encryption key, Hedera testnet account, Twilio credentials), then:

```bash
cp .env.example .env
pnpm install && pnpm dev
```

## Credits

Backend, Hedera and SMS integrations: Mohammed Sharaf. Demonstration UI: Siddhant Malik.
