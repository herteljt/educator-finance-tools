# Educator Finance Tools — Project Instructions

## What This Project Is

A collection of free, browser-based tools to help K–12 teachers understand their salary, benefits, and financial options. Built by Josh Hertel as part of the Personal Finance for Educators project at https://www.personalfinanceforeducators.com

Tools live in the GitHub repo: https://github.com/herteljt/educator-finance-tools
Deployed at: https://tools.personalfinanceforeducators.com

## When Asked to Build a Tool

Build a single self-contained HTML file. No frameworks, no build steps, no dependencies except Google Fonts and (if the tool needs AI) the Google Gen AI SDK loaded via `https://esm.run/@google/genai`. The file must work when opened from a local HTTP server or GitHub Pages.

Name the file `tool-[short-name].html` (e.g. `tool-salary-calculator.html`).

---

## Required Meta Tags

Every tool must include these four meta tags in `<head>`. A GitHub Action reads them to update `tools.json`, which the homepage displays.

```html
<meta name="tool-name" content="Tool Name Here">
<meta name="tool-description" content="One sentence description for the homepage card.">
<meta name="tool-icon" content="📄">
<meta name="tool-tags" content="tag1, tag2, tag3">
```

---

## Required Header Structure

Every tool uses this exact header. Replace Tool Name and version as appropriate.

```html
<header>
  <div class="header-left">
    <h1>Tool Name</h1>
    <div class="subtitle">Educator Finance Tools · v1.0</div>
  </div>
  <div class="header-right">
    <a class="back-link" href="index.html">← All Tools</a>
  </div>
</header>
```

If the tool has a document/file status indicator, add `<div id="doc-status">No document loaded</div>` inside `.header-right` before the back link.

---

## Privacy and Disclaimer

- Privacy wording must state exactly what is sent off the device and to whom. Never say a tool runs entirely in the browser if anything is sent elsewhere.
- Every tool includes this line at the bottom of the page: "This tool is for educational purposes only. It is not financial advice."

---

## Design System

### Fonts
```html
<link href="https://fonts.googleapis.com/css2?family=Lora:ital,wght@0,400;0,600;1,400&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
```
- Body text: `'Lora', Georgia, serif`
- Monospace labels, badges, inputs: `'DM Mono', monospace`

### CSS Variables
```css
:root {
  --ink:          #1c1c2e;
  --paper:        #f4f0e8;
  --cream:        #ece7da;
  --white:        #ffffff;
  --accent:       #8b1a1a;
  --accent-light: #f0dede;
  --muted:        #7a7262;
  --border:       #d4cebe;
  --green:        #2d5a3d;
  --green-light:  #d8ece1;
}
```

### Layout
```css
body { font-family: 'Lora', Georgia, serif; background: var(--paper); color: var(--ink); min-height: 100vh; display: flex; flex-direction: column; }
main { flex: 1; display: flex; flex-direction: column; max-width: 820px; width: 100%; margin: 0 auto; padding: 28px 24px 60px; gap: 20px; }
```

### Header CSS
```css
header { background: var(--ink); padding: 14px 28px; display: flex; align-items: center; justify-content: space-between; border-bottom: 3px solid var(--accent); flex-shrink: 0; }
.header-left { display: flex; flex-direction: column; gap: 2px; }
header h1 { color: var(--paper); font-size: 1.1rem; font-weight: 600; letter-spacing: 0.02em; }
.subtitle { font-family: 'DM Mono', monospace; font-size: 0.62rem; color: #5a5a7a; letter-spacing: 0.1em; text-transform: uppercase; }
.header-right { display: flex; align-items: center; gap: 14px; }
.back-link { font-family: 'DM Mono', monospace; font-size: 0.68rem; color: #5a5a7a; text-decoration: none; letter-spacing: 0.06em; transition: color 0.15s; }
.back-link:hover { color: var(--paper); }
```

