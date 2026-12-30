# Canyon Clutch

Drive a three-speed rally car through the red canyon. Slow for switchbacks and build enough speed to cross the broken bridge.

[Open Canyon Clutch](https://winterlabs.srv1165436.hstgr.cloud/canyon-clutch/) · [Watch the 18-second film](https://winterlabs.srv1165436.hstgr.cloud/canyon-clutch/watch.html) · [Read the project notes](projects/canyon-clutch/README.md)

[![Canyon Clutch film poster](projects/canyon-clutch/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/canyon-clutch/watch.html)

Built for [Kart for a Cause](https://itch.io/jam/kart-for-a-cause). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/canyon-clutch/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/canyon-clutch/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py canyon-clutch
```

To test the hosted app and film playback, run `python test/flows.py canyon-clutch --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/canyon-clutch/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/projects/canyon-clutch/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/b629026505c9d953a981ae38e6973d7a48311fbb/motion/canyon-clutch) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/canyon-clutch.mp4). The film’s SHA-256 digest is `2e602c488cf92a49cf12d552e8515b207f94a7eb9b498860b8a5bd97e86315ec`.
