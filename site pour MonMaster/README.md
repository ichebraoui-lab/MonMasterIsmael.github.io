# Portfolio Neurosciences & Neuropsychologie

Un portfolio professionnel et moderne conçu pour les candidatures de Master en neurosciences et neuropsychologie.

## 🎨 Caractéristiques du design

- **Design élégant et scientifique** : Palette de couleurs inspirée des neurosciences (violets neuronaux, bleus profonds)
- **Typographie distinctive** : Combinaison de Cormorant Garamond (titres) et DM Sans (corps de texte)
- **Animations fluides** : Transitions et micro-interactions pour une expérience engageante
- **Responsive** : Parfaitement adapté aux mobiles, tablettes et ordinateurs
- **Navigation intuitive** : Menu sticky et liens entre les pages

## 📄 Structure du portfolio

Le portfolio comprend **4 pages principales** :

### 1. **index.html** - Page d'accueil
- Section hero avec présentation percutante
- Statistiques visuelles (projets, articles, compétences)
- Aperçu des projets académiques
- Grille de compétences par catégorie
- Navigation claire vers les autres sections

### 2. **projets.html** - Détails des projets
- 3 projets académiques détaillés :
  - Mini-revue scientifique sur les fonctions exécutives
  - Analyse statistique de données cognitives (Python/R)
  - Atlas neuroanatomique structure-fonction
- Pour chaque projet : contexte, méthodologie, résultats, compétences
- Design en deux colonnes avec métadonnées sticky

### 3. **cv.html** - Curriculum Vitae
- En-tête avec photo/avatar et coordonnées
- Timeline de formation (Licence → Master)
- Expériences (stages, bénévolat)
- Compétences avec barres de niveau visuelles
- Projets académiques listés
- Centres d'intérêt
- Bouton de téléchargement PDF (à connecter)

### 4. **contact.html** - Page de contact
- Formulaire de contact (email, sujet, message)
- Cartes d'information (email, LinkedIn, téléphone, localisation)
- Liens vers réseaux professionnels (LinkedIn, ResearchGate, GitHub, ORCID)
- Design moderne et accessible

## 🚀 Comment utiliser ce portfolio

### Personnalisation rapide

1. **Informations personnelles** : Remplacez "Votre Nom", "NP", emails et coordonnées dans chaque fichier
2. **Photos** : Remplacez l'avatar "NP" par votre photo dans `cv.html`
3. **Projets** : Adaptez les descriptions de projets à vos propres réalisations
4. **Compétences** : Ajustez les niveaux de compétences (dots actifs/inactifs)
5. **Liens sociaux** : Ajoutez vos vrais liens LinkedIn, GitHub, ResearchGate

### Sections à personnaliser

#### Dans index.html :
- Ligne 120-125 : Votre nom et tagline
- Ligne 169-172 : Vos statistiques (nombre de projets, articles, etc.)

#### Dans projets.html :
- Sections "project-detail" : Remplacez avec vos vrais projets

#### Dans cv.html :
- Ligne 253-258 : Vos coordonnées
- Timeline items : Vos formations réelles
- Skills cards : Vos compétences réelles avec niveaux

#### Dans contact.html :
- Ligne 349-355 : Vos coordonnées de contact
- Formulaire : À connecter à un service backend (voir ci-dessous)

## ⚙️ Fonctionnalités à implémenter

### Formulaire de contact
Le formulaire est actuellement en démonstration. Pour le rendre fonctionnel :

**Option 1 : Formspree (gratuit)**
```html
<form action="https://formspree.io/f/VOTRE_ID" method="POST">
```

**Option 2 : Backend personnalisé**
Connectez le formulaire à votre propre API ou service backend.

### Téléchargement CV PDF
Créez un PDF de votre CV et ajoutez le lien :
```html
<a href="cv.pdf" download class="btn btn-primary">📥 Télécharger CV (PDF)</a>
```

## 🎨 Personnalisation des couleurs

Les couleurs sont définies dans les variables CSS (début de chaque fichier) :

```css
:root{
  --deep-blue:#0a1628;        /* Bleu profond pour les titres */
  --neural-purple:#6b4c9a;    /* Violet neuronal principal */
  --accent-cyan:#4dd4ac;      /* Accent cyan/turquoise */
  --soft-white:#fafbfc;       /* Fond doux */
  --text-primary:#1a1a2e;     /* Texte principal */
  --text-secondary:#5a5a6e;   /* Texte secondaire */
}
```

Modifiez ces valeurs pour adapter la palette à vos préférences.

## 📱 Compatibilité

- ✅ Chrome, Firefox, Safari, Edge (dernières versions)
- ✅ Mobile responsive
- ✅ Tablette optimisé
- ✅ Desktop (jusqu'à 4K)

## 🌐 Hébergement

Ce portfolio peut être hébergé gratuitement sur :

1. **GitHub Pages** : Gratuit, simple, avec nom de domaine github.io
2. **Netlify** : Gratuit, déploiement en 1 clic
3. **Vercel** : Gratuit, très rapide
4. **Cloudflare Pages** : Gratuit, performant

### Déploiement sur GitHub Pages

1. Créez un repo GitHub
2. Uploadez les 4 fichiers HTML
3. Activez GitHub Pages dans Settings → Pages
4. Votre site sera accessible à `votrenom.github.io`

## 📝 Conseils pour vos candidatures

### Points forts de ce portfolio :
- ✨ Design professionnel qui se démarque
- 🧠 Esthétique alignée avec les neurosciences
- 📊 Met en valeur vos compétences techniques
- 📚 Structure claire et facile à naviguer

### Comment l'utiliser :
1. **Dans vos candidatures** : Incluez le lien dans votre CV et lettres de motivation
2. **LinkedIn** : Ajoutez le lien dans votre profil
3. **Email de candidature** : "Vous pouvez consulter mon portfolio détaillé sur [lien]"
4. **Signature email** : Ajoutez le lien en signature

## 🎯 Prochaines étapes suggérées

1. **Ajoutez du contenu réel** : Remplacez tous les placeholders
2. **Créez un PDF de votre CV** : Pour le téléchargement
3. **Ajoutez vos projets** : Avec captures d'écran si possible
4. **Connectez le formulaire** : Via Formspree ou autre service
5. **Optimisez pour le SEO** : Ajoutez des meta descriptions
6. **Testez** : Vérifiez sur différents appareils

## 🆘 Support

Pour toute question sur la personnalisation :
- Modifiez directement le HTML/CSS
- Les commentaires dans le code vous guident
- Structure claire et bien organisée

---

**Bonne chance pour vos candidatures de Master ! 🎓🧠**
