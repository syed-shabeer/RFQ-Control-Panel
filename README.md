# RFQ-Control-Panel

Availability switch for the internal *RFQ Comparison Tool*. This repository holds **one tiny JSON file** and nothing else:
no application code, documents or credentials.

`rfq-control.json` must contain exactly:

```json
{
  "enabled": true
}
```

## How to switch the application ON or OFF

1. Open this repository on GitHub (any computer or phone).
2. Open `rfq-control.json` and click **Edit** (pencil icon).
3. Change only `true` to `false` (OFF) or `false` to `true` (ON). Keep the quotes and braces as they are.
4. Click **Commit changes**.

Running copies check the file at start-up and about every minute, so a change normally takes effect within 1-2 minutes
(GitHub's cache can add a short delay). OFF shows "RFQ Comparison Tool is temporarily unavailable. Please contact the
application administrator." Saved projects are never deleted.

## Behaviour to know

* The value must be the JSON boolean `true` or `false`. `"true"` (with quotes), `1`, a missing key or a broken file is **not**
  treated as OFF: the application shows "Unable to verify application availability" and blocks new protected work until
  a valid file can be read again. The same happens when GitHub cannot be reached.
* The file is **not signed**. This is a convenience switch for an internal prototype, not secure licensing: a modified copy
  of the application, or a manipulated network response, can bypass it. Access to the AI models is separately protected by
  each user's own company sign-in and permissions.
