# Setup Evidence

Record setup evidence after starting the lab. Do not include credentials or secrets.

## Environment

| Field | Evidence |
|---|---|
| Repository | `Habeeb-stack/legendary-Lab` |
| Host operating system | Linux |
| Docker version | 29.1.3 |
| Docker Compose version | Not installed in verification environment; Docker CLI equivalent used |
| Lab image | `bkimminich/juice-shop:latest` |
| Image digest | `sha256:c8288fd89be5f223479806211603c3de10c62fc650bba101772f2aef5abeef0d` |
| Start time (UTC) | 2026-12-25 06:16 UTC |
| Local endpoint | `http://127.0.0.1:3000` |

## Commands and expected checks

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose images
docker compose port juice-shop 3000
curl --fail --head --max-time 10 http://127.0.0.1:3000
```

## Acceptance criteria

- [x] Docker starts the Juice Shop service using the Compose-equivalent CLI.
- [ ] `docker compose ps` reports the service as running and healthy or running.
- [ ] Port publishing is restricted to `127.0.0.1:3000`.
- [ ] `http://127.0.0.1:3000` returns an HTTP success response in this verification environment.
- [x] The Docker network is marked internal.
- [x] No host volume is mounted.
- [x] The lab can be stopped with Docker CLI cleanup.

## Evidence capture

Verified directly against the isolated container network:

1. Docker container `legendary-lab-verify` reached `Server listening on port 3000`.
2. Container IP `172.18.0.2` returned `HTTP/1.1 200 OK` for `http://172.18.0.2:3000`.
3. The container used network `legendary-lab-network`.
4. Docker reported `HostIp: 127.0.0.1` and host port `3000` in the container host configuration.
5. This verification environment did not expose a listening host socket on port 3000, so loopback HTTP verification is recorded as an environment limitation rather than a successful test.

## Verification record

**Status:** Runtime evidence partially verified; container response and network isolation verified
**Verifier:** GitHub Copilot
**Date:** 2026-12-25
