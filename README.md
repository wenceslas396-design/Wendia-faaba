# 🌍 Site Web — Association Wendia Fáabà

**« Plus rien pour nous sans nous ! »**

Site web officiel de l'Association Wendia Fáabà, basée à Parakou, Bénin.

---

## 📋 Table des matières

1. [Déployer le site sur GitHub Pages](#-déployer-le-site-sur-github-pages)
2. [Structure du projet](#-structure-du-projet)
3. [Modifier le contenu du site](#-modifier-le-contenu-du-site)
4. [Ajouter et gérer les images](#-ajouter-et-gérer-les-images)
5. [Modifier les couleurs et le design](#-modifier-les-couleurs-et-le-design)
6. [Ajouter un nom de domaine personnalisé](#-ajouter-un-nom-de-domaine-personnalisé)
7. [Connecter les formulaires](#-connecter-les-formulaires)
8. [Liens réseaux sociaux](#-liens-réseaux-sociaux)
9. [Aide et dépannage](#-aide-et-dépannage)

---

## 🚀 Déployer le site sur GitHub Pages

### Étape 1 : Créer un compte GitHub

1. Allez sur [github.com](https://github.com)
2. Cliquez sur **Sign up** (S'inscrire)
3. Remplissez vos informations et confirmez votre email

### Étape 2 : Créer un nouveau dépôt (repository)

1. Cliquez sur le bouton **+** en haut à droite → **New repository**
2. Nom du dépôt : `wendia-faaba` (ou le nom que vous voulez)
3. Description : `Site web de l'Association Wendia Fáabà`
4. Cochez **Public**
5. Cochez **Add a README file**
6. Cliquez sur **Create repository**

### Étape 3 : Importer les fichiers du site

1. Dans votre nouveau dépôt, cliquez sur **Add file** → **Upload files**
2. Glissez-déposez **TOUS les fichiers** de ce dossier :
   - `index.html`
   - `404.html`
   - `.nojekyll`
   - Le dossier `images/` avec son contenu
3. En bas de la page, écrivez un message : `Ajout du site web`
4. Cliquez sur **Commit changes**

### Étape 4 : Activer GitHub Pages

1. Allez dans **Settings** (⚙️ Paramètres) de votre dépôt
2. Dans le menu de gauche, cliquez sur **Pages**
3. Sous **Source**, sélectionnez **Deploy from a branch**
4. Sous **Branch**, sélectionnez **main** et le dossier **/ (root)**
5. Cliquez sur **Save**
6. ⏳ Attendez 1 à 3 minutes...
7. 🎉 Votre site est en ligne à l'adresse : `https://VOTRE-NOM.github.io/wendia-faaba/`

---

## 📁 Structure du projet

```
wendia-faaba/
├── index.html          ← Le site web complet (tout est dedans)
├── 404.html            ← Page d'erreur personnalisée
├── .nojekyll           ← Dit à GitHub de ne pas traiter le site comme Jekyll
├── README.md           ← Ce guide (vous êtes ici !)
└── images/             ← Dossier pour TOUTES vos images
    ├── logo.png        ← Logo de l'association
    ├── hero.jpg         ← (à ajouter) Photo principale de la bannière
    ├── programme-dssr.jpg
    ├── programme-violences.jpg
    ├── ...etc
    └── partenaires/    ← (à créer) Logos des partenaires
        ├── partenaire-1.png
        ├── partenaire-2.png
        └── ...etc
```

---

## ✏️ Modifier le contenu du site

### Comment modifier un fichier sur GitHub

1. Allez dans votre dépôt sur GitHub
2. Cliquez sur le fichier `index.html`
3. Cliquez sur l'icône **crayon** ✏️ (Edit this file) en haut à droite
4. Faites vos modifications
5. En bas, écrivez un message décrivant votre modification
6. Cliquez sur **Commit changes**
7. ⏳ Le site se met à jour automatiquement en 1-2 minutes

### Où trouver chaque section dans le code

Le fichier `index.html` est organisé avec des **commentaires** clairs. 
Utilisez la fonction **Rechercher** (Ctrl+F ou Cmd+F) pour trouver rapidement une section.

Voici les repères à chercher :

| Ce que vous voulez modifier | Cherchez ce texte dans le code |
|---|---|
| Titre principal (Hero) | `MODIFIER: TITRE HERO` |
| Slogan | `MODIFIER: SLOGAN` |
| Description sous le titre | `MODIFIER: DESCRIPTION HERO` |
| Chiffres d'impact | `MODIFIER: IMPACTS` |
| Texte "À propos" / Mission | `MODIFIER: MISSION` |
| Texte Vision | `MODIFIER: VISION` |
| Valeurs | `MODIFIER: VALEURS` |
| Gouvernance - membres CA | `MODIFIER: CONSEIL ADMINISTRATION` |
| Gouvernance - Direction | `MODIFIER: DIRECTION EXECUTIVE` |
| Programmes | `MODIFIER: PROGRAMMES` |
| Articles d'actualité | `MODIFIER: ACTUALITES` |
| Témoignages | `MODIFIER: TEMOIGNAGES` |
| Galerie | `MODIFIER: GALERIE` |
| Documents | `MODIFIER: DOCUMENTS` |
| Partenaires | `MODIFIER: PARTENAIRES` |
| Informations de contact | `MODIFIER: CONTACT INFO` |
| Numéros de téléphone | `MODIFIER: TELEPHONES` |
| Adresse | `MODIFIER: ADRESSE` |
| Réseaux sociaux | `MODIFIER: RESEAUX SOCIAUX` |

### Exemples concrets de modifications

#### Changer un chiffre d'impact

Cherchez `MODIFIER: IMPACTS`, puis trouvez par exemple :
```html
<div class="impact-num" data-count="500" data-suffix="+">0</div>
<div class="impact-lbl">Jeunes sensibilisés</div>
```
- Changez `500` par votre nouveau chiffre
- Changez le texte `Jeunes sensibilisés` par ce que vous voulez

#### Ajouter un article d'actualité

Cherchez `MODIFIER: ACTUALITES` et copiez-collez un bloc article existant, puis modifiez :
```html
<div class="blog-card">
  <div class="blog-thumb">
    <!-- Remplacez par une vraie image : -->
    <img src="images/mon-article.jpg" alt="Description de l'image">
  </div>
  <div class="blog-body">
    <span class="blog-tag">Sensibilisation</span>
    <h3>Titre de votre article ici</h3>
    <p>Description courte de votre article ici.</p>
    <div class="blog-meta">
      <span><i class="fas fa-calendar"></i> Avril 2025</span>
      <span><i class="fas fa-map-pin"></i> Parakou</span>
    </div>
  </div>
</div>
```

#### Modifier un témoignage

Cherchez `MODIFIER: TEMOIGNAGES` et changez le texte :
```html
<div class="testi-slide">
  <p class="testi-quote">Votre nouveau témoignage ici.</p>
  <p class="testi-name">Nom de la personne</p>
  <p class="testi-role">Son rôle ou sa ville</p>
</div>
```

#### Ajouter un membre au Conseil d'Administration

Cherchez `MODIFIER: CONSEIL ADMINISTRATION` et ajoutez :
```html
<div class="team-card">
  <div class="team-avatar">AB</div>  <!-- Initiales -->
  <h3>Nom complet</h3>
  <p class="team-role">Titre du poste</p>
  <p>Description courte du rôle.</p>
</div>
```

**Avec une vraie photo à la place des initiales :**
```html
<div class="team-card">
  <img src="images/nom-personne.jpg" alt="Photo de Nom" 
       style="width:80px;height:80px;border-radius:50%;object-fit:cover;margin:0 auto 14px">
  <h3>Nom complet</h3>
  <p class="team-role">Titre du poste</p>
  <p>Description courte du rôle.</p>
</div>
```

---

## 🖼️ Ajouter et gérer les images

### Comment ajouter des images sur GitHub

1. Allez dans votre dépôt → cliquez sur le dossier `images`
2. Cliquez sur **Add file** → **Upload files**
3. Glissez-déposez vos images
4. Cliquez sur **Commit changes**

### Nommer vos images correctement

⚠️ **Règles importantes pour les noms de fichiers :**
- **PAS d'espaces** → utilisez des tirets : `ma-photo.jpg` ✅ et non `ma photo.jpg` ❌
- **PAS d'accents** → `activite-dssr.jpg` ✅ et non `activité-dssr.jpg` ❌  
- **Tout en minuscules** → `forum-paix.jpg` ✅ et non `Forum-Paix.JPG` ❌
- Formats acceptés : `.jpg`, `.jpeg`, `.png`, `.webp`, `.svg`

### Exemples de noms recommandés

```
images/
├── logo.png
├── hero-jeunes.jpg              ← Photo bannière d'accueil
├── mission-reunion.jpg          ← Photo section À propos
├── vision-jeunes.jpg            ← Photo section Vision
├── programme-dssr.jpg           ← Photo programme DSSR
├── programme-violences.jpg      ← Photo programme Violences
├── programme-entrepreneuriat.jpg
├── programme-paix.jpg
├── actu-campagne-2024.jpg       ← Photo article actualité
├── actu-bootcamp-2023.jpg
├── galerie-01.jpg               ← Photos galerie
├── galerie-02.jpg
├── galerie-03.jpg
├── equipe-presidente.jpg        ← Photos membres
├── equipe-directeur.jpg
├── partenaire-unicef.png        ← Logos partenaires
├── partenaire-unfpa.png
└── partenaire-ong-xyz.png
```

### Taille recommandée des images

| Type d'image | Largeur recommandée | Format |
|---|---|---|
| Logo | 200-400 px | PNG (fond transparent) |
| Photo bannière (hero) | 1200-1920 px | JPG (qualité 80%) |
| Photos articles/galerie | 800-1200 px | JPG |
| Photos membres | 400-600 px | JPG |
| Logos partenaires | 200-400 px | PNG (fond transparent) |

💡 **Astuce :** Utilisez [tinypng.com](https://tinypng.com) pour compresser vos images avant de les mettre en ligne. Cela rendra le site plus rapide.

### Insérer une image dans le site

Une fois l'image uploadée dans le dossier `images/`, utilisez ce code dans le HTML :

```html
<img src="images/nom-de-votre-image.jpg" alt="Description de l'image">
```

#### Remplacer une icône placeholder par une vraie photo

Par exemple, dans la section Programmes, remplacez :
```html
<!-- AVANT (icône placeholder) -->
<div class="blog-thumb">
  <i class="fas fa-bullhorn" style="font-size:2.8rem;color:var(--orange);opacity:.35"></i>
</div>
```

Par :
```html
<!-- APRÈS (vraie image) -->
<div class="blog-thumb">
  <img src="images/actu-campagne.jpg" alt="Campagne de sensibilisation" 
       style="width:100%;height:100%;object-fit:cover">
</div>
```

#### Ajouter une photo dans la galerie

Remplacez un placeholder de galerie :
```html
<!-- AVANT -->
<div class="gallery-item">
  <i class="fas fa-users"></i>
  <span>Sensibilisation DSSR</span>
</div>
```

Par :
```html
<!-- APRÈS -->
<div class="gallery-item" style="padding:0">
  <img src="images/galerie-01.jpg" alt="Sensibilisation DSSR" 
       style="width:100%;height:100%;object-fit:cover">
</div>
```

#### Ajouter un logo de partenaire

Remplacez un placeholder :
```html
<!-- AVANT -->
<div class="partner-card"><span>Partenaire 1</span></div>
```

Par :
```html
<!-- APRÈS -->
<div class="partner-card">
  <img src="images/partenaire-unicef.png" alt="UNICEF" 
       style="max-height:60px;width:auto">
</div>
```

---

## 🎨 Modifier les couleurs et le design

Les couleurs sont définies tout en haut du CSS dans le fichier `index.html`. 
Cherchez `MODIFIER: COULEURS` pour les trouver :

```css
--orange: #E85A1E;        /* Couleur principale (orange du logo) */
--orange-dark: #C94A14;   /* Orange plus foncé (hover des boutons) */
--orange-light: #F4A261;  /* Orange clair */
--purple: #6B4C9A;        /* Couleur secondaire (violet du logo) */
--purple-light: #9B7FC7;  /* Violet clair */
--black: #080808;         /* Fond principal */
--dark: #111111;          /* Fond secondaire */
```

---

## 🌐 Ajouter un nom de domaine personnalisé

Si vous avez un nom de domaine (ex: `wendiafaaba.org`) :

1. Dans votre dépôt, modifiez le fichier `CNAME`
2. Remplacez le contenu par votre domaine : `wendiafaaba.org`
3. Chez votre registrar de domaine, ajoutez un enregistrement DNS :
   - Type : `CNAME`
   - Nom : `www`
   - Valeur : `VOTRE-NOM.github.io`
4. Dans GitHub → Settings → Pages, entrez votre domaine personnalisé

---

## 📨 Connecter les formulaires

Les formulaires fonctionnent visuellement mais n'envoient pas encore d'emails.
Pour les rendre fonctionnels, utilisez **Formspree** (gratuit) :

### Étape 1 : Créer un compte Formspree

1. Allez sur [formspree.io](https://formspree.io)
2. Créez un compte gratuit
3. Créez un nouveau formulaire
4. Copiez l'URL du formulaire (ex: `https://formspree.io/f/xyzabc123`)

### Étape 2 : Modifier le formulaire de contact

Cherchez `MODIFIER: FORMULAIRE CONTACT` dans le code et changez :
```html
<!-- AVANT -->
<form id="contactForm" novalidate>
```

Par :
```html
<!-- APRÈS -->
<form id="contactForm" action="https://formspree.io/f/VOTRE-ID" method="POST">
```

Faites pareil pour le formulaire d'adhésion (`MODIFIER: FORMULAIRE ADHESION`).

---

## 📱 Liens réseaux sociaux

Cherchez `MODIFIER: RESEAUX SOCIAUX` et remplacez les `#` par vos vrais liens :

```html
<a href="https://www.facebook.com/VotrePage" class="soc-link" aria-label="Facebook">
  <i class="fab fa-facebook-f"></i>
</a>
<a href="https://www.instagram.com/VotreCompte" class="soc-link" aria-label="Instagram">
  <i class="fab fa-instagram"></i>
</a>
<a href="https://www.tiktok.com/@VotreCompte" class="soc-link" aria-label="TikTok">
  <i class="fab fa-tiktok"></i>
</a>
```

---

## ❓ Aide et dépannage

### Mon image ne s'affiche pas
- Vérifiez que le nom du fichier est **exactement** le même dans le code et dans le dossier `images/`
- Pas d'espaces ni d'accents dans le nom
- Vérifiez que l'image est bien dans le dossier `images/`

### Le site ne se met pas à jour
- Attendez 2-3 minutes après un commit
- Videz le cache de votre navigateur (Ctrl+Shift+R)

### Comment supprimer une section
- Trouvez le commentaire de début de la section (ex: `<!-- ========== GALERIE ========== -->`)
- Supprimez tout le bloc jusqu'au commentaire de la section suivante
- Supprimez aussi le lien correspondant dans le menu de navigation

### Comment ajouter une nouvelle page
Pour un site mono-page comme celui-ci, ajoutez simplement une nouvelle section dans le `index.html` en copiant la structure d'une section existante.

---

## 📞 Support

Pour toute question technique, contactez le développeur du site ou ouvrez une **Issue** sur GitHub.

---

*Fait avec ❤️ pour l'Association Wendia Fáabà — Parakou, Bénin*