### Panels
```css
.panel { background: var(--white); border: 1px solid var(--border); border-radius: 4px; overflow: hidden; }
.panel-header { background: var(--cream); border-bottom: 1px solid var(--border); padding: 11px 20px; display: flex; align-items: center; gap: 10px; }
.panel-header h2 { font-size: 0.88rem; font-weight: 600; }
.panel-body { padding: 20px; }
.step-badge { font-family: 'DM Mono', monospace; font-size: 0.62rem; background: var(--ink); color: var(--paper); padding: 2px 8px; border-radius: 2px; letter-spacing: 0.06em; flex-shrink: 0; }
```

```html
<div class="panel">
  <div class="panel-header">
    <span class="step-badge">STEP 1</span>
    <h2>Section Title</h2>
  </div>
  <div class="panel-body">
    <!-- content -->
  </div>
</div>
```

### Buttons
```css
button { font-family: 'Lora', serif; font-size: 0.85rem; padding: 10px 18px; border: none; border-radius: 3px; cursor: pointer; transition: opacity 0.15s, transform 0.1s; white-space: nowrap; }
button:active { transform: scale(0.98); }
button:disabled { opacity: 0.38; cursor: not-allowed; }
.btn-primary { background: var(--ink); color: var(--paper); }
.btn-primary:hover:not(:disabled) { opacity: 0.82; }
.btn-accent { background: var(--accent); color: white; }
.btn-accent:hover:not(:disabled) { opacity: 0.85; }
.btn-ghost { background: transparent; border: 1px solid var(--border); color: var(--muted); }
.btn-ghost:hover:not(:disabled) { border-color: var(--ink); color: var(--ink); }
```

- `btn-primary`: dark background, main actions
- `btn-accent`: red, primary action (submit, analyze, calculate)
- `btn-ghost`: outlined, secondary actions (reset, back)

### Inputs
```css
input[type="text"], input[type="number"], input[type="password"], textarea { font-family: 'DM Mono', monospace; font-size: 0.82rem; padding: 10px 14px; border: 1px solid var(--border); border-radius: 3px; background: var(--paper); color: var(--ink); outline: none; transition: border-color 0.15s; }
input:focus, textarea:focus { border-color: var(--ink); }
```

### Status Lines
```css
.error-line { font-family: 'DM Mono', monospace; font-size: 0.74rem; color: var(--accent); margin-top: 8px; min-height: 18px; }
.success-line { font-family: 'DM Mono', monospace; font-size: 0.74rem; color: var(--green); margin-top: 6px; min-height: 18px; }
```

### Loading Animation
```css
.dots { display: flex; gap: 5px; }
.dot { width: 7px; height: 7px; background: var(--muted); border-radius: 50%; animation: bounce 1.2s ease-in-out infinite; }
.dot:nth-child(2) { animation-delay: 0.2s; }
.dot:nth-child(3) { animation-delay: 0.4s; }
@keyframes bounce { 0%,60%,100% { transform: translateY(0); opacity: 0.4; } 30% { transform: translateY(-5px); opacity: 1; } }
```

```html
<div class="dots"><div class="dot"></div><div class="dot"></div><div class="dot"></div></div>
```

---

## Tools That Use the Gemini API

```javascript
async function callGemini(prompt, pdfBase64 = null) {
  const { GoogleGenAI } = await import('https://esm.run/@google/genai');
  const ai = new GoogleGenAI({ apiKey });
  const parts = [];
  if (pdfBase64) parts.push({ inlineData: { mimeType: 'application/pdf', data: pdfBase64 } });
  parts.push({ text: prompt });
  const result = await ai.models.generateContent({
    model: document.getElementById('model-select').value,
    contents: [{ role: 'user', parts }],
    config: { maxOutputTokens: 8192 }
  });
  if (!result.text) throw new Error('Empty response from Gemini.');
  return result.text;
}
```

### API Key UI Pattern
Always use this Step 1 panel for API key entry. Validation checks minimum length only, not a prefix. Enable the action button in `saveKey()` if the input is already ready, and in the file/input handler if the key is already set.

