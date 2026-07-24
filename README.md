# ExamCraft AI — Teacher Assessment Dashboard

A single-file web app for teachers to build university-format question papers, with an
optional AI syllabus analyser. Built for SD Research & Advisor Services.

**Live site:** `https://<your-username>.github.io/<repo-name>/`

---

## Features

**Manual Paper Builder** (the main workflow — no AI required)
- Institute / university name, subject, exam type, duration, language (English · ગુજરાતી · हिंदी · bilingual)
- Questions with lettered parts — Q1 (a), (b), (c)…
- Per-part question type: Short Answer · Long Answer · MCQ · True/False · Fill in the Blank
- MCQ parts let you set how many MCQs, with 4 options each, a correct-answer radio, and per-MCQ marks
- Total marks add up automatically
- Live **A4 preview** on the same page, with the institute logo on the letterhead

**Export & storage**
- Download as **PDF** (real file, includes a separate Answer Key page)
- Download as **Word** (.doc)
- Print (A4 page size)
- Saved templates, question bank, and a paper archive — all stored in your own browser

**Upload & Analysis** (optional, needs an AI provider)
- Upload a full syllabus, or one chapter at a time — chapters accumulate instead of overwriting
- Supports PDF, DOCX, PPTX, TXT, XLSX/XLS/CSV, and images
- Produces a searchable Unit → Topic tree (outcomes, definitions, formulas, examples, concepts)

**Accounts**
- Email/password registration and a Google-style sign-in
- ⚠️ Demo-grade only — see *Security notes* below

---

## Deploying to GitHub Pages

1. Create a new repository on GitHub (public).
2. Upload `index.html` and this `README.md` to the repository root.
3. Go to **Settings → Pages**.
4. Under *Build and deployment* → *Source*, choose **Deploy from a branch**.
5. Pick branch `main` and folder `/ (root)`, then **Save**.
6. Wait about a minute. Your site appears at
   `https://<your-username>.github.io/<repo-name>/`

Via command line instead:

```bash
git init
git add index.html README.md
git commit -m "ExamCraft AI dashboard"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then enable Pages in Settings as described above.

There is no build step — it is one self-contained HTML file. The logo and intro
animation are embedded in it, so nothing else needs uploading.

---

## AI setup (optional)

Everything in the Manual Paper Builder works with no AI and no configuration.
The **Upload & Analysis** tab needs an AI provider, chosen under **Settings → AI provider**:

| Provider | Works on GitHub Pages? | Notes |
|---|---|---|
| Claude (built-in) | ❌ No | Only functions inside the Claude.ai artifact view |
| DeepSeek (your key) | ⚠️ Likely blocked | See below |

**About DeepSeek on a live site:** browsers enforce CORS, and DeepSeek's API is built for
server-to-server calls. Calling it straight from a web page will probably be blocked even
with a valid key. If the *Test AI connection* button reports a network/CORS error, the key
is not the problem — the browser is.

The correct fix is a small proxy that holds the key server-side. A Cloudflare Worker is the
simplest option:

```js
export default {
  async fetch(request, env) {
    if (request.method === 'OPTIONS') {
      return new Response(null, { headers: cors() });
    }
    const body = await request.text();
    const r = await fetch('https://api.deepseek.com/chat/completions', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer ' + env.DEEPSEEK_KEY  // stored as a Worker secret
      },
      body
    });
    return new Response(await r.text(), {
      status: r.status,
      headers: { ...cors(), 'Content-Type': 'application/json' }
    });
  }
};
function cors() {
  return {
    'Access-Control-Allow-Origin': '*',
    'Access-Control-Allow-Headers': '*',
    'Access-Control-Allow-Methods': 'POST, OPTIONS'
  };
}
```

Deploy it, then change `DEEPSEEK_ENDPOINT` in `index.html` to your Worker URL. The key then
lives as a Worker secret instead of on every teacher's machine.

---

## Security notes — please read before sharing this publicly

This is a **prototype front-end**, not a secured production system.

- **Accounts are not real security.** Users and password hashes live in the visitor's own
  browser storage. Anyone can register, and there is no server verifying anything. Do not
  treat the login as protecting confidential exam papers.
- **"Continue with Google" is simulated.** Real Google sign-in needs a registered OAuth
  client and a backend. The button demonstrates the flow only.
- **Never hard-code an API key into `index.html`.** On a public GitHub Pages site, anyone
  can read the page source and use your key. Keys belong in a proxy like the Worker above.
- **Data is per-browser.** Papers, question banks, and syllabi are not synced between
  devices and are lost if browser storage is cleared. Export anything important to PDF or
  Word.

For a genuine multi-teacher institutional rollout — real authentication, a shared database,
server-side AI, and LMS integration — see the accompanying architecture specification.

---

## Browser support

Any current version of Chrome, Edge, Firefox, or Safari. The app needs JavaScript enabled and
loads a few libraries from a CDN (jsPDF, SheetJS, Mammoth, JSZip, PDF.js), so the first load
requires an internet connection.

## Licence

Add whichever licence you prefer, e.g. MIT.
