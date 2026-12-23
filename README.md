# kwant Runtipi App Store

A community app store that puts [kwant](https://kwant.si) in your [Runtipi](https://runtipi.io) dashboard: an open-source (AGPL-3.0), self-hosted team of AI bots in one Rust binary + SQLite. Spaces keep work and personal accounts apart, bots hand work to each other with an @mention, routines run on a schedule, and risky steps wait for your approval. Use local Ollama models or AI accounts you already have, with automatic failover when one hits its limit.

Maker: Oleksandr Ivanchenko (@alexsergivan). Main repo: https://github.com/alexsergivan/kwant. Contact: hello@kwant.si

## Add the store to Runtipi

1. Open your Runtipi dashboard and go to **Settings → App stores** (Runtipi 4.5 or newer).
2. Add a new store with this URL:

```
https://github.com/alexsergivan/runtipi-appstore
```

3. Open the **App store**, search for **kwant** and click **Install**.

Runtipi generates the sign-in token for you. Open the app's settings in Runtipi, copy the **Sign-in token** and paste it on kwant's sign-in screen the first time you open it. The browser then stays signed in for a year.

## What's in the box

| Item | Value |
| --- | --- |
| Image | `ghcr.io/alexsergivan/kwnt:0.12.36` (amd64 + arm64) |
| Port | 8799 |
| Data | `${APP_DATA_DIR}/data` mounted at `/data` (bots, chats, settings) |
| Runs as | uid/gid 10001 |

Issues and feedback: https://github.com/alexsergivan/kwant/issues
