# Personal Rules of Engagement

**Owner:** Mohamed Ahmed Mohamed (`Habeeb-stack`)
**Authorization date:** 2026-12-25
**Review date:** Before each testing session

## Authorization

I authorize security testing only against the OWASP Juice Shop instance defined in this repository and exposed at `127.0.0.1:3000`. This document does not authorize testing of GitHub, Docker Hub, the host operating system, neighboring systems, or any third-party service.

## In-scope activities

- Functional and manual security testing against the local Juice Shop instance
- Benign test payloads that do not persist outside the lab
- Passive observation and local logging
- Reproducible, non-destructive configuration and application testing
- Testing with the lab stopped and restarted between major scenarios

## Out-of-scope activities

- Any target not owned or controlled by the tester
- Internet-facing hosts, cloud accounts, shared networks, or third-party APIs
- Host operating system, Docker daemon, or hypervisor exploitation
- Credential theft, phishing, social engineering, or persistence
- Destructive actions, denial of service, bulk data extraction, or malicious payloads
- Use of collected credentials or personal data outside the lab
- Bypassing this document or Docker isolation to reach external systems

## Safety controls

- Bind Juice Shop to loopback only.
- Use an internal Docker network.
- Do not mount host directories.
- Do not expose the lab through a tunnel or reverse proxy.
- Stop immediately on unexpected host, network, or service behavior.
- Remove test containers and data with `docker compose down`.
- Do not record credentials or secrets in source control.

## Stop conditions

Stop and reassess when a test:

- Contacts anything beyond `127.0.0.1:3000`
- Impacts host availability or unrelated containers
- Produces unexpected credentials or private data
- Causes persistent changes outside the lab
- Falls outside the activities listed above

## Attestation

I have read this rules-of-engagement document and agree to operate only within the stated scope.

**Name:** Mohamed Ahmed Mohamed
**GitHub account:** `Habeeb-stack`
**Date:** 2026-12-25
**Method:** Repository attestation and verified Git commit
