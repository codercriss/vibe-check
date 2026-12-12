# Real-world use

## What if the connection is bad?
Test with browser DevTools → Network → slow 3G and Offline.
- Show a loading state, then success or failure
- Set a timeout and offer retry; keep what the user typed
```js
await fetch(url, { signal: AbortSignal.timeout(10000) }); // use try/catch and check res.ok
```
A timeout doesn't mean the server did nothing. Never auto-retry a payment without an idempotency key.

## What if someone taps Pay twice?
Disable the button while sending. That is not enough on its own: the **server** must also block repeats.
- Create one key per purchase (not per tap) and send it with every retry
- Store it with a unique constraint, or use your payment provider's idempotency keys
- A repeat returns the first result and charges nothing
**Test:** double-tap on a slow network, refresh during payment, and replay the request.

## What do error and success messages say?
| ❌ | ✅ |
|---|---|
| `duplicate key violates "users_email_key"` | We couldn't create that account. Try signing in. |
| `500: undefined` | We couldn't save. Your text is still here, try again. |
| Nothing happens | Saved ✓ |

Only show success after the server confirms. Log the details privately with a request ID. Login and reset messages shouldn't reveal whether an email exists.

## What if the user is in another timezone?
- Store moments in UTC (Postgres: `timestamptz`) and send ISO 8601 with `Z`
- Show them in the user's zone with `Intl.DateTimeFormat`
- Store birthdays and due dates as plain dates. `new Date("2026-12-12")` is UTC midnight, so it shows as the 11th in New York
- For future local events, also store the zone name, such as `America/New_York`

Ghana is on UTC+0, so these bugs can hide while you test. Change the timezone in DevTools → Sensors.