```html
<div class="panel">
  <div class="panel-header">
    <span class="step-badge">STEP 1</span>
    <h2>Enter Your Gemini API Key</h2>
  </div>
  <div class="panel-body">
    <div class="key-instructions">
      <p>Free tier available, no credit card needed.</p>
      <ol>
        <li>Go to <a href="https://aistudio.google.com/app/apikey" target="_blank">aistudio.google.com/app/apikey</a></li>
        <li>Sign in with any Google account</li>
        <li>Click <strong>Create API key</strong> and copy it</li>
        <li>Paste it below. It is kept in this browser tab only and sent to Google with each request.</li>
      </ol>
    </div>
    <div class="input-row">
      <input type="password" id="api-key-input" placeholder="Paste your key" autocomplete="off" />
      <button class="btn-primary" onclick="saveKey()">Save Key</button>
    </div>
    <div class="error-line" id="key-error"></div>
    <div class="success-line" id="key-success"></div>
    <div class="model-row">
      <label style="font-family:'DM Mono',monospace;font-size:0.72rem;color:var(--muted);white-space:nowrap;letter-spacing:0.04em;">MODEL</label>
      <select id="model-select" style="flex:1;font-family:'DM Mono',monospace;font-size:0.78rem;padding:9px 12px;border:1px solid var(--border);border-radius:3px;background:var(--paper);color:var(--ink);outline:none;cursor:pointer;">
        <option value="gemini-3.5-flash-lite" selected>gemini-3.5-flash-lite (faster, recommended)</option>
        <option value="gemini-3.8-flash">gemini-3.8-flash (more capable)</option>
      </select>
    </div>
  </div>
</div>
```

### saveKey() function
```javascript
function saveKey() {
  const input = document.getElementById('api-key-input');
  const val   = input.value.trim();
  const errEl = document.getElementById('key-error');
  const okEl  = document.getElementById('key-success');
  errEl.textContent = '';
  okEl.textContent  = '';
  if (!val) { errEl.textContent = 'Please paste your API key.'; return; }
  if (val.length < 20) { errEl.textContent = 'That key looks too short. Make sure you copied the full key.'; return; }
  apiKey = val;
  input.value = '●'.repeat(16);
  okEl.textContent = '✓ Key saved.';
  checkReady();
}
```

Use a `checkReady()` function to enable the primary action button only when all required inputs are present.

---

## Versioning

- Start every new tool at `v1.0`
- Increment by `0.01` for each update (v1.01, v1.02, etc.)
- Version appears in the subtitle: `Educator Finance Tools · v1.0`

---

## Existing Tools

See `tools.json` in the repo for the current list.

## Repo Structure

```
educator-finance-tools/
├── index.html           # Homepage: reads tools.json and groups the tools
├── tools.json           # Auto-updated by GitHub Action
├── tool-*.html          # One file per tool
├── CNAME                # Custom domain, do not delete
├── CLAUDE.md
├── README.md
└── .github/workflows/
    └── update-tools.yml # Rebuilds tools.json on push
```

---

## Audience and Tone

Tools are for K–12 teachers, often not financially sophisticated. Use plain language. Avoid jargon. If a concept needs explaining (e.g. 403(b), FMLA), add a brief plain-English note inline. Forms should be forgiving, with helpful error messages.

---

## What to Do When Asked to "Build a Tool"

1. Confirm the tool name and purpose
2. Ask any clarifying questions (inputs, outputs, does it need AI?)
3. Build a single `tool-[short-name].html` file following all conventions above
4. Include all four meta tags
5. Use the standard header with correct version
6. Follow the design system: same fonts, colors, panel structure, button styles
7. Include the disclaimer and accurate privacy wording
8. Update the homepage (below)

## Updating the Homepage When Adding a Tool

Whenever you generate a new tool, also deliver an updated `index.html`.

1. Start from the current `index.html` in the GitHub repo, not from memory or an earlier chat.
2. Add the new filename to the right group in the `groups` list: Pay and salary, Benefits and retirement, or Debt and scholarships.
3. If none of them fits, ask me before creating a new group.
4. Change nothing else in the file unless I ask.
5. Deliver both files and remind me to upload both.
6. Give me the matching line to add to the Substack tools page.
