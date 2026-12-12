# Server

Anyone can skip your form and call the API directly. Validate everything again on the server.

## Database queries
```js
db.query(`SELECT * FROM users WHERE name = '${name}'`);  // ❌
db.query("SELECT * FROM users WHERE name = $1", [name]); // ✅ style varies by library
```

## What if a filename is `../../.env`?
```js
const file = path.resolve(UPLOADS, name);
if (!file.startsWith(path.resolve(UPLOADS) + path.sep)) throw new Error("Bad path");
```

## Uploads
Limit size and type on the server, rename files, store them away from your code, and never execute them. SVG files can carry scripts.

## What if my server fetches a URL the user gives it?
They may point it at internal services (SSRF). Allow only known hosts where possible, block private addresses, and check redirects too.

## What if `?next=` sends people to another site?
`//evil.example` starts with `/` but leaves your site.
```js
const url = new URL(next, APP_ORIGIN);
const dest = url.origin === APP_ORIGIN ? url.href : APP_ORIGIN;
```

## Payments
Calculate prices on the server. Verify webhook signatures. Make sure a repeated webhook or double click can't charge or deliver twice.

## CORS
Don't reflect any origin while allowing credentials. List your own domains.
