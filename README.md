# Docker

## Goal

Explain why Docker is used in Athena.

---

## Why We Need It

Docker allows Athena's services to remain isolated and reproducible.

---

## Theory

Explain:

- Images
- Containers
- Volumes
- Networks

---

## Installation

```bash
sudo dnf install docker
```

---

## Verification

```bash
docker version
```

Expected output:

...

---

## Troubleshooting

### Problem

Docker daemon not running

### Solution

```bash
sudo systemctl start docker
```

---

## Summary

- Docker packages applications.
- Containers isolate services.
- Volumes store persistent data.

---

## References

- https://docs.docker.com