# Inputs and XSS

XSS means someone's input runs as code in another person's browser.

## What if a name is shown on the page?
```js
el.innerHTML = "Hi " + name;    // ❌ read as HTML
el.textContent = "Hi " + name;  // ✅ read as text
```
`<script>` added through `innerHTML` won't run, but `<img onerror>` will.

## What if the name goes inside a `<script>` tag?
```html
<script>const name = "{{name}}";</script>  <!-- ❌ a quote or </script> breaks out -->

<div id="u" data-name="{{name}}"></div>    <!-- ✅ with template escaping on -->
<script>const name = document.getElementById("u").dataset.name;</script>
```
If you must embed JSON in a script, escape `<`:
```js
const safe = JSON.stringify(data).replace(/</g, "\\u003c");
```

## What if I use React, Vue or Svelte?
Normal `{name}` / `{{ name }}` output is escaped. Check `dangerouslySetInnerHTML`, `v-html` and `{@html}`. If users may write rich text, clean it with a maintained sanitiser such as DOMPurify.

## What if a user gives me a link?
`javascript:alert(1)` can be a "website". Allow only web links:
```js
const ok = ["http:", "https:"].includes(new URL(value).protocol); // wrap in try/catch
```

## What if the value comes from the URL?
Test `?name=<img src=x onerror=alert(1)>`. Treat URL, `localStorage`, `postMessage` and API data as untrusted too.
