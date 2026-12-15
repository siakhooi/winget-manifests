# FiboPlanner 0.8.0 moderation checklist

## Completed in the manifest

- [x] Describe FiboPlanner as a single-binary planning-poker web server, not a CLI client.
- [x] Add `PrivacyUrl` pointing to the hosted privacy page in the 0.8.0 default-locale manifest.

## Remaining before moderation approval

- [ ] Update and publish a stable, product-applicable privacy policy. Disclose the data collected (including display names and room content), purposes, browser and server-side persistence, transmission and sharing with room participants, retention and deletion, service providers/processors, and user notice and consent.
- [ ] Distinguish the self-hosted server from the public hosted demo. Confirm actual data flows, processors, retention, and deletion behavior for each; don't claim practices that aren't implemented.
- [ ] Publish terms of service and/or content guidelines covering user-submitted display names and topics.
- [ ] Provide a working in-product way to report inappropriate user content, such as a report control or a link to a private reporting channel. Document how reports are reviewed and how violating content can be removed or disabled, including when Microsoft requests removal.
- [ ] Once the corrected privacy policy is live, verify that the manifest's `PrivacyUrl` still points to its exact, stable URL; update the manifest if the URL changes.
