# ☽ Ruqyah Shar'iyya — PWA de Protection Spirituelle

Application web progressive (PWA) installable sur mobile **sans passer par le Play Store ou l'App Store**.

---

## 📁 Structure du projet

```
ruqyah-pwa/
├── index.html        ← Application complète (HTML + CSS + JS en un seul fichier)
├── manifest.json     ← Manifeste PWA (nom, icône, couleurs, mode standalone)
├── sw.js             ← Service Worker (cache offline, stratégie cache-first)
└── icons/
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-120.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png
    ├── icon-192.png
    ├── icon-384.png
    ├── icon-512.png
    └── screenshot-mobile.png
```

---

## 🚀 Déploiement (3 options — toutes gratuites)

### Option 1 — Netlify (recommandé, 2 minutes)

1. Créez un compte sur [netlify.com](https://netlify.com)
2. Glissez-déposez le dossier `ruqyah-pwa/` sur la page d'accueil Netlify
3. ✅ Votre app est en ligne avec HTTPS — l'URL s'affiche immédiatement

### Option 2 — GitHub Pages (gratuit)

```bash
# 1. Créez un repo GitHub nommé "ruqyah-pwa"
# 2. Uploadez tous les fichiers du dossier ruqyah-pwa/
# 3. Settings → Pages → Source: main branch → /root
# 4. URL: https://VOTRE-USERNAME.github.io/ruqyah-pwa/
```

### Option 3 — Vercel (gratuit)

```bash
npm install -g vercel
cd ruqyah-pwa
vercel --prod
# Suivez les instructions → URL générée automatiquement
```

> ⚠️ **HTTPS obligatoire** : Les PWA ne fonctionnent qu'en HTTPS.
> Netlify, GitHub Pages et Vercel le fournissent gratuitement.

---

## 📱 Comment installer l'app sur mobile

### Android (Chrome, Samsung Internet, Edge)
1. Ouvrez l'URL dans le navigateur
2. Une bannière **"Installer l'application"** apparaît automatiquement après 3 secondes
3. Appuyez sur **"Installer"** → l'app s'ajoute à l'écran d'accueil comme une vraie app
4. Elle s'ouvre en plein écran sans barre d'adresse

### iPhone / iPad (Safari uniquement)
1. Ouvrez l'URL dans **Safari** (pas Chrome sur iOS)
2. Une bannière d'instructions apparaît automatiquement
3. Appuyez sur l'icône **Partager** ⬆ en bas
4. Faites défiler → **"Sur l'écran d'accueil"**
5. Appuyez sur **"Ajouter"**

> ℹ️ Sur iOS, seul Safari peut installer des PWA. Chrome iOS ne le supporte pas.

---

## ⚡ Fonctionnalités PWA

| Fonctionnalité | Statut |
|---|---|
| Installation sur écran d'accueil | ✅ |
| Fonctionne hors-ligne | ✅ |
| Plein écran (sans barre navigateur) | ✅ |
| Icône personnalisée | ✅ |
| Splash screen au lancement | ✅ |
| Sauvegarde de progression | ✅ (localStorage) |
| Thème couleur barre système | ✅ (#0A0E1A) |
| Compatible iPhone/iPad | ✅ (Safari) |
| Compatible Android | ✅ (Chrome/Edge/Firefox) |
| Notifications push | 🔧 (infrastructure prête) |

---

## 🔧 Test local avant déploiement

```bash
# Installer un serveur local simple
npm install -g serve

# Lancer l'app
cd ruqyah-pwa
serve -s . -p 3000

# Ouvrir dans Chrome : http://localhost:3000
# DevTools → Application → Service Workers pour vérifier
```

Ou avec Python :
```bash
cd ruqyah-pwa
python3 -m http.server 3000
```

> ⚠️ L'installation PWA ne fonctionne pas via `file://` — utilisez toujours un serveur HTTP.

---

## 🔄 Mise à jour de l'app

Pour mettre à jour le contenu :

1. Modifiez `index.html`
2. Dans `sw.js`, incrémentez la version :
   ```js
   const CACHE_NAME = 'ruqyah-v1.0.1'; // ← changer le numéro
   ```
3. Re-déployez sur votre hébergeur
4. Les utilisateurs reçoivent la mise à jour automatiquement au prochain rechargement

---

## 📊 Score Lighthouse attendu

| Catégorie | Score |
|---|---|
| Performance | 95+ |
| Accessibilité | 90+ |
| Best Practices | 100 |
| PWA | 100 |

---

## 🏗️ Évolutions futures possibles

L'architecture est prête pour :

- **API OpenAI** : remplacer `generateProgram()` par un appel IA
- **Authentification** : Firebase Auth / Supabase
- **Base de données** : Historique des programmes par utilisateur
- **Notifications push** : Rappels quotidiens de prière
- **Mode abonnement** : Stripe integration
- **Multilingue** : Arabe, Anglais (i18n ready)

---

## 📄 Contenu islamique

L'application est basée sur :
- Le Coran (sourates et versets authentiques)
- La Sunna authentique du Prophète ﷺ
- Les enseignements de l'ebook "11 Sourates Pour Se Protéger"

**Aucune pratique interdite** : pas de talismans, magie, chiffres ésotériques.
La protection vient d'Allah seul — la Ruqyah est une cause, pas une fin.

---

*بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ*
