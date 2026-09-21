# Déployer Monks & Towers — Cloudflare Pages + domaine personnalisé

Ce dossier est un site statique prêt à déployer tel quel (aucune build, aucune dépendance).

## 1. Pousser vers GitHub

```bash
cd monks-and-towers-site
git init
git add .
git commit -m "Site Monks & Towers — version sarcelle"
git branch -M main
git remote add origin https://github.com/<ton-compte>/monks-and-towers.git
git push -u origin main
```

(Crée d'abord le dépôt vide sur github.com — sans README/licence, pour éviter un conflit avec ce commit.)

## 2. Connecter Cloudflare Pages

1. Sur dash.cloudflare.com → **Workers & Pages** → **Créer une application** → onglet **Pages** → **Connecter à Git**.
2. Choisis le dépôt `monks-and-towers`.
3. Paramètres de build :
   - **Commande de build** : (laisser vide)
   - **Répertoire de sortie** : `/` (racine)
4. Déployer. Cloudflare te donne une URL du type `monks-and-towers.pages.dev` — vérifie que tout s'affiche bien (photos, vidéo, section Presse/EPK, PDF du rider) avant de brancher le domaine.

## 3. Brancher le nom de domaine personnalisé

1. Achète/possède déjà le domaine (ex. `monksandtowers.com`).
2. Dans le projet Pages → **Custom domains** → **Set up a custom domain** → entre le domaine.
3. Deux cas :
   - **Domaine déjà géré par Cloudflare (DNS chez Cloudflare)** : Cloudflare ajoute le bon enregistrement automatiquement.
   - **Domaine acheté ailleurs (ex. GoDaddy, Namecheap)** : soit tu changes les *nameservers* du domaine pour ceux de Cloudflare (recommandé, le plus simple), soit tu ajoutes manuellement un enregistrement CNAME chez ton registraire pointant vers `monks-and-towers.pages.dev`.
4. Attendre la propagation DNS (de quelques minutes à ~24h) puis vérifier que `https://monksandtowers.com` charge bien le site (certificat SSL géré automatiquement par Cloudflare).

## Notes

- La vidéo `monks-towers-demo.mp4` (~12 Mo) est incluse directement dans le dépôt — c'est correct pour Cloudflare Pages (pas de limite bloquante à cette taille), mais si le dépôt grossit beaucoup avec d'autres vidéos plus tard, envisager un hébergement vidéo externe (YouTube non-listé, Cloudflare Stream, etc.).
- Les deux extraits YouTube dans la section Vidéos fonctionneront normalement une fois hébergés hors de l'aperçu Claude (contrairement à l'artefact de prévisualisation, un vrai site web n'a pas cette restriction).
- Le dossier `assets/` contient aussi les visuels en version prune et les fichiers de marque (SVG) — gardés pour référence même si non utilisés sur le site actuel.
