# ⛩️ SHINKEN — 真剣

> *"Ton savoir est ton arme. Ta culture est ton pouvoir."*

Application mobile de quiz compétitif anime — Android & iOS.

---

## 📋 TABLE DES MATIÈRES

1. [Vue d'ensemble](#vue-densemble)
2. [Stack technique](#stack-technique)
3. [Structure du projet](#structure-du-projet)
4. [Installation](#installation)
5. [Variables d'environnement](#variables-denvironnement)
6. [Lancement local](#lancement-local)
7. [Déploiement](#déploiement)
8. [GitHub Actions — Build APK/IPA](#github-actions)
9. [Admin Panel](#admin-panel)
10. [Système de jeu](#système-de-jeu)
11. [API Reference](#api-reference)
12. [Socket Events](#socket-events)

---

## 🎯 Vue d'ensemble

SHINKEN est un écosystème compétitif anime complet :

- ⚔️ **Duels 1v1** avec phase de BAN et Surge Mode
- 💥 **Battle Royale** 50 joueurs
- 🏯 **Clans** avec Clan Wars hebdomadaires
- 🌍 **Tournois** Local / Régional / Mondial
- 🔴 **Match Live** avec cadeaux, chat, prédictions
- 🤖 **Sensei AI** (Claude API) — questions adaptatives + mode débat
- 🩸 **Système KI** — progression persistante
- 🛍️ **Shop** — cosmétiques, Battle Pass, Ryū Coins
- 👑 **Admin Panel** intégré

---

## 🛠️ Stack technique

| Couche | Technologie |
|--------|-------------|
| Mobile | React Native (Expo ~51) |
| Backend | Node.js + Express |
| Temps réel | Socket.io |
| Base de données | MongoDB Atlas |
| Auth | Firebase Authentication |
| IA | Anthropic Claude API |
| Live stream | Agora.io |
| Paiements | Stripe + RevenueCat |
| CI/CD | GitHub Actions + EAS Build |
| Hébergement | Render.com (backend) |

---

## 📁 Structure du projet

```
shinken/
├── mobile/                     ← React Native (Expo)
│   ├── App.js                  ← Entry point
│   ├── app.json                ← Config Expo
│   ├── src/
│   │   ├── screens/
│   │   │   ├── Auth/           ← Onboarding, Login, Register
│   │   │   ├── Home/           ← HomeScreen
│   │   │   ├── Duel/           ← Duel, BanPhase, Result, BattleRoyale
│   │   │   ├── Clan/           ← ClanHome, ClanCreate, ClanWar
│   │   │   ├── Tournament/     ← TournamentList, Bracket
│   │   │   ├── Live/           ← LiveStream (chat+cadeaux+vote)
│   │   │   ├── Profile/        ← Profile, stats, rangs
│   │   │   ├── Shop/           ← Shop, BattlePass
│   │   │   ├── Ranking/        ← Leaderboard
│   │   │   ├── Training/       ← Sensei AI Training
│   │   │   └── Admin/          ← Dashboard, Users, Questions, Tournaments, Live
│   │   ├── context/            ← Auth, Lang, Game contexts
│   │   ├── services/           ← api.js, socket.js
│   │   ├── navigation/         ← AppNavigator
│   │   ├── constants/          ← colors, ranks, gifts
│   │   └── i18n/               ← fr.json, en.json
│   └── package.json
│
├── backend/                    ← Node.js + Express
│   ├── src/
│   │   ├── models/             ← User, Clan, Question, Duel, Tournament, LiveMatch, Season
│   │   ├── routes/             ← auth, duel, clan, tournament, live, questions, admin
│   │   ├── services/           ← ki, matchmaking, sensei AI, bracket
│   │   ├── socket/             ← duel.socket, live.socket
│   │   ├── middleware/         ← auth, admin, anticheat
│   │   ├── jobs/               ← inactivity, season, tournament (cron)
│   │   └── app.js              ← Entry point
│   ├── tests/                  ← auth, ki, duel, clan, tournament, live, anticheat
│   └── .env.example
│
└── .github/workflows/
    ├── build-android.yml       ← APK automatique
    ├── build-ios.yml           ← IPA automatique
    └── backend-deploy.yml      ← Deploy Render
```

---

## ⚡ Installation

### Prérequis

- Node.js v20+
- npm v10+
- Expo CLI (`npm install -g expo-cli`)
- EAS CLI (`npm install -g eas-cli`)
- Compte MongoDB Atlas
- Compte Firebase
- Compte Expo (eas.json)

### Clone

```bash
git clone https://github.com/TON_USERNAME/shinken.git
cd shinken
```

### Backend

```bash
cd backend
cp .env.example .env
# Remplis les variables dans .env
npm install
npm start
```

### Mobile

```bash
cd mobile
npm install
npx expo start
```

---

## 🔐 Variables d'environnement

Copie `backend/.env.example` → `backend/.env` et remplis :

```env
# MongoDB
MONGODB_URI=mongodb+srv://user:password@cluster.mongodb.net/shinken

# Firebase Admin SDK
FIREBASE_PROJECT_ID=shinken-app
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk@shinken-app.iam.gserviceaccount.com

# JWT
JWT_SECRET=shinken_super_secret_jwt_2024

# Anthropic (Sensei AI)
ANTHROPIC_API_KEY=sk-ant-...

# Agora (Live stream)
AGORA_APP_ID=your_agora_app_id
AGORA_APP_CERTIFICATE=your_agora_certificate

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# RevenueCat (mobile IAP)
REVENUECAT_API_KEY=your_revenuecat_key

# Admin
ADMIN_EMAIL=inconnuboy39@gmail.com
ADMIN_PASSWORD=Shinken@Admin2024!

# Server
PORT=3000
NODE_ENV=production
CLIENT_URL=http://localhost:19006
```

### Mobile — variables Expo

Dans `mobile/app.json` → `expo.extra` :

```json
{
  "extra": {
    "API_URL": "https://shinken-backend.onrender.com",
    "SOCKET_URL": "https://shinken-backend.onrender.com"
  }
}
```

Ou crée `mobile/.env` :

```env
EXPO_PUBLIC_API_URL=https://shinken-backend.onrender.com
EXPO_PUBLIC_SOCKET_URL=https://shinken-backend.onrender.com
```

---

## 🚀 Lancement local

### Backend

```bash
cd backend
npm run dev           # Nodemon hot-reload
# ou
npm start             # Production
```

Vérification : `http://localhost:3000/health`

```json
{ "status": "ok", "app": "SHINKEN", "version": "1.0.0" }
```

### Mobile

```bash
cd mobile
npx expo start        # QR Code → Expo Go app
npx expo start --android   # Émulateur Android
npx expo start --ios       # Simulateur iOS (Mac requis)
```

### Tests backend

```bash
cd backend
npm test
```

Résultats attendus :
```
PASS tests/auth.test.js
PASS tests/ki.test.js
PASS tests/duel.test.js
PASS tests/clan.test.js
PASS tests/tournament.test.js
PASS tests/live.test.js
PASS tests/anticheat.test.js
Test Suites: 7 passed
```

---

## 🌐 Déploiement

### Backend → Render.com

1. Crée un compte sur [render.com](https://render.com)
2. New → Web Service → Connect GitHub repo
3. Config :
   - **Root Directory** : `backend`
   - **Build Command** : `npm install`
   - **Start Command** : `node src/app.js`
   - **Environment** : Node
4. Ajoute toutes les variables d'environnement dans Render Dashboard
5. Deploy → note l'URL (ex: `https://shinken-backend.onrender.com`)

### MongoDB Atlas

1. Crée un cluster sur [mongodb.com/atlas](https://mongodb.com/atlas)
2. Network Access → Allow `0.0.0.0/0`
3. Database Access → Create user
4. Connect → Connection string → colle dans `MONGODB_URI`

### Firebase

1. [console.firebase.google.com](https://console.firebase.google.com)
2. Nouveau projet → Authentication → Enable Email/Password
3. Project Settings → Service Accounts → Generate new private key
4. Copie les valeurs dans `.env`

---

## 📱 GitHub Actions — Build APK/IPA

### Setup secrets GitHub

Dans ton repo → Settings → Secrets → Actions :

| Secret | Description |
|--------|-------------|
| `EXPO_TOKEN` | Token Expo (expo.dev → Account → Access Tokens) |
| `APPLE_ID` | Ton Apple ID email |
| `APPLE_TEAM_ID` | Team ID Apple Developer |
| `RENDER_API_KEY` | Render API Key |
| `RENDER_SERVICE_ID` | ID du service Render |

### EAS Build — eas.json

Crée `mobile/eas.json` :

```json
{
  "cli": { "version": ">= 5.0.0" },
  "build": {
    "preview": {
      "android": { "buildType": "apk" },
      "ios": { "simulator": false }
    },
    "production": {
      "android": { "buildType": "app-bundle" },
      "ios": {}
    }
  },
  "submit": {
    "production": {}
  }
}
```

### Déclencher un build

```bash
# Push sur main → build automatique
git add .
git commit -m "feat: new update"
git push origin main

# Ou manuellement
cd mobile
eas build --platform android --profile preview
eas build --platform ios --profile preview
```

L'APK est téléchargeable dans :
- GitHub Actions → Artifacts → `shinken-android-apk`
- Ou directement sur [expo.dev/builds](https://expo.dev/builds)

---

## 👑 Admin Panel

**Compte admin :**
- Email : `inconnuboy39@gmail.com`
- Mot de passe : `Shinken@Admin2024!`

L'admin panel est accessible dans l'app en bas du profil.

### Fonctionnalités admin :

| Section | Actions |
|---------|---------|
| **Dashboard** | Stats globales, top joueurs |
| **Users** | Chercher, bannir, clear flag anticheat, donner RC |
| **Questions** | Valider/rejeter questions IA, générer via Sensei AI |
| **Tournaments** | Créer tournois, générer brackets |
| **Live** | Créer match live, démarrer/terminer |

---

## 🎮 Système de jeu

### Rangs (basés sur KI total)

| Rang | KI requis | Icône |
|------|-----------|-------|
| MUNOU | 0 | 🪨 |
| GENIN | 500 | 🥋 |
| CHUNIN | 2 000 | ⚔️ |
| JONIN | 5 000 | 🗡️ |
| KAGE | 10 000 | 🔥 |
| AKATSUKI | 20 000 | 👁️ |
| RYŪKEN | 40 000 | 🐉 |
| SHINKEN | 75 000 | ⛩️ |

### Gains KI

| Action | KI |
|--------|----|
| Bonne réponse < 5s | +15 |
| Bonne réponse | +10 |
| Victoire duel | +50 |
| Victoire parfaite | +100 |
| Clan War | +30 |
| Connexion quotidienne | +20 |
| Streak 7 jours | +200 |
| Cadeau Live reçu | variable |

### Cadeaux Live

| Cadeau | Prix | KI donné | Effet |
|--------|------|----------|-------|
| 🌸 Sakura | 5 RC | +2 | Pétales |
| ⚡ Éclair | 15 RC | 0 | Foudre |
| 🔥 Flamme | 30 RC | +5 | Explosion |
| 🐉 Ryū | 100 RC | +15 | Dragon + notif globale |
| ⛩️ Shinken | 500 RC | +50 | Cinématique 5s |
| 👑 Daimyo | 1000 RC | +100 | Pause match 3s + nom en or |

> 20% des RC cadeaux → Prize Pool du tournoi

---

## 📡 API Reference

### Auth
```
POST /api/auth/register    { uid, email, username, aura, language }
GET  /api/auth/me
PATCH /api/auth/language   { language }
```

### Duels
```
POST /api/duels/create     { player2Id, type }
POST /api/duels/:id/ban    { category }
POST /api/duels/:id/answers { answers[] }
GET  /api/duels/:id
```

### Clans
```
POST /api/clans/create     { name, tag, description, colors }
POST /api/clans/:id/join
POST /api/clans/leave
GET  /api/clans/:id
GET  /api/clans
POST /api/clans/treasury/add { amount }
```

### Tournois
```
GET  /api/tournaments
GET  /api/tournaments/:id
POST /api/tournaments/:id/register
POST /api/tournaments/admin/create  [ADMIN]
POST /api/tournaments/:id/bracket   [ADMIN]
```

### Live
```
GET  /api/live/:id
POST /api/live/:id/gift    { giftType, recipientId?, recipientClanId? }
POST /api/live/:id/predict { predictedWinner, kiStaked }
POST /api/live/:id/vote    { category }
POST /api/live/admin/create         [ADMIN]
PATCH /api/live/admin/:id/status    [ADMIN]
```

### Questions
```
GET  /api/questions        ?soul=&difficulty=&anime=&limit=
PATCH /api/questions/:id/stats { correct }
POST /api/questions/admin  [ADMIN]
POST /api/questions/admin/generate [ADMIN] { anime, soul, difficulty }
PATCH /api/questions/admin/:id/validate    [ADMIN]
```

### Admin
```
GET  /api/admin/dashboard
GET  /api/admin/users      ?search=&flagged=&page=
PATCH /api/admin/users/:id/ban        { ban }
PATCH /api/admin/users/:id/clearflag
POST /api/admin/users/:id/coins       { amount }
GET  /api/admin/questions/pending
```

---

## 🔌 Socket Events

### Namespace `/duel`

| Event | Payload | Direction |
|-------|---------|-----------|
| `duel:join` | `{ duelId, userId }` | Client → Server |
| `duel:ban_selected` | `{ duelId, userId, category }` | Client → Server |
| `duel:answer` | `{ duelId, userId, questionIndex, answer, time_ms, correct }` | Client → Server |
| `duel:shield_used` | `{ duelId, userId }` | Client → Server |
| `duel:player_joined` | `{ userId }` | Server → Client |
| `duel:ban_confirmed` | `{ userId, category }` | Server → Client |
| `duel:surge_activated` | `{ userId }` | Server → Client |
| `duel:answer_received` | `{ userId, questionIndex, correct }` | Server → Client |
| `duel:result` | `{ winner }` | Server → Client |

### Namespace `/live`

| Event | Payload | Direction |
|-------|---------|-----------|
| `live:join` | `{ matchId, userId, username }` | Client → Server |
| `live:leave` | `{ matchId, userId }` | Client → Server |
| `live:chat_message` | `{ matchId, userId, username, message }` | Client → Server |
| `live:gift_sent` | `{ matchId, gift, sender, globalNotif }` | Client → Server |
| `live:vote_cast` | `{ matchId, category }` | Client → Server |
| `live:score_update` | `{ scores, currentManche }` | Server → Client |
| `live:gift_received` | `{ gift, sender, recipient }` | Server → Client |
| `live:global_gift_notification` | `{ sender, gift, matchId }` | Server → All |
| `live:spectator_count` | `{ count }` | Server → Client |
| `live:manche_start` | `{ manche, type }` | Server → Client |
| `live:match_end` | `{ winner, scores }` | Server → Client |
| `live:pause` | `{ reason, duration }` | Server → Client |

---

## 🗓️ Calendrier saisonnier

```
SAISON (90 jours)
├── Semaines 1-8    → Qualifications + Clan Wars
├── Semaines 9-10   → Inscriptions Tournoi Mondial
├── Semaine 11      → Phase de Groupes (live)
├── Semaine 12      → Quarts + Demis (live)
└── Semaine 13      → GRANDE FINALE (live mondial)
```

Thèmes des saisons : Shōnen → Isekai → Seinen → Dark → Fantasy → Mecha → ...

---

## 🔧 Scripts utiles

```bash
# Backend
npm run dev          # Hot reload
npm start            # Production
npm test             # Jest tests

# Mobile
npx expo start       # Dev server
npx expo start --android
npx expo start --ios
eas build --platform android --profile preview
eas build --platform ios --profile preview

# Reset cache
npx expo start --clear
```

---

## 📊 Modèle économique

| Source | Détail |
|--------|--------|
| Battle Pass | 4,99€ / saison |
| Ryū Coins | 0,99€ → 49,99€ |
| Cadeaux Live | Variable — 20% → prize pool |
| Tournois Premium | Entry fee redistribué |
| Cosmétiques | Auras, Avatars, Banners |

> ⚠️ AUCUN élément payant n'affecte les questions, les réponses ou les résultats des duels. Le skill reste 100% réel.

---

## 🐛 Dépannage

### MongoDB connection refused
```bash
# Vérifie que MONGODB_URI est correct
# Vérifie Network Access sur Atlas (0.0.0.0/0)
```

### Firebase auth error
```bash
# Vérifie FIREBASE_PRIVATE_KEY (garder les \n)
# Vérifie que Email/Password est activé dans Firebase Console
```

### Expo build failed
```bash
npx expo install --fix   # Fix dépendances incompatibles
npx expo doctor          # Diagnostic
```

### Socket connection refused
```bash
# Vérifie que le backend tourne sur le bon port
# Vérifie EXPO_PUBLIC_SOCKET_URL dans mobile/.env
```

---

## 📄 Licence

Projet privé — tous droits réservés.
Développé pour **SHINKEN** © 2024

---

*Built with ❤️ — ⛩️ SHINKEN 真剣*
