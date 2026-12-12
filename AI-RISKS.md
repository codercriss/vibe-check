# AI and sandbox risks

## What if my app sends user text to an AI?
A user, or a web page the AI reads, can say "ignore your instructions". This is **prompt injection**.
- Don't put secrets in prompts
- Treat AI output as untrusted input: no `innerHTML`, `eval` or raw SQL
- Give the AI only the tools it needs, and confirm deletes, payments and emails
- Limit requests and length so nobody runs up your bill

## What if my app runs user code (editors, live preview)?
Running code is the feature, so isolate it.
```html
<iframe sandbox="allow-scripts"></iframe>
```
Don't add `allow-same-origin` to a preview that runs user code from your domain: it can then reach your storage and remove its own sandbox. If you use `postMessage`, check `event.source` and validate the data. With live collaboration, remember one person's code may run in another's browser.

## What if my coding agent has access to everything?
Keep production keys away from it, commit before big changes, read the diff, and approve any command that deletes or deploys. Instructions hidden in a repo or web page can steer it.
