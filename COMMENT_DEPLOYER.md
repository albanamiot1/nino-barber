# Déploiement express avant le RDV avec Nino

## Option 1 — Netlify Drop (le plus rapide, 2 minutes)

1. Ouvre https://app.netlify.com/drop dans Chrome
2. Sélectionne **tout le contenu** de ce dossier `_nino_site_a_deployer/` (sauf ce fichier `.md`)
3. Drag & drop dans la zone Netlify
4. Tu reçois une URL du type `https://random-name-12345.netlify.app`
5. Copie cette URL dans le fichier `Nino_Barber_PRESENTATION_RDV.html` — cherche le placeholder `[ COLLE ICI L'URL VERCEL APRÈS DÉPLOIEMENT ]` et remplace-le par ton URL.

## Option 2 — Vercel (si tu as déjà un compte)

1. https://vercel.com/new
2. Glisse-dépose le dossier `_nino_site_a_deployer/`
3. Deploy → tu reçois `https://nino-xxx.vercel.app`
4. Même substitution dans la présentation.

## Option 3 — GitHub Pages (si tu connais)

`git init`, push sur un repo public, active Pages → fonctionne aussi.

---

## Pour montrer à Nino sur son téléphone

- Génère un QR code de l'URL preview : https://www.qr-code-generator.com/
- Ou envoie-lui le lien par SMS / WhatsApp avant qu'il arrive

Le site est statique — aucune config serveur requise. Ça marche partout.
