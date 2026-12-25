# Lab Diagram

## Logical topology

```mermaid
flowchart TB
    subgraph Host["Authorized workstation / Docker host"]
        Browser["Browser / security tools"]
        Loopback["127.0.0.1:3000"]
        Docker["Docker Engine"]

        Browser --> Loopback
        Loopback --> Docker

        subgraph LabNet["Internal Docker network"]
            Juice["OWASP Juice Shop<br/>bkimminich/juice-shop:latest"]
        end

        Docker --> Juice
    end

    Internet["Internet / unrelated systems"]
    Juice -. "No external route" .-> Internet
```

## Boundaries

| Boundary | Allowed target | Enforcement |
|---|---|---|
| Host application boundary | `127.0.0.1:3000` | Docker Compose loopback-only port binding |
| Container network | Juice Shop container | Internal Docker network |
| Internet and third-party systems | None | No route from the internal network |
| Host filesystem | None | No host volume mounts |

## Operating state

1. Start with `docker compose up -d`.
2. Test only the loopback endpoint.
3. Capture evidence.
4. Stop and remove the lab with `docker compose down`.
