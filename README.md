# Windows Python project: Coworking Badge Face Login with the FaceOnLive SDK

> Open coworking doors and desks with a face check instead of a badge.

**Engine:** Liveness service, port 8093  
**Deployment:** On-premise Windows  
**Language:** Python  
**SDK repo:** [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows)

## About the use case

Members enrol once. Guests can get a temporary profile that expires with the booking.

## Files

- `main.py`
- `sdk_client.py`
- `requirements.txt`

## Run it

1. Run `pip install -r requirements.txt`.
2. Start the liveness service on port 8093 and activate it.
3. Run `uvicorn main:app --port 8000`.

## How it works

```
Browser  ->  Backend (Python, :8000)  ->  FaceOnLive service (:8093)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **Error -19, image not suitable.** Send a clear, decodable JPEG with one face.
- **No authentication on the service.** Keep it on 127.0.0.1 or behind a gateway before exposing it.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8093` | Address of the on-premise service |

Released as-is for learning and integration testing. Version history for the engine lives in [Face-Liveness-Detection-SDK-Windows](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows).
