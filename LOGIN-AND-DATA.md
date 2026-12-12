# Login and data

**Test with two accounts, A and B.** Sign in as A and try to reach B's things.

## What if I change `/orders/12` to `/orders/13`?
```js
// ❌ anyone logged in can read any order
db.orders.findById(req.params.id);
// ✅ must also belong to this user
db.orders.findOne({ id: req.params.id, userId: req.user.id });
```
Check view, edit **and** delete.

## What if someone adds `"role": "admin"` to the request?
```js
db.users.update(id, req.body);                 // ❌ accepts every field
db.users.update(id, { name: req.body.name });  // ✅ only what you allow
```

## What if I use Supabase or Firebase?
Your frontend talks to the database directly. Turn on Row Level Security (Supabase) or write security rules (Firebase), then test with account B. A Supabase `service_role` key must never reach the browser.

## What if someone guesses passwords?
Rate-limit login and reset. Use an auth provider, or hash with Argon2id or bcrypt. Reset links should expire and work once.

## What if someone steals a session?
Cookies: `HttpOnly`, `Secure`, `SameSite`. With JWTs, **verify** the signature; decoding is not checking. Logout and password changes should end sessions.

## What if another website submits my form for a logged-in user?
This is CSRF. Use your framework's CSRF protection, and never change data with a GET request.
