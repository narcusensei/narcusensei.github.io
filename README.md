# Portfolio — Lénaïc Dissaké

Site portfolio statique : HTML + CSS + JS pur, sans framework ni build.
Hébergé sur GitHub Pages à l'adresse **https://narcusensei.github.io**

## Structure

```
portfolio/
├── index.html                    Page d'accueil (hero, projets, à propos, compétences, certifications, événements, contact)
├── evenements.html               24h00 de CSB, CTF Hacking du CLUSIR, inauguration du Campus Cyber (textes, galerie photo, vidéo)
├── projets/
│   ├── vsphere-ad.html           Lab vSphere + Active Directory
│   ├── vps-kazoku-bot.html       VPS Linux durci + KAZOKU-BOT
│   ├── scripts.html              Scripts d'automatisation (admin-toolkit)
│   ├── reseau-packet-tracer.html Maquettes réseau Cisco
│   ├── tryhackme.html            TryHackMe : rooms présentées
│   └── ctf-cyberzerk.html        CyberZerk CTF 2026 : résultats, défis résolus, certificat
├── assets/
│   ├── css/style.css             Tous les styles (couleurs : variables en haut du fichier)
│   ├── js/main.js                Menu mobile, année du footer, visionneuse de certificats, terminal animé
│   └── img/                      Photo, favicon, captures d'écran, certificats (cert-*), photos des événements (evt-*)
└── cv/CV-Lenaic-Dissake.pdf      CV téléchargeable
```

## Modifier le contenu

Le site est 100 % statique : **éditer directement les fichiers HTML** avec n'importe quel
éditeur (VS Code, Bloc-notes…) puis redéployer (voir plus bas).

### Changer une information (email, liens…)
Les coordonnées apparaissent dans `index.html` (sections `hero` et `contact`)
et dans le `footer` de chaque page. Rechercher/remplacer `lenaic.dissake69@gmail.com`
dans tous les fichiers.

### Modifier `style.css` ou `main.js`
Incrémenter le numéro de version dans **toutes les pages** (`style.css?v=8` → `?v=9`,
`main.js?v=6` → `?v=7`) pour le fichier modifié. Sans cela, les navigateurs gardent
l'ancienne version en cache.

### Mettre à jour le CV
Remplacer `cv/CV-Lenaic-Dissake.pdf` par la nouvelle version (garder le même nom de fichier).

### Ajouter un certificat
1. Placer deux images du certificat dans `assets/img/` :
   - une image en grand `cert-nom.webp` (WebP qualité 90, environ 1760 px de large) ;
   - une vignette `cert-nom-thumb.webp` (560 px de large).

   Le WebP qualité 90 garde le texte net pour un poids environ quatre fois moindre que le PNG.
2. Dans `index.html`, section `#certifications`, ajouter une ligne sur ce modèle :
   ```html
   <div class="cert-item">
     <div class="cert-icon">…icône SVG…</div>
     <div class="cert-text">
       <h3>Intitulé du certificat</h3>
       <p class="org">Organisme — date</p>
       <button class="cert-view" type="button" data-cert="dlg-nom">Voir le certificat</button>
     </div>
     <button class="cert-thumb" type="button" data-cert="dlg-nom" aria-label="Agrandir le certificat …">
       <img src="assets/img/cert-nom-thumb.webp" alt="" loading="lazy" width="560" height="433">
     </button>
     <span class="year">2026</span>
   </div>
   ```
3. Ajouter la visionneuse correspondante juste avant le footer :
   ```html
   <dialog class="cert-dialog" id="dlg-nom" aria-label="Intitulé du certificat" style="--ratio:1.2941;">
     <button class="cert-close" type="button" aria-label="Fermer">&times;</button>
     <img src="assets/img/cert-nom.webp" alt="Description du certificat" loading="lazy" width="1760" height="1360">
     <div class="dlg-bar">
       <span>Organisme · date d'émission</span>
       <span class="dlg-links">
         <a href="Lien public de vérification" target="_blank" rel="noopener">Vérifier ce badge</a>
         <a href="assets/img/cert-nom.webp" target="_blank" rel="noopener">Ouvrir en pleine taille</a>
       </span>
     </div>
   </dialog>
   ```
   - `--ratio` vaut la largeur de l'image divisée par sa hauteur (1.2941 pour une page
     paysage au format lettre, 1.4142 pour un A4 paysage) : la visionneuse s'en sert pour
     tenir dans l'écran.
   - `loading="lazy"` sur l'image en grand : elle ne se charge qu'à l'ouverture.
   - Le lien de vérification est facultatif.

   L'ouverture et la fermeture sont gérées automatiquement par `main.js`.

