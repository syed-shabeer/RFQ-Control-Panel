# RFQ-Control-Panel

Public availability switch for the internal *RFQ Comparison Tool*. This repository holds **one signed JSON file** and
nothing else: no application code, documents, credentials or private keys.

| File | Purpose |
|---|---|
| `rfq-control.json` | Signed control file read by the application (`enabled`, `revision`, validity window). |

## How it works

1. The application downloads `rfq-control.json` at start-up and about every 60 seconds.
2. It verifies an **Ed25519 signature** with a public key built into the application. A file that is edited by hand,
   copied from elsewhere or signed with another key is rejected.
3. `enabled: true` allows normal use. `enabled: false` shows an "unavailable" screen and stops protected work.
   Saved projects are never deleted.
4. If the file cannot be verified (offline, invalid, expired) the application fails closed after a short signed
   offline window (default 4 h) and says it could not verify availability. That is not an OFF command.

Expected delay after a change: normally **under 2 minutes** (CDN cache of at most ~1 minute plus the 60 s poll),
longer on slow or restricted networks. Computers that are switched off or offline pick it up on their next check.

## Operating it (administrator)

Do not edit the JSON by hand - an unsigned edit can only block the application, never enable it. From the project folder:

```
python tools/set_rfq_status.py off      # disable all installations
python tools/set_rfq_status.py on       # enable again
python tools/set_rfq_status.py renew    # extend validity (the file expires after 60 days by default)
python tools/set_rfq_status.py status
```

The script increments `revision`, signs with the private key kept on the administrator's PC, verifies the result with
the application's own code, commits and pushes. The private key never enters this repository.

## Limits

This is a best-effort control: a modified copy of the application, or one that is blocked from reaching GitHub, cannot be
forced off by a public file. Access to the AI models is additionally protected by each user's own company sign-in and
permissions.