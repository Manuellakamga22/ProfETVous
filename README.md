# ProfEtVous

ProfEtVous est une application web sécurisée permettant de mettre en relation des élèves et des professeurs pour des cours particuliers.


##  Objectif

* Mettre en relation élèves et professeurs
* Authentification sécurisée (JWT)
* Gestion des rôles (Professeur / Élève)
* Gestion des cours et réservations
* Notes et évaluations des professeurs
* Interface moderne et sécurisée


## Technologies utilisées

### Backend

* Node.js + NestJS
* TypeScript
* Prisma ORM
* PostgreSQL
* JWT pour l’authentification
* Bcrypt pour sécuriser les mots de passe

### Frontend

* Next.js
* React
* TailwindCSS
* TypeScript

### DevOps

* PNPM (gestionnaire de packages)
* Git / GitHub


## 💻 Installation et lancement

### 1-Cloner le projet

```bash
git clone https://github.com/Manuellakamga22/ProfEtVous.git
cd ProfEtVous
```

### 2-Backend

```bash
cd backend
pnpm install
pnpm run start:dev
```

* Le backend sera accessible sur : `http://localhost:3000`

### 3-Frontend

```bash
cd ../frontend
pnpm install
pnpm dev
```

* Le frontend sera accessible sur : `http://localhost:3000`


##  Commandes Git importantes

```bash
git init               # Initialiser le repo localement
git add .              # Ajouter tous les fichiers
git commit -m "Initial commit"  # Premier commit
git branch -M main     # Créer la branche principale
git remote add origin https://github.com/Manuellakamga22/ProfEtVous.git
git push -u origin main
'''
##  Sécurité

* Mots de passe hashés avec Bcrypt
* JWT avec expiration et refresh token
* Validation DTO pour sécuriser les données
* CORS et Helmet configurés


##  Configuration

* Assurez-vous que PostgreSQL est installé et en fonctionnement
* Créez votre base de données locale (ex : `mydb`)
* Configurez un fichier `.env` pour le backend (DB URL, JWT secret, Stripe etc.)
* Lancer d’abord le backend, puis le frontend

## Déploiement local

1. Cloner le projet
2. Installer les dépendances backend puis frontend
3. Lancer le backend : `pnpm run start:dev`
4. Lancer le frontend : `pnpm dev`
5. Accéder à l’application via le navigateur : `http://localhost:3000`


Rosalie Manuella KAMGA MAFFO
