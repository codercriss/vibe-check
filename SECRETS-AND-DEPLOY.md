# Secrets and deploy

## What if a key is in my frontend?
It's public. `VITE_` and `NEXT_PUBLIC_` variables your code uses can end up in the browser. Call paid APIs from your server.

## What if I pushed `.env`?
**Replace the key first.** Deleting the file leaves it in Git history. Then add `.env` to `.gitignore` and commit a `.env.example` with empty values.

## Before going live
- Use HTTPS and turn off debug mode
- Show simple errors; keep stack traces in private logs
- Never log passwords or tokens
- Set spending limits on paid services
- Back up your data and try restoring it
- Add headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, and `frame-ancestors` in your CSP

## Packages
AI can invent package names, and attackers can register them. Check the spelling, maintainer and repo before installing. Commit your lockfile and run `npm audit`.

## Automatic checks
Copy [security.yml](security.yml) into your app as `.github/workflows/security.yml`. It scans for leaked secrets and risky packages on each push and pull request. It assumes npm with a `package-lock.json`.
