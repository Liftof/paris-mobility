# 🛴 Paris Mobility Map

Application web temps réel pour visualiser la disponibilité de tous les services de mobilité partagée à Paris.

![Version](https://img.shields.io/badge/version-1.0.0--beta-purple)
![License](https://img.shields.io/badge/license-MIT-blue)

## 📍 Description

Paris Mobility Map centralise en temps réel les données de disponibilité de tous les opérateurs de mobilité partagée à Paris sur une seule carte interactive :

- 🛴 **Trottinettes** : Lime, Dott, Voi
- 🛵 **Scooters** : Cooltra
- 🚲 **Vélos** : Vélib' (stations)

## ✨ Fonctionnalités

- **Carte interactive** avec clustering automatique pour gérer 10 000+ véhicules
- **Données temps réel** via GBFS (General Bikeshare Feed Specification)
- **Heatmap de densité** pour analyser la répartition des véhicules
- **Filtres par opérateur** pour afficher/masquer chaque service
- **Géolocalisation** avec calcul automatique des distances
- **Détails complets** : autonomie, type de véhicule, vélos mécaniques/électriques
- **Responsive design** optimisé mobile et desktop
- **Auto-refresh** toutes les 30 secondes

## 🛠 Technologies

- **Leaflet.js** - Cartographie interactive
- **Leaflet.markercluster** - Clustering pour les performances
- **Leaflet.heat** - Visualisation heatmap
- **GBFS API** - Standard de données de mobilité partagée
- **Vanilla JavaScript** - Aucune dépendance framework

## 🚀 Déploiement sur Vercel (1-click)

### Prérequis

- Compte [Vercel](https://vercel.com) (gratuit)
- [Vercel CLI](https://vercel.com/docs/cli) installé (optionnel)

### Option 1 : Déploiement via interface web

1. **Push le projet sur GitHub**
   ```bash
   cd ~/Documents/dev/ParisMobility
   git init
   git add .
   git commit -m "Initial commit"
   gh repo create paris-mobility --public --source=. --push
   ```

2. **Connecter à Vercel**
   - Aller sur [vercel.com/new](https://vercel.com/new)
   - Cliquer sur "Import Git Repository"
   - Sélectionner `paris-mobility`
   - Cliquer sur "Deploy"

3. **C'est tout !** 🎉
   - Votre app sera disponible sur `https://paris-mobility.vercel.app`
   - Vercel détecte automatiquement `index.html` et `vercel.json`

### Option 2 : Déploiement via CLI

```bash
# Installer Vercel CLI (si pas déjà fait)
npm i -g vercel

# Se connecter
vercel login

# Déployer
cd ~/Documents/dev/ParisMobility
vercel

# Pour un déploiement en production
vercel --prod
```

### Configuration automatique

Le fichier `vercel.json` inclut :
- ✅ Routing SPA
- ✅ Security headers (XSS, CSRF protection)
- ✅ Geolocation permissions
- ✅ Cache optimization

## 💻 Développement local

```bash
# Cloner le projet
git clone https://github.com/VOTRE-USERNAME/paris-mobility.git
cd paris-mobility

# Ouvrir avec un serveur local (ex: Live Server sur VS Code)
# Ou utiliser Python
python3 -m http.server 8000

# Ouvrir http://localhost:8000
```

## ⚠️ Limitations connues (Version Beta)

### CORS Proxy
L'application utilise actuellement `corsproxy.io` (service gratuit) pour contourner les restrictions CORS de certaines APIs. Cette solution :
- ✅ Fonctionne pour un MVP/Beta
- ❌ Peut être instable (service gratuit)
- ❌ N'est pas recommandée pour production à grande échelle

**Pour une version production robuste**, il faudrait :
1. Créer un backend serverless (Vercel Functions, Cloudflare Workers)
2. Router les requêtes GBFS via ce backend
3. Implémenter du caching pour réduire les appels API

### Disponibilité des données
- Les APIs GBFS peuvent être temporairement indisponibles
- L'application affiche des notifications en cas d'erreur
- Retry automatique avec exponential backoff (2 tentatives)

## 📊 Sources de données

| Opérateur | Type | API |
|-----------|------|-----|
| Lime | GBFS 2.0 | `data.lime.bike` |
| Dott | GBFS 2.0 | `gbfs.api.ridedott.com` |
| Voi | GBFS 2.0 | `api.voiapp.io` |
| Cooltra | GBFS 3.0 | `maas.zeus.cooltra.com` |
| Vélib' | GBFS 2.0 | `velib-metropole-opendata.smovengo.cloud` |

Toutes les données sont publiques et respectent le standard [GBFS](https://github.com/MobilityData/gbfs).

## 🔄 Mises à jour futures

- [ ] Backend serverless pour CORS
- [ ] Prédictions de disponibilité (ML)
- [ ] Analyse des patterns de mouvement
- [ ] Bookmarks/favoris de lieux
- [ ] Mode sombre
- [ ] Export des données (CSV, JSON)
- [ ] Comparaison de prix (si APIs disponibles)

## 📝 License

MIT License - Libre d'utilisation et modification

## 🤝 Contribution

Les contributions sont bienvenues ! Pour proposer des améliorations :
1. Fork le projet
2. Créer une branche (`git checkout -b feature/AmazingFeature`)
3. Commit les changements (`git commit -m 'Add AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📧 Contact

Créé avec ❤️ pour la communauté Paris

---

**Note** : Cette application n'est pas affiliée aux opérateurs de mobilité. Elle utilise uniquement des APIs publiques GBFS.
