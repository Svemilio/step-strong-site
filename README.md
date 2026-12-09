# Step Strong – sito (assistenza e privacy)

Sito statico in HTML/CSS, senza build. Pagine:

- `index.html` – home / pagina marketing
- `assistenza.html` – URL di assistenza per App Store Connect
- `privacy.html` – URL della privacy policy per App Store Connect e Google Play

## Pubblicare su GitHub Pages (gratis)

1. Crea su GitHub un repository pubblico, per esempio `step-strong-site`.
2. Da questa cartella:
   ```bash
   git init
   git add .
   git commit -m "Sito Step Strong"
   git branch -M main
   git remote add origin https://github.com/<tuo-utente>/step-strong-site.git
   git push -u origin main
   ```
3. Su GitHub: **Settings > Pages > Build and deployment**, Source **Deploy from a branch**, branch `main`, cartella `/ (root)`, **Save**.
4. Dopo 1–2 minuti il sito è su `https://<tuo-utente>.github.io/step-strong-site/`.

URL da inserire in App Store Connect:

- URL di assistenza: `https://<tuo-utente>.github.io/step-strong-site/assistenza.html`
- URL di marketing (facoltativo): `https://<tuo-utente>.github.io/step-strong-site/`
- URL della privacy policy: `https://<tuo-utente>.github.io/step-strong-site/privacy.html`

Per cambiare l'email di contatto cerca e sostituisci l'indirizzo nei tre file HTML.
