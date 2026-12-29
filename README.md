# DashFood 🍽️

Plateforme web de livraison de repas, avec un espace **client**, un espace **livreur** et un espace **administrateur**.

Projet de fin d'études, Licence en Génie Informatique, Faculté des Sciences de Tétouan.

## Fonctionnalités

- **Commande** : catalogue des repas, restaurants, panier et suivi des commandes.
- **Suivi en direct** : position du livreur sur une carte, mise à jour en temps réel.
- **Food Party** : commande groupée, que l'on rejoint avec un code d'invitation.
- **DashPoints** : programme de fidélité avec plusieurs niveaux.
- **Espace livreur** : livraisons disponibles et suivi de leur statut.
- **Espace administrateur** : utilisateurs, restaurants, livreurs, commandes et statistiques.
- **Candidatures** : formulaires pour devenir livreur ou restaurant partenaire.

## Technologies

| Partie | Outils |
|---|---|
| Backend | Node.js, Express |
| Frontend | HTML, CSS, JavaScript |
| Base de données | MongoDB, Mongoose |
| Temps réel | Socket.IO |
| Cartes et itinéraires | Leaflet, OpenStreetMap, OpenRouteService |
| Sécurité | JWT, bcrypt, contrôle d'accès par rôle |

## Installation

Prérequis : Node.js et MongoDB.

```bash
git clone https://github.com/issamelmagouri/DASHFOOD-PFE.git
cd DASHFOOD-PFE
npm install
```

Copiez `.env.example` vers un nouveau fichier `.env`, puis complétez les valeurs :

| Variable | Rôle |
|---|---|
| `MONGO_URI` | Adresse de la base MongoDB |
| `JWT_SECRET` | Clé secrète pour signer les jetons de connexion |
| `OPENROUTESERVICE_API_KEY` | Clé pour calculer les itinéraires |
| `ADMIN_PASSWORD` | Mot de passe du premier compte administrateur |

Le fichier `.env` ne doit jamais être publié sur GitHub.

## Lancement

```bash
npm run seed:menuitems          # ajoute les repas d'exemple
node scripts/createAdmin.js     # crée le compte administrateur
npm start                       # lance le serveur
```

L'application est disponible sur http://localhost:3000

## Tests

MongoDB doit être démarré et le fichier `.env` complété.

```bash
npm test
```

## Structure du projet

```
├── config/         # Connexion MongoDB et Socket.IO
├── controllers/    # Logique de l'application
├── middleware/     # Authentification et rôles
├── models/         # Modèles MongoDB
├── public/         # CSS, JavaScript et images
├── routes/         # Routes de l'API
├── scripts/        # Création de l'admin et données d'exemple
├── services/       # Itinéraires et suivi GPS
├── tests/          # Tests automatiques
├── views/          # Pages HTML
└── server.js       # Point d'entrée
```

## Auteur

Issam El Magouri