### Ajouter une capture d'écran
1. Déposer l'image dans `assets/img/`.
2. Insérer dans la page concernée :
   ```html
   <figure class="figure">
     <img src="../assets/img/capture.png" alt="Description de la capture">
     <figcaption>Légende de la capture.</figcaption>
   </figure>
   ```
   Côté accueil, le chemin s'écrit `assets/img/capture.png` (sans `../`).

### Ajouter une photo à la galerie des événements
1. Déposer la photo dans `assets/img/` au format WebP, sans ses métadonnées : une photo de
   téléphone garde sinon la date, le modèle d'appareil et parfois la position. Suffit de
   l'enregistrer à nouveau dans un outil d'image sans cocher « conserver les métadonnées ».
   Environ 2000 px de large en paysage, 1200 px en portrait, qualité 80 à 85.
2. Dans `evenements.html`, ajouter une vignette dans `<div class="gallery">` :
   ```html
   <figure class="g-item tall">
     <button class="g-open" type="button" data-cert="dlg-evt-nom" aria-label="Agrandir : …">
       <img src="assets/img/evt-nom.webp" alt="Description de la photo." loading="lazy" width="1200" height="2133">
     </button>
     <figcaption>Légende visible sous la vignette</figcaption>
   </figure>
   ```
   - `tall` pour une photo portrait, `wide` pour un paysage. La galerie compte six colonnes :
     un paysage en occupe trois, un portrait deux, la vidéo quatre et la tuile de texte deux.
     Toute rangée doit être remplie (3 + 3, 4 + 2, 2 + 2 + 2) pour ne pas laisser de vide.
3. Ajouter la visionneuse correspondante avec les autres, avant le footer :
   ```html
   <dialog class="cert-dialog photo" id="dlg-evt-nom" aria-label="Photo — …" style="--ratio:0.5625;">
     <button class="cert-close" type="button" aria-label="Fermer">&times;</button>
     <img src="assets/img/evt-nom.webp" alt="Description de la photo." loading="lazy" width="1200" height="2133">
     <div class="dlg-bar">
       <span>Inauguration du Campus Cyber Auvergne-Rhône-Alpes · 30 novembre 2026</span>
       <span class="dlg-links"><a href="assets/img/evt-nom.webp" target="_blank" rel="noopener">Ouvrir en pleine taille</a></span>
     </div>
   </dialog>
   ```
   - `--ratio` vaut la largeur de l'image divisée par sa hauteur (0.5625 pour un portrait
     9:16, 1.7778 pour un paysage 16:9) : la visionneuse s'en sert pour tenir dans l'écran.
   - La classe `photo` réserve plus de hauteur à la légende, qui passe sur plusieurs lignes
     dans une fenêtre étroite.
   - La vignette rogne la photo (16:9 ou 3:4) ; la visionneuse la montre en entier.

   L'ouverture et la fermeture sont gérées par `main.js`, comme pour les certificats.

### Ajouter une room TryHackMe
Dans `projets/tryhackme.html`, dupliquer un bloc `<article class="writeup">…</article>`
et suivre la structure : La room / Ce que j'y ai travaillé / Leçon défensive.

### Changer les couleurs
Tout est dans les variables CSS en tête de `assets/css/style.css` :
`--accent` (cyan principal), `--bg` (fond), `--text` (texte)…

## Prévisualiser en local

```bash
cd portfolio
python -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Déployer sur GitHub Pages

Le site est déployé depuis la branche `main` du dépôt `narcusensei.github.io`.

```bash
git add .
git commit -m "Mise à jour du portfolio"
git push
```

Le site est en ligne 1 à 2 minutes après le push.

**Le dépôt doit rester public.** Sur un compte GitHub gratuit, passer le dépôt en privé
désactive GitHub Pages et rend le site inaccessible (erreur 404).

## Reste à faire

- [ ] Google Cloud Cybersecurity Certificate : image du badge à ajouter (PDF exporté depuis Credly)
- [ ] CTF Hacking du CLUSIR : résultat de l'équipe à préciser si vous voulez le publier
- [ ] 24h00 de CSB : votre rôle dans l'exercice et une photo, si vous voulez les ajouter
- [ ] Facultatif : notes techniques sur deux ou trois défis du CTF
