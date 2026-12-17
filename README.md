<div align="center">

# 📖 Booking — Plateforme de réservation d'appartements

**Projet réalisé dans le cadre d'un stage chez [MAVISTRO](https://www.mavistro.ma)** — Agence indépendante de conseil en informatique et marketing digital, Tanger.

Une application web complète (visiteur, client, propriétaire, administrateur) construite en **Node.js pur — zéro dépendance externe**, avec une vraie base de données **SQLite embarquée** via le module natif `node:sqlite`.

![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A522.5-339933?logo=node.js&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)
![Database](https://img.shields.io/badge/database-SQLite%20(node%3Asqlite)-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-démo%20pédagogique-orange)

</div>

---

## 🖼️ Aperçu

<table>
<tr>
<td width="50%"><img src="docs/screenshots/accueil.png" alt="Page d'accueil"/><br/><sub align="center">Page d'accueil</sub></td>
<td width="50%"><img src="docs/screenshots/detail-annonce.png" alt="Détail d'une annonce"/><br/><sub>Détail d'une annonce</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/dashboard-client.png" alt="Tableau de bord client"/><br/><sub>Tableau de bord — Client</sub></td>
<td width="50%"><img src="docs/screenshots/annonces-proprietaire.png" alt="Gestion des annonces propriétaire"/><br/><sub>Gestion des annonces — Propriétaire</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/dashboard-admin.png" alt="Tableau de bord admin"/><br/><sub>Tableau de bord — Administrateur</sub></td>
<td width="50%" valign="middle" align="center">🚀 Visiteur, client, propriétaire, admin — quatre parcours complets, une seule plateforme.</td>
</tr>
</table>

---

## ✨ Fonctionnalités

| Rôle | Fonctionnalités |
|---|---|
| 🧭 **Visiteur** | Accueil, recherche (ville / budget / voyageurs), liste et détail des annonces avec galerie photos, formulaire de contact/support, inscription et connexion |
| 🧳 **Client** | Réservation d'un appartement (dates), paiement (simulé), historique des réservations et des paiements, favoris, profil, changement de mot de passe |
| 🏠 **Propriétaire** | Création / modification / suppression d'annonces, gestion des photos (jusqu'à 5 par annonce), ticket support, profil, sécurité |
| 🛡️ **Administrateur** | Tableau de bord global, gestion des clients et propriétaires (créer / modifier / activer / désactiver), modération des annonces, traitement des tickets support |

Toutes les données (utilisateurs, annonces, photos, réservations, paiements, favoris, tickets) sont stockées dans une base **SQLite réelle** (`db/booking.db`), créée automatiquement au premier démarrage.

---

## 🛠️ Stack technique

Pile volontairement **minimaliste et sans framework**, afin d'obtenir un livrable simple à installer et à exécuter sans configuration :

- **Serveur** — Node.js natif (module `http`) avec un routeur maison léger (`lib/router.js`)
- **Base de données** — SQLite embarquée via le module natif [`node:sqlite`](https://nodejs.org/api/sqlite.html) (aucun serveur de BDD à administrer)
- **Authentification** — mots de passe hachés (`scrypt` + sel individuel), sessions côté serveur, cookies `HttpOnly` / `SameSite=Lax`
- **Rendu** — HTML généré côté serveur, CSS maison (`public/style.css`) — aucune librairie de templating
- **Dépendances npm** — **aucune** (`node_modules` vide)

> 💡 `node --version` doit afficher **22.5.0 ou supérieur** (requis pour `node:sqlite`).

---

## 🚀 Démarrage rapide

```bash
git clone https://github.com/<votre-compte>/<votre-repo>.git
cd <votre-repo>/1_application_web
node server.js
```

Aucun `npm install` n'est nécessaire. Le site est accessible sur :

```
http://localhost:3000
```

### Comptes

Au tout premier démarrage (base vide), un **unique compte administrateur** est créé automatiquement — aucune autre donnée fictive n'est pré-remplie.

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Administrateur | `admin@mavistro.ma` | `Admin@1234` |

Personnalisable via variables d'environnement avant le premier lancement :

```bash
ADMIN_NAME="Votre nom" ADMIN_EMAIL="vous@exemple.com" ADMIN_PASSWORD="UnMotDePasseFort!" node server.js
```

⚠️ Changez ce mot de passe depuis la page **Sécurité** de l'espace administrateur dès la première connexion.

Les comptes **client** et **propriétaire** ne sont pas pré-remplis : chacun crée le sien via les pages **Inscription** du site.

Pour repartir d'une base vierge, supprimez `db/booking.db` puis relancez le serveur.

---

## 📁 Structure du projet

```
1_application_web/
├── server.js            # Point d'entrée : serveur HTTP et routage
├── db/
│   ├── database.js      # Schéma SQL + création du compte admin initial
│   └── booking.db       # Base de données (générée au premier lancement)
├── lib/
│   ├── auth.js           # Hachage des mots de passe, gestion des sessions
│   ├── http.js            # Cookies, lecture du corps des requêtes (dont fichiers)
│   └── router.js          # Routeur minimaliste (routes avec paramètres)
├── routes/
│   ├── public.js          # Visiteur + authentification (inscription/connexion)
│   ├── client.js          # Espace client
│   ├── landlord.js        # Espace propriétaire
│   └── admin.js           # Espace administrateur
├── views/
│   ├── layout.js           # Gabarit HTML commun, composants réutilisables
│   └── dashboard.js        # Barre latérale des tableaux de bord
└── public/
    └── style.css            # Feuille de style (charte Tanger : bleu nuit / terracotta)
```

---

## 🔒 Sécurité

- Mots de passe hachés avec `scrypt` et sel aléatoire propre à chaque utilisateur — jamais stockés en clair
- Comparaison des empreintes en temps constant (`crypto.timingSafeEqual`)
- Sessions stockées côté serveur, jetons transmis via cookie `HttpOnly` (expiration 7 jours)
- Contrôle d'accès par middleware selon le rôle (`requireClient`, `requireLandlord`, `requireAdmin`)
- Désactivation immédiate d'un compte marqué inactif par un administrateur, y compris pour les sessions déjà ouvertes

> ℹ️ Le processus de paiement est **entièrement simulé** à but pédagogique : aucune transaction réelle, aucune donnée bancaire transmise à un tiers.

---

## 🗺️ Pistes d'évolution

- [ ] Intégration d'un vrai prestataire de paiement en ligne
- [ ] Notifications par e-mail (réservation, confirmation, réponse à un ticket)
- [ ] Système d'avis et de notation des annonces
- [ ] Interface responsive avancée (mobile-first)
- [ ] Tests automatisés

---

## 🎓 Contexte

Projet développé par **Anas Kaitouni**, étudiant en Ingénierie des Systèmes d'Information et de Transformation Digitale (ISITD) à l'École des Sciences de l'Information (ESI), dans le cadre d'un stage d'un mois chez **MAVISTRO** (22/07/2026 – 22/08/2026), sous l'encadrement de **M. Zakariae Aboud**.

## 📄 Licence

Projet de démonstration à but pédagogique — réalisé dans le cadre d'un stage. Distribué sous licence [MIT](LICENSE), sauf mention contraire.
