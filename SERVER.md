# Server

Anyone can skip your form and call the API directly. Validate everything again on the server.

## Validate and sanitise
**Validate** means reject bad input. **Sanitise** means clean content such as rich HTML. You still escape on output.
```js
const Profile = z.object({                  // zod
  name: z.string().trim().min(1).max(80),
  age: z.coerce.number().int().min(13).max(120),
}).strict();                                // reject unknown fields
const result = Profile.safeParse(req.body);
if (!result.success) return res.status(400).json({ error: "Check your details." });
```
Don't strip characters from names: `O'Brien` is valid.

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
List your own domains. Don't reflect any origin while allowing credentials.
```js
app.use(cors({ origin: ["https://yourapp.com"], credentials: true }));
```
**Test:** `curl -i -H "Origin: https://evil.example" https://yourapp.com/api/me` should not allow that origin. CORS is a browser rule, not login protection.

## Is every endpoint rate-limited?
List every route. Be strictest on login, reset, signup, email, SMS, AI and payments.
```js
const loginLimit = rateLimit({ windowMs: 15 * 60 * 1000, limit: 10 }); // express-rate-limit
app.post("/login", loginLimit, login);
```
Serverless or multiple servers need a shared store. **Test on staging:** send repeated requests and expect status `429`.
