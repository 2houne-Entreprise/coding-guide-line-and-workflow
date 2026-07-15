# 📘 Guide de Développement & Workflow GitHub

> **Bienvenue dans l'équipe !** Ce document est ton guide de référence pour travailler efficacement avec nous. Lis-le attentivement avant de commencer à coder. Il couvre nos conventions de code, notre workflow Git et nos bonnes pratiques au quotidien.

---

## Table des matières

1. [Principes généraux](#1--principes-généraux)
2. [Configuration de l'environnement](#2--configuration-de-lenvironnement)
3. [Conventions de nommage](#3--conventions-de-nommage)
4. [Style de code](#4--style-de-code)
5. [Architecture des branches Git](#5--architecture-des-branches-git)
6. [Trunk-Based Development (TBD)](#6--trunk-based-development-tbd)
7. [Workflow quotidien pas à pas](#7--workflow-quotidien-pas-à-pas)
8. [Pull Requests & Code Review](#8--pull-requests--code-review)
9. [Gestion des conflits](#9--gestion-des-conflits)
10. [Déploiement & branche main](#10--déploiement--branche-main)
11. [Règles d'or de l'équipe](#11--règles-dor-de-léquipe)
12. [FAQ](#12--faq)
13. [Lier un projet existant en production à un nouveau dépôt GitHub](#13--lier-un-projet-existant-en-production-à-un-nouveau-dépôt-github)

---

## 1 — Principes généraux

- **La langue du code est l'anglais.** Tous les noms de variables, fonctions, classes et fichiers sont rédigés **en anglais**.
- **Les commentaires dans le code et les messages de commit sont en français.** Cela facilite la compréhension pour toute l'équipe.
- **La documentation interne (comme ce guide) est en français** pour faciliter la compréhension de toute l'équipe.
- On privilégie un code **lisible, simple et maintenable** plutôt qu'un code "intelligent" difficile à comprendre.
- Chaque développeur est responsable de la qualité de son code **avant** de soumettre une Pull Request.

---

## 2 — Configuration de l'environnement

Avant de commencer, assure-toi d'avoir les outils suivants installés et configurés :

### 2.1 — Outils requis

| Outil | Utilité |
|-------|---------|
| **Git** | Gestion de version |
| **GitHub** | Hébergement du dépôt & collaboration |
| **VS Code** (ou l'IDE de ton choix) | Éditeur de code |
| **Node.js / Python / etc.** | Selon le projet en cours |

### 2.2 — Configuration Git

```bash
# Configure ton identité (utilise le même email que ton compte GitHub)
git config --global user.name "Ton Nom"
git config --global user.email "ton.email@exemple.com"

# Active le rebase par défaut lors d'un pull (recommandé pour TBD)
git config --global pull.rebase true
```

### 2.3 — Cloner le projet

```bash
git clone <url-du-repo>
cd <nom-du-repo>

# Bascule immédiatement sur la branche develop
git checkout develop
```

> ⚠️ **Important :** Tu ne travailles **jamais** directement sur `main` ni sur `develop`. Tu crées toujours une branche courte à partir de `develop`.

---

## 3 — Conventions de nommage

### 3.1 — Variables et fonctions → `camelCase`

Toutes les variables et fonctions sont nommées en **camelCase** et **en anglais**.

```javascript
// ✅ Bon
let userName = "Alice";
let isLoggedIn = true;
let itemCount = 42;

function getUserProfile() { ... }
function calculateTotalPrice(items) { ... }
function handleFormSubmit(event) { ... }

// ❌ Mauvais — PascalCase pour une variable
let UserName = "Alice";

// ❌ Mauvais — snake_case
let user_name = "Alice";

// ❌ Mauvais — français
let nomUtilisateur = "Alice";
let estConnecte = true;
```

### 3.2 — Classes et composants → `PascalCase`

```javascript
// ✅ Bon
class UserService { ... }
class PaymentController { ... }

// Composants (React, Vue, etc.)
function NavigationBar() { ... }
function UserProfileCard() { ... }
```

### 3.3 — Constantes globales → `UPPER_SNAKE_CASE`

```javascript
// ✅ Bon
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = "https://api.exemple.com";
const DEFAULT_TIMEOUT_MS = 5000;
```

### 3.4 — Fichiers et dossiers

| Type | Convention | Exemple |
|------|-----------|---------|
| Composants / Classes | `PascalCase` | `UserProfile.jsx`, `OrderService.ts` |
| Utilitaires / helpers | `camelCase` | `formatDate.js`, `apiClient.ts` |
| Fichiers de config | `kebab-case` ou convention de l'outil | `eslint-config.js`, `.prettierrc` |

### 3.5 — Récapitulatif rapide

| Élément | Convention | Langue | Exemple |
|---------|-----------|--------|---------|
| Variables | `camelCase` | 🇬🇧 Anglais | `userData` |
| Fonctions | `camelCase` | 🇬🇧 Anglais | `fetchUserList()` |
| Classes | `PascalCase` | 🇬🇧 Anglais | `OrderManager` |
| Constantes | `UPPER_SNAKE_CASE` | 🇬🇧 Anglais | `MAX_ITEMS` |
| Branches Git | `kebab-case` | 🇬🇧 Anglais | `feature/add-login-page` |
| Commits | Phrase courte | �🇷 Français | `fix: correction du pointeur null dans l'auth` |

---

## 4 — Style de code

### 4.1 — Règles générales

- **Indentation :** 2 ou 4 espaces (selon le projet — vérifie le fichier `.editorconfig` ou `.prettierrc`). **Pas de tabulations.**
- **Longueur de ligne :** Maximum **100–120 caractères** par ligne.
- **Points-virgules :** Selon la convention du projet (reste cohérent).
- **Guillemets :** Simples (`'`) ou doubles (`"`) — défini dans la config du projet.

### 4.2 — Bonnes pratiques

```javascript
// ✅ Une fonction = une responsabilité
function validateEmail(email) {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

// ✅ Noms descriptifs — on comprend le but sans lire le corps
function calculateShippingCost(weight, destination) { ... }

// ❌ Noms vagues
function process(d) { ... }
function doStuff(x, y) { ... }
```

### 4.3 — Commentaires

- Commente **le pourquoi**, pas **le quoi**. Le code doit être lisible par lui-même.
- Les commentaires sont rédigés **en français**.

```javascript
// ✅ Bon — explique pourquoi
// On attend 3 secondes car l'API externe a un rate limiting
await delay(3000);

// ❌ Mauvais — décrit ce que le code fait déjà
// Met le compteur à 0
let count = 0;
```

---

## 5 — Architecture des branches Git

Notre dépôt repose sur **deux branches principales permanentes** :

```
main          ← Code en production (stable, déployé)
  │
develop       ← Branche d'intégration (reçoit toutes les features)
  │
  ├── feature/add-user-auth        ← Branches courtes (éphémères)
  ├── fix/resolve-cart-bug
  └── chore/update-dependencies
```

### 5.1 — Rôle de chaque branche

| Branche | Rôle | Qui peut y pousser ? |
|---------|------|---------------------|
| `main` | Code **en production**. Toujours stable et déployable. | ⛔ Personne directement. Uniquement via merge depuis `develop` après validation. |
| `develop` | Branche d'**intégration**. C'est ici que toutes les branches de travail sont fusionnées. | ⛔ Personne directement. Uniquement via Pull Request. |
| `feature/*`, `fix/*`, `chore/*` | Branches de **travail courtes** créées à partir de `develop`. | ✅ Le développeur assigné. |

### 5.2 — Nommage des branches

Format : `<type>/<description-courte-en-anglais>`

| Préfixe | Utilisation | Exemple |
|---------|------------|---------|
| `feature/` | Nouvelle fonctionnalité | `feature/add-login-page` |
| `fix/` | Correction de bug | `fix/resolve-payment-error` |
| `chore/` | Maintenance, refactoring, config | `chore/update-eslint-config` |
| `hotfix/` | Correction urgente en production | `hotfix/fix-critical-crash` |
| `docs/` | Documentation uniquement | `docs/update-api-readme` |

---

## 6 — Trunk-Based Development (TBD)

Nous utilisons le **Trunk-Based Development**, une approche où :

### 6.1 — Principes clés

1. **`develop` est notre "trunk"** (tronc principal d'intégration).
2. **Les branches de travail sont courtes** — elles vivent **1 à 3 jours maximum**. Plus c'est court, mieux c'est.
3. **On intègre fréquemment** — au moins une fois par jour, pousse tes changements et ouvre une PR.
4. **Petites Pull Requests** — une PR devrait contenir **une seule fonctionnalité** ou **un seul fix** logique. Pas de PR monstre de 50 fichiers.
5. **On reste synchronisé** — récupère régulièrement les changements de `develop` dans ta branche pour éviter les gros conflits.

### 6.2 — Pourquoi TBD ?

| Avantage | Explication |
|----------|------------|
| ✅ Moins de conflits | Les branches courtes divergent peu de `develop` |
| ✅ Intégration continue | Le code est validé en permanence |
| ✅ Feedback rapide | Les problèmes sont détectés tôt via les code reviews |
| ✅ Déploiement simplifié | `develop` est toujours proche d'un état déployable |

### 6.3 — Ce qu'il ne faut PAS faire

- ❌ **Garder une branche ouverte pendant des semaines** — c'est la source principale de conflits.
- ❌ **Travailler directement sur `develop` ou `main`** — toujours passer par une branche + PR.
- ❌ **Faire des PR énormes** — découpe ton travail en petites étapes.
- ❌ **Ignorer les reviews** — ne fusionne jamais ta propre PR sans approbation.

---

## 7 — Workflow quotidien pas à pas

Voici le processus complet, **de la création de ta branche jusqu'au merge** :

### Étape 1 : Mets à jour `develop`

```bash
git checkout develop
git pull origin develop
```

### Étape 2 : Crée ta branche de travail

```bash
git checkout -b feature/add-search-bar
```

### Étape 3 : Code et commite régulièrement

```bash
# Travaille sur ton code...

# Ajoute tes fichiers modifiés
git add .

# Commite avec un message clair en français
git commit -m "feat: ajout du composant barre de recherche avec logique de filtrage"
```

#### Convention de messages de commit

Nous suivons le format **[Conventional Commits](https://www.conventionalcommits.org/fr/)** :

> 📎 Pour plus de détails, consulte la spécification officielle : [https://www.conventionalcommits.org](https://www.conventionalcommits.org/fr/)

```
<type>: <description courte en français>
```

| Type | Utilisation |
|------|------------|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `refactor` | Refactoring sans changement fonctionnel |
| `style` | Mise en forme (espaces, virgules, etc.) |
| `docs` | Documentation |
| `test` | Ajout ou modification de tests |
| `chore` | Maintenance (dépendances, config, CI) |

**Exemples :**

```bash
git commit -m "feat: ajout du formulaire d'inscription utilisateur"
git commit -m "fix: correction du pointeur null dans le service de paiement"
git commit -m "refactor: extraction de la logique de validation dans un helper"
git commit -m "docs: mise à jour de la documentation des endpoints API"
git commit -m "chore: mise à jour d'axios vers v1.6.0"
```

### Étape 4 : Reste synchronisé avec `develop`

Fais-le **au moins une fois par jour** (ou avant de pousser) :

```bash
# Récupère les derniers changements de develop
git fetch origin develop

# Rebase ta branche sur develop (évite les commits de merge inutiles)
git rebase origin/develop
```

> 💡 **Pourquoi `rebase` plutôt que `merge` ?** Le rebase garde un historique linéaire et propre. C'est la pratique recommandée en Trunk-Based Development.

Si des conflits apparaissent pendant le rebase :

```bash
# 1. Résous les conflits dans ton éditeur
# 2. Marque les fichiers comme résolus
git add <fichier-résolu>

# 3. Continue le rebase
git rebase --continue
```

### Étape 5 : Pousse ta branche sur GitHub

```bash
git push origin feature/add-search-bar
```

Si tu as fait un rebase et que ta branche était déjà poussée :

```bash
git push origin feature/add-search-bar --force-with-lease
```

> ⚠️ Utilise `--force-with-lease` (et **jamais** `--force`) — cela protège contre l'écrasement du travail d'un collègue.

### Étape 6 : Ouvre une Pull Request sur GitHub

1. Va sur GitHub → ton dépôt → **Pull Requests** → **New Pull Request**
2. **Base :** `develop` ← **Compare :** `feature/add-search-bar`
3. Remplis le titre et la description (voir section suivante)
4. Assigne un ou plusieurs **reviewers**
5. Ajoute les **labels** appropriés si disponible

### Étape 7 : Code Review & Merge

1. Attends l'approbation d'au moins **un reviewer**.
2. Corrige les remarques si nécessaire (pousse de nouveaux commits sur ta branche).
3. Une fois approuvé, **merge via GitHub** (utilise **"Squash and Merge"** ou **"Rebase and Merge"** selon la convention du projet).
4. **Supprime ta branche** après le merge (GitHub propose l'option automatiquement).

---

## 8 — Pull Requests & Code Review

### 8.1 — Règles pour une bonne PR

| Règle | Détail |
|-------|--------|
| **Petite et ciblée** | Une PR = une fonctionnalité ou un fix. Pas de mélange. |
| **Titre clair** | Utilise le format Conventional Commits : `feat: add user login page` |
| **Description complète** | Explique **quoi**, **pourquoi**, et **comment tester**. |
| **Pas de code mort** | Supprime les `console.log`, le code commenté, les imports inutiles. |
| **Tests inclus** | Si tu ajoutes une feature, ajoute les tests correspondants. |

### 8.2 — Template de description de PR

```markdown
## Description
Brève description de ce que fait cette PR.

## Type de changement
- [ ] Nouvelle fonctionnalité (feature)
- [ ] Correction de bug (fix)
- [ ] Refactoring
- [ ] Documentation
- [ ] Autre : ___

## Comment tester
1. Étape 1...
2. Étape 2...
3. Résultat attendu...

## Captures d'écran (si applicable)

## Checklist
- [ ] Mon code suit les conventions de nommage de l'équipe
- [ ] J'ai testé mes changements localement
- [ ] J'ai ajouté/mis à jour les tests nécessaires
- [ ] Il n'y a pas de console.log ou code de debug restant
- [ ] Ma branche est à jour avec develop
```

### 8.3 — En tant que reviewer

- Sois **constructif et bienveillant**. On review le code, pas la personne.
- Vérifie : la logique, le nommage, les edge cases, la sécurité, la performance.
- Si tu ne comprends pas un bout de code, **demande une explication** — c'est probablement un signe que le code n'est pas assez clair.
- Approuve ✅ quand c'est bon. Demande des changements 🔄 si nécessaire.

---

## 9 — Gestion des conflits

Les conflits arrivent. Voici comment les gérer proprement :

### 9.1 — Prévention

- **Synchronise-toi souvent** avec `develop` (`git rebase origin/develop`).
- **Branches courtes** = moins de divergence = moins de conflits.
- **Communique** avec l'équipe si tu travailles sur les mêmes fichiers.

### 9.2 — Résolution

```bash
# 1. Pendant un rebase, Git te signale les conflits
# 2. Ouvre les fichiers marqués et cherche les marqueurs de conflit :

// Ton code
const timeout = 5000;

# 3. Choisis la bonne version (ou combine les deux) et supprime les marqueurs
const timeout = 5000;

# 4. Marque comme résolu et continue
git add <fichier>
git rebase --continue
```

> 🆘 **En cas de doute**, demande de l'aide à l'équipe. Ne résous jamais un conflit que tu ne comprends pas en choisissant au hasard.

---

## 10 — Déploiement & branche `main`

### 10.1 — Processus de mise en production

```
develop (stable, testé) → Pull Request → main (production)
```

1. Quand `develop` est **stable et prêt pour la production**, un responsable crée une **PR de `develop` vers `main`**.
2. Cette PR est **reviewée et approuvée** par au moins un lead/senior.
3. Après le merge dans `main`, un **tag de version** est créé :

```bash
git tag -a v1.2.0 -m "Release v1.2.0 - Ajout de l'authentification utilisateur"
git push origin v1.2.0
```

### 10.2 — Hotfix en production

Si un bug critique est détecté en production :

```bash
# 1. Crée une branche hotfix depuis main
git checkout main
git pull origin main
git checkout -b hotfix/fix-critical-crash

# 2. Corrige le bug, commite
git commit -m "hotfix: correction du crash critique sur la page de connexion"

# 3. Ouvre une PR vers main ET une PR vers develop
# (pour que le fix soit présent dans les deux branches)
```

---

## 11 — Règles d'or de l'équipe

| # | Règle |
|---|-------|
| 1 | 🇬🇧 **Nommage (variables, fonctions, classes) toujours en anglais** |
| 2 | 🐫 **Variables et fonctions en `camelCase`** |
| 3 | 🌿 **Jamais de commit direct sur `main` ou `develop`** |
| 4 | ⏱️ **Branches de travail courtes (1–3 jours max)** |
| 5 | 🔄 **Synchronise ta branche avec `develop` tous les jours** |
| 6 | 📝 **Commentaires et messages de commit en français, format Conventional Commits** |
| 7 | 👀 **Toute PR doit être reviewée avant merge** |
| 8 | 🧹 **Supprime ta branche après le merge** |
| 9 | 🧪 **Teste ton code avant de pousser** |
| 10 | 🤝 **Communique avec l'équipe en cas de doute** |

---

## 12 — FAQ

### Je viens de rejoindre l'équipe, par où je commence ?

1. Clone le dépôt
2. Bascule sur `develop`
3. Installe les dépendances du projet
4. Lis ce guide en entier
5. Crée ta première branche et commence à coder !

### Je me suis trompé de branche, j'ai commité sur `develop` directement. Que faire ?

```bash
# Si tu n'as pas encore poussé :
git reset HEAD~1          # Annule le dernier commit (garde les fichiers)
git checkout -b feature/ma-feature
git commit -m "feat: mon changement"
```

### Mon rebase a tout cassé, au secours !

```bash
# Annule le rebase en cours
git rebase --abort
# Tu retrouves l'état d'avant le rebase
```

### Quand est-ce que je dois créer une nouvelle branche ?

**À chaque nouvelle tâche.** Même pour un petit fix. Une branche = une tâche = une PR.

### Puis-je utiliser `git merge` au lieu de `git rebase` ?

On préfère `rebase` pour garder un historique propre. Si tu n'es pas à l'aise avec le rebase, demande de l'aide — on t'accompagnera.

---

## 13 — Lier un projet existant en production à un nouveau dépôt GitHub

Tu as un projet déjà en production (sur un serveur, un VPS, etc.) et tu veux maintenant le versionner avec Git et le pousser sur un **nouveau dépôt GitHub**. Voici la marche à suivre complète.

### 13.1 — Initialiser Git dans le projet existant

```bash
# 1. Positionne-toi dans le dossier racine du projet en production
cd /chemin/vers/ton/projet

# 2. Initialise un dépôt Git local
git init

# 3. Crée un fichier .gitignore adapté à ton projet
# (node_modules/, .env, __pycache__/, etc.)
# Assure-toi de ne jamais versionner les fichiers sensibles (clés, mots de passe, .env)

# 4. Ajoute tous les fichiers du projet
git add .

# 5. Fais le premier commit
git commit -m "feat: import initial du projet existant en production"
```

### 13.2 — Créer le dépôt sur GitHub et le lier

1. Va sur **GitHub** → **New repository**
2. Donne un nom au dépôt, choisis **Private** ou **Public** selon le besoin
3. **Ne coche aucune option** (pas de README, pas de .gitignore, pas de licence) — ton projet contient déjà des fichiers

```bash
# 6. Ajoute le dépôt GitHub comme remote
git remote add origin https://github.com/ton-organisation/ton-repo.git

# 7. Renomme la branche par défaut en main (si nécessaire)
git branch -M main

# 8. Pousse le code vers GitHub
git push -u origin main
```

> ✅ À ce stade, ton projet en production est versionné et hébergé sur GitHub.

### 13.3 — Mettre en place la branche `develop`

Conformément à notre workflow (voir [section 5](#5--architecture-des-branches-git)), crée immédiatement la branche `develop` :

```bash
# Crée la branche develop à partir de main
git checkout -b develop
git push -u origin develop
```

À partir de maintenant, tout le développement passe par `develop` via des branches courtes et des Pull Requests, comme décrit dans ce guide.

### 13.4 — Synchroniser les modifications Git vers la production

Une fois que des modifications sont mergées dans `main` (via une PR depuis `develop`), il faut les déployer sur le serveur de production.

#### Option A — Déploiement manuel (pull depuis le serveur)

Connecte-toi au serveur de production et récupère les derniers changements :

```bash
# Sur le serveur de production
cd /chemin/vers/ton/projet

# Récupère et applique les derniers changements de main
git pull origin main
```

Si le projet nécessite des étapes supplémentaires après le pull :

```bash
# Exemples selon le type de projet :

# Node.js
npm install
npm run build
pm2 restart app   # ou: systemctl restart mon-service

# Python / Django
pip install -r requirements.txt
python manage.py migrate
systemctl restart mon-service

# PHP / Laravel
composer install --no-dev
php artisan migrate --force
```

#### Option B — Script de déploiement automatisé

Crée un script `deploy.sh` sur le serveur pour automatiser les étapes :

```bash
#!/bin/bash
# deploy.sh — Script de déploiement depuis main

set -e  # Arrête le script en cas d'erreur

PROJECT_DIR="/chemin/vers/ton/projet"

cd "$PROJECT_DIR"

echo "📥 Récupération des derniers changements..."
git pull origin main

echo "📦 Installation des dépendances..."
npm install --production   # Adapte selon ton projet

echo "🔨 Build du projet..."
npm run build              # Adapte selon ton projet

echo "🔄 Redémarrage du service..."
pm2 restart app            # Adapte selon ton projet

echo "✅ Déploiement terminé !"
```

```bash
# Rends le script exécutable
chmod +x deploy.sh

# Lance le déploiement
./deploy.sh
```

#### Option C — Déploiement automatique via GitHub Actions (CI/CD)

Pour un déploiement entièrement automatisé à chaque merge dans `main`, configure un workflow GitHub Actions :

```yaml
# .github/workflows/deploy.yml
name: Déploiement en production

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Déployer sur le serveur
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /chemin/vers/ton/projet
            git pull origin main
            npm install --production
            npm run build
            pm2 restart app
```

> ⚠️ **Important :** Stocke les informations sensibles (host, user, clé SSH) dans les **Secrets** du dépôt GitHub (`Settings → Secrets and variables → Actions`). Ne les mets **jamais** en dur dans le fichier YAML.

### 13.5 — Récapitulatif du flux complet

```
┌─────────────────────────────────────────────────────────────┐
│  Développeur local                                          │
│                                                             │
│  feature/ma-feature → PR → develop → PR → main              │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │  git push (merge dans main)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  GitHub (dépôt distant)                                     │
│  Branche main mise à jour                                   │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │  Déploiement (manuel, script ou CI/CD)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│  Serveur de production                                      │
│  git pull origin main + build + restart service             │
└─────────────────────────────────────────────────────────────┘
```

### 13.6 — Bonnes pratiques

| # | Règle |
|---|-------|
| 1 | 🔒 **Ne versionne jamais les fichiers sensibles** (`.env`, clés API, certificats). Utilise `.gitignore`. |
| 2 | 🚫 **Ne fais jamais de modifications directement sur le serveur de production.** Tout passe par Git. |
| 3 | 🏷️ **Crée un tag de version** à chaque déploiement en production (voir [section 10](#10--déploiement--branche-main)). |
| 4 | 🧪 **Teste sur `develop`** avant de merger dans `main`. |
| 5 | 🔄 **Automatise le déploiement** dès que possible avec un script ou GitHub Actions. |
| 6 | 📋 **Documente la procédure de déploiement** spécifique à ton projet dans un fichier `DEPLOY.md`. |

---

> 📌 **Ce guide est un document vivant.** Si tu as des suggestions d'amélioration, ouvre une PR pour le mettre à jour !

sidaty