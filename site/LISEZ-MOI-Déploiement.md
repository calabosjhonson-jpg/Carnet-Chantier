# Carnet Chantier ASPC — Déploiement de la vraie app (PWA)

Ce dossier contient tout ce qu'il faut pour héberger l'app sur un vrai site web gratuit.
Une fois en ligne : vraie icône d'app, fonctionnement 100 % hors ligne, mises à jour automatiques,
IA Claude et synchronisation activables.

## Étape 1 — Créer un compte GitHub (5 min, gratuit)
1. Va sur https://github.com/signup
2. Crée un compte (email + mot de passe + nom d'utilisateur, ex : `zbarradi`)

## Étape 2 — Créer le site (10 min)
1. Connecté à GitHub, va sur https://github.com/new
2. Nom du dépôt : `carnet-chantier` — coche **Private** si tu veux (Pages fonctionne aussi en privé
   avec un compte gratuit ? NON : pour un compte gratuit, GitHub Pages exige un dépôt **Public**.
   Les données de l'app ne sont PAS dans le site — elles restent sur ton téléphone — donc un dépôt
   public n'expose que le code de l'app, pas tes données de chantier.)
3. Clique **Create repository**
4. Clique **uploading an existing file** et glisse-dépose TOUT le contenu de ce dossier `site\`
   (index.html, manifest.webmanifest, sw.js, et le dossier icons avec les 2 png)
5. Clique **Commit changes**
6. Va dans **Settings → Pages** : Source = « Deploy from a branch », Branch = `main`, dossier `/ (root)` → **Save**
7. Après ~2 minutes, ton app est en ligne à :
   `https://TON-NOM-UTILISATEUR.github.io/carnet-chantier/`

## Étape 3 — Installer sur le téléphone
1. Ouvre l'adresse ci-dessus dans Chrome sur ton téléphone
2. Chrome proposera « Installer l'application » (ou menu ⋮ → Ajouter à l'écran d'accueil)
3. C'est une vraie app maintenant : icône ASPC, plein écran, et elle marche SANS RÉSEAU
   après la première ouverture (service worker)

## Étape 4 — Activer l'IA Claude (optionnel, payant à l'usage)
1. Crée un compte sur https://console.anthropic.com
2. Ajoute du crédit (5 $ suffisent largement pour commencer — l'usage typique
   de l'assistant coûte quelques centimes par jour)
3. Crée une clé API (Settings → API Keys → Create Key) — elle commence par `sk-ant-`
4. Dans l'app : Plus → Réglages → **IA Claude** → colle la clé → Enregistrer → Tester la connexion
5. L'onglet IA utilise maintenant la vraie IA Claude (badge ☁️). Hors ligne ou en cas de souci,
   l'assistant local reprend automatiquement (badge 📱)
⚠️ Ta clé API reste stockée uniquement sur ton téléphone. Ne la partage jamais.

## Étape 5 — Activer la synchronisation téléphone ↔ PC (optionnel, gratuit)
1. Sur GitHub : photo de profil → Settings → Developer settings →
   Personal access tokens → **Tokens (classic)** → Generate new token
2. Coche UNIQUEMENT la case **gist** → Generate → copie le token (`ghp_…`)
3. Dans l'app (sur chaque appareil) : Plus → Réglages → **Synchronisation** → colle le token
4. « ⬆️ Envoyer » depuis le téléphone le soir, « ⬇️ Récupérer » sur le PC le matin
   (les données transitent par un Gist GitHub PRIVÉ de ton compte ; photos non incluses)

## Mises à jour de l'app
Quand Claude te livre une nouvelle version : remplace `index.html` dans le dépôt GitHub
(Upload files → écraser) — tous tes appareils se mettront à jour automatiquement
à la prochaine ouverture avec réseau. Tes données ne sont jamais touchées.

## Rappels
- Les DONNÉES (saisies, photos) restent sur chaque appareil, jamais sur le site
- Continue d'exporter une sauvegarde JSON régulièrement (Réglages → Sauvegarde)
- Le fichier `Carnet-Chantier-ASPC.html` dans le dossier parent reste la version
  « fichier local » de secours, utilisable sans aucun hébergement
