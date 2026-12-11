# Passport Kiosk Self-Service Check Windows C# .NET, a small integration example

> Confirm a traveller at a self-service passport kiosk.

**Engine:** Recognition service, port 8092  
**Deployment:** On-premise Windows  
**Language:** C#  
**SDK repo:** [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows)

## About the use case

Kiosks need a live face match and a document read. Show the result on screen and hand off to staff on failure.

## Files

- `Program.cs`
- `FaceClient.cs`
- `KioskPassport.csproj`

## Run it

1. Start the recognition service on port 8092 and activate it.
2. Set `Reference:ImagePath` in `appsettings.json`.
3. Run `dotnet run`.

## How it works

```
Browser  ->  Backend (C#, :8000)  ->  FaceOnLive service (:8092)  ->  decision
```

The SDK does the biometric work on-premise. This project only moves data between the screen and the SDK and turns the result into a decision.

## Troubleshooting

- **`REFERENCE_IMAGE` error.** Point it at a readable reference photo before the backend starts.
- **License rejected in Docker.** The machine code changes between environments. Request the key for the code of the environment you deploy in.

## Configuration

| Setting | Default | Purpose |
|---|---|---|
| `FACE_SDK_URL` | `http://127.0.0.1:8092` | Address of the on-premise service |
| `SdkService:BaseUrl` | `http://127.0.0.1:8092` | Service address in `appsettings.json` |

Personal test project for the FaceOnLive SDK. The SDK itself is documented in [Face-Recognition-SDK-Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows).
