TECH QUEST — SAUVEGARDE PRÊTE POUR LA MISE EN LIGNE
====================================================

1. PRÉREQUIS
   - Node.js 20+ (ou Bun)
   - Une clé API Gemini pour la console IA & le Cœur Quantique (variable GEMINI_API_KEY)

2. LANCEMENT LOCAL / SERVEUR NODE
   npm install
   npm run build
   GEMINI_API_KEY="votre_cle" PORT=3000 npm start

3. HÉBERGEMENT EN LIGNE
   - Compatible Cloud Run, Render, Railway, Fly.io, VPS (Node + server.ts).
   - Configurez la variable d'environnement secrète GEMINI_API_KEY dans la plateforme d'hébergement.
   - Le dossier dist/ déjà compilé est inclus pour accélérer le déploiement.
   - Aucune clé secrète (.env) n'est incluse dans cette archive.
