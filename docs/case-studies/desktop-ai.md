# Desktop AI workspace — Native application engineering

**Rust · Tauri 2 · Next.js · SQLite**

A private Windows AI workspace project. This case study omits internal branding, employee data, credentials and proprietary source.

## Architecture

```mermaid
flowchart LR
 A[Desktop UI] --> B[Native IPC]
 B --> C[Rust provider orchestration]
 C --> D[Configured model provider]
 B --> E[Bounded document workflow]
 B --> F[(Protected local history)]
 C --> G[OS credential store]
```

## Engineering decisions

- Keep provider credentials on the native side rather than expose them to frontend JavaScript.
- Support streaming, cancellation and partial-response recovery.
- Store local conversation history with operating-system-backed protection.
- Restrict document analysis to supported inputs and require explicit approval of the output destination.
- Separate editable dictation from live voice interaction and require consent for cloud use.

## Verification and scope

The private project documents synthetic-provider browser checks and historical live text and cancellation acceptance. Native visual acceptance, current live-provider compatibility and microphone/speaker acceptance are separate gates. The installer is unsigned. No fresh test run, security audit or production-readiness certification is claimed.
