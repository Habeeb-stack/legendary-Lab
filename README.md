# legendary-Lab

An isolated, owner-controlled environment for authorized security testing. The lab exposes OWASP Juice Shop only on the host loopback interface and uses a private Docker network.

## Scope

Authorized testing is limited to the local Juice Shop container (`127.0.0.1:3000`). Do not test any system not owned or controlled by you. Read [RULES-OF-ENGAGEMENT.md](RULES-OF-ENGAGEMENT.md) before starting.

## Lab architecture

```mermaid
flowchart LR
    H[Security workstation] -->|127.0.0.1:3000| P[Loopback port]
    P --> J[Juice Shop container]
    J --- N[(Internal lab network)]
```

The Docker network is internal, and the published port is bound to loopback only. External host services and arbitrary internet targets are outside scope.

## Start the lab

Requirements:

- Docker Engine
- Docker Compose v2

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Open `http://127.0.0.1:3000`.

Stop the lab:

```bash
docker compose down
```

## Evidence

Record environment, container, network, and endpoint evidence in [SETUP-EVIDENCE.md](SETUP-EVIDENCE.md).

## Deliverables

- [Lab diagram](LAB-DIAGRAM.md)
- [Rules of engagement](RULES-OF-ENGAGEMENT.md)
- [Setup evidence](SETUP-EVIDENCE.md)
- [Docker Compose lab definition](docker-compose.yml)
