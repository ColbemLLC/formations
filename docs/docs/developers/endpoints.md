---
sidebar_position: 1
---

# Endpoints

The local development configuration connects the web client and backend directly:

| Service | Local URL |
| --- | --- |
| Web client | `http://localhost:5173` |
| API | `http://localhost:14702` |
| Events | `ws://localhost:14703` |
| Files | `http://localhost:14704` |
| Proxy | `http://localhost:14705` |
| GIF proxy | `http://localhost:14706` |
| Voice | `ws://localhost:7880` |

These are development addresses. For a deployed instance, configure the service
URLs in `Revolt.toml` to match that instance.
