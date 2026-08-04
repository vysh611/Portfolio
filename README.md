## Gandla Vyshnavi — Data Analyst Portfolio

Static portfolio site for **Gandla Vyshnavi**, focused on data analytics roles (Power BI, SQL, Python, Spark, EDA, dashboards).

Built as a **lightweight static site** (no backend, no Node.js build needed) so you can:

- Host locally with Python
- Upload directly to GitHub
- Deploy easily on Vercel

---

### 1. Project structure

- `index.html` — main page (layout + sections)
- `styles.css` — all styling, dark/light theme
- `script.js` — theme toggle, project filters, search, certifications, contact form
- `data/profile.json` — profile, email, skills, **certifications** (hero badge + cert list)
- `data/projects.json` — projects list
- `assets/` — favicon, og image, `resume.pdf`
- `vercel.json` — Vercel configuration
- `README.md` — this file

---

### 2. Update your personal details

Edit `data/profile.json`:

- **`email`**: `"gvyshnavi911@gmail.com"`
- **`github`**: `"https://github.com/vysh611"`
- **`linkedin`**: `"https://www.linkedin.com/in/gandla-vyshnavi"`

**Certifications** (single source of truth for hero badge + Certifications section):

```json
"certifications": [
  {
    "title": "Microsoft Certified: Power BI Data Analyst Associate",
    "credentialId": "PL-300",
    "issuer": "Microsoft",
    "score": "953/1000",
    "date": "July 2026",
    "url": "https://learn.microsoft.com/api/credentials/share/...",
    "featuredInHero": true,
    "heroLabel": "Microsoft Certified: Power BI Data Analyst Associate (PL-300)"
  }
]
```

Set `featuredInHero: true` on the cert you want shown as the top hero badge.

---

### 3. Run locally

```bash
cd C:\Portfolio
py -m http.server 5500
```

Open: `http://localhost:5500/index.html`

---

### 4. Deploy

Push or upload to GitHub repo **`portfolio`**. Vercel auto-redeploys on commit.
