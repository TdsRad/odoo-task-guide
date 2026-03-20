# Odoo Task Guide · TDS-RAD

KI-gestützte Odoo V18 Implementierungshilfe — interaktiver Task Guide und Doku-Assistent.

## Deployment auf Vercel

### 1. GitHub Repository
Lade diesen Ordner als neues GitHub Repository hoch (alle 4 Dateien).

### 2. Vercel verbinden
- [vercel.com](https://vercel.com) → New Project → GitHub Repo importieren → Deploy

### 3. API Key setzen (wichtig!)
Im Vercel Dashboard:
- Project → Settings → Environment Variables
- Name: `ANTHROPIC_API_KEY`
- Value: dein API Key von [console.anthropic.com](https://console.anthropic.com)
- Environment: Production + Preview + Development
- Save → **Redeploy** (Settings → Deployments → Redeploy)

### Projektstruktur
```
index.html      ← Die komplette App (Frontend)
api/chat.js     ← Vercel Edge Function (API-Proxy, schützt den Key)
vercel.json     ← Vercel Routing-Konfiguration
README.md       ← Diese Datei
```

### Lokal testen
```bash
npm i -g vercel
vercel dev
```
Dann im Browser: http://localhost:3000

Der `ANTHROPIC_API_KEY` muss lokal als Umgebungsvariable gesetzt sein:
```bash
export ANTHROPIC_API_KEY=sk-ant-...
vercel dev
```
