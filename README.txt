Tech Quest – Mission Enquêteur Tech (Dossier prêt pour mise en ligne)
=====================================================================

1. Mettre le jeu en ligne (hébergement statique) :
   Déposez tout le contenu de ce dossier ("tech-quest-game") sur votre hébergeur web
   (Netlify Drop, Vercel, GitHub Pages, Cloudflare Pages, OVH, serveur Apache ou Nginx).
   Aucun serveur Node.js ni base de données n'est nécessaire : le point d'entrée est "index.html".

2. Jouer en local / hors-ligne :
   Ouvrez directement "index.html" dans votre navigateur (ou utilisez le fichier unique "tech-quest-game.html").

(Le fichier questions-db.json est inclus si vous souhaitez importer ou personnaliser votre banque de questions dans Base QCM.)
Note : En mode statique/hors-ligne, tout le jeu et la base de questions fonctionnent sans serveur. Le mode IA en direct de Mr Ping (questions techniques libres) nécessite le serveur Node.js (server.ts) configuré avec une clé GEMINI_API_KEY côté serveur.
