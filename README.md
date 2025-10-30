# TryHackMe: How Websites Work — 2025 Newcomer Cheat Sheet (EchoLynx)

A fast, practical companion for the **How Websites Work** room (Pre‑Security → Web Fundamentals). Exact Q&A, hands‑on steps, and plain‑English explanations — updated for **2025**.

---

## TL;DR — What you’ll do
- **Task 1:** Front end (client) vs. back end (server).
- **Task 2:** HTML building blocks; fix a broken image; add a new image.
- **Task 3:** Add JavaScript inline and via a button click.
- **Task 4:** Spot sensitive data exposure in page source.
- **Task 5:** Demonstrate HTML injection (reflective) in a safe lab.

---

## Room Q&A (exact answers)
### Task 1 — How websites work
- **What term best describes a component of a web app rendered by your browser?** → **Front End**

### Task 2 — HTML
- **Broken image fix reveals hidden text:** → **HTMLHERO**
- **Dog image text (img/dog-1.png):** → **DOGHTML**

### Task 3 — JavaScript
- **Change demo element to “Hack the Planet” (run code):** → **JSISFUN**
- **Add the button and click it:** → **No answer needed**

### Task 4 — Sensitive Data Exposure
- **Password hidden in source:** → **testpasswd**

### Task 5 — HTML Injection
- **Inject a malicious link to http://hacker.com:** → **HTML_INJ3CTI0N**

---

## Step‑by‑step walkthrough
### Task 1 — Front end vs. back end
- **Front end / client side:** runs in the **browser**, renders what the user sees, reacts to input.
- **Back end / server side:** runs on the **server**, receives requests, performs logic, returns responses.
- Flow (simplified): **Browser → Internet → Server → Internet → Browser**.

### Task 2 — HTML quick primer
- **Structure:**
  ```html
  <!DOCTYPE html>
  <html>
    <head>
      <title>Page Title</title>
    </head>
    <body>
      <h1>Heading</h1>
      <p>Paragraph</p>
    </body>
  </html>
  ```
- **Elements (tags):** `<h1>, <p>, <img>, <a>, <button>, <ul>/<li>`, etc.
- **Attributes:** extra details on a tag, e.g. `src`, `href`, `id`, `class`.
- **Hands‑on:**
  - Fix the **broken image** by adding the correct **file extension** in its `src`.
  - Insert a new dog image: `img/dog-1.png` using `<img src="img/dog-1.png" alt="Dog" />`.
  - Answers revealed: **HTMLHERO**, **DOGHTML**.

### Task 3 — JavaScript basics
- **Inline script** to modify content:
  ```html
  <script>
    document.getElementById('demo').innerHTML = 'Hack the Planet';
  </script>
  ```
- **Button with onclick handler:**
  ```html
  <button onclick="document.getElementById('demo').innerHTML='Button clicked'">
    Click me
  </button>
  ```
- Notes:
  - Keep JavaScript **inside** `<script>` tags or in an **external** file via `<script src="...">`.
  - UI elements (like `<button>`) should be **outside** `<script>`.

### Task 4 — Sensitive data exposure
- Open **Developer Tools** → **Elements / Sources** to view HTML/JS.
- Look for comments, test creds, hidden links.
- In this lab, the source reveals: **`testpasswd`**.
- **Real‑world habit:** Always review page source and static assets.

### Task 5 — HTML injection (reflective)
- If user input is echoed without sanitization, HTML can render.
- Example payload to create a link:
  ```html
  <a href="http://hacker.com">click me</a>
  ```
- In the lab, submitting that input renders a clickable link → answer: **HTML_INJ3CTI0N**.

> ⚠️ **Safety & ethics:** Only test injection in **authorized** labs or with explicit permission. In production, this class of issue commonly leads to **XSS**.

---

## Mini‑glossary (2025)
- **HTML/CSS/JS:** structure / style / interactivity for the web.
- **DOM:** Document Object Model — the browser’s in‑memory tree of elements; JS manipulates this.
- **Attribute:** extra info on a tag (`src`, `href`, `id`, `class`, `alt`).
- **Sanitization / Encoding:** removing or safely encoding untrusted input before rendering.
- **XSS:** Cross‑Site Scripting — executing attacker‑controlled JS in a victim’s browser.

---

## 2025 notes & good practice
- Always use **`alt`** on images (accessibility, SEO).
- Keep scripts **deferred** (`<script defer>`) or placed before `</body>` to avoid blocking.
- **Separate concerns:** HTML for structure, CSS for style, JS for behavior.
- Prevent client‑side injection with **input validation**, **output encoding**, and consider **CSP** (Content Security Policy).
