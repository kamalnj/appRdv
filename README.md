# appRdv

Application web de gestion des entreprises et de leurs rendez-vous commerciaux. Elle permet aux équipes de suivre les contacts, les actions réalisées, les rendez-vous planifiés et leurs résultats depuis des espaces adaptés à chaque rôle.

## Fonctionnalités

- **Assistant·e** : gestion et suivi des entreprises, création d’actions et planification de rendez-vous avec un·e commerçant·e.
- **Commerçant·e** : tableau de bord et calendrier des rendez-vous, qualification des rendez-vous et saisie des informations de suivi.
- **Consultant·e** : consultation des entreprises, rendez-vous et retours, avec export des données au format Excel.
- **Administration** : tableau de bord, gestion des comptes et des entreprises, import de fichiers CSV/Excel.
- Authentification, vérification d’adresse e-mail, réinitialisation de mot de passe et authentification à deux facteurs.

Les accès aux pages métier sont contrôlés par rôle. Les rôles utilisés dans l’application sont `admin`, `assistant`, `consultant` et `commerçant`.

## Technologies

- PHP 8.2 ou supérieur et Laravel 12
- React 19, TypeScript, Inertia.js et Vite
- Tailwind CSS 4
- SQLite par défaut (configurable via Laravel)
- Laravel Fortify pour l’authentification
- Laravel Excel pour les imports et exports

## Prérequis

- PHP **8.2+** et Composer
- Node.js et npm (Node.js 22 est utilisé dans la CI)
- Les extensions PHP requises par Laravel et les dépendances Composer

> **Schéma de base de données requis :** le dépôt ne contient actuellement pas les migrations des tables métier utilisées par l’application (`entreprises`, `actions`, `rdvs`, `attcom`), ni de migration pour la colonne `users.role`. Les migrations présentes ne suffisent donc pas à créer une base permettant d’utiliser les fonctionnalités métier. Avant de lancer l’application, configurez une base disposant du schéma attendu par le code ou ajoutez les migrations correspondantes.

## Installation locale

1. Clonez le dépôt et installez les dépendances :

   ```bash
   git clone https://github.com/kamalnj/appRdv.git
   cd appRdv
   composer install
   npm ci
   ```

2. Créez et configurez le fichier d’environnement :

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   `.env.example` configure SQLite par défaut. Pour utiliser SQLite, créez le fichier de base de données si nécessaire :

   ```bash
   touch database/database.sqlite
   ```

   Pour une autre base de données, renseignez les paramètres `DB_*` dans `.env`.

3. Configurez et préparez une base avec le schéma métier attendu (voir l’avertissement ci-dessus), puis lancez les migrations disponibles :

   ```bash
   php artisan migrate
   ```

4. Lancez l’application en développement :

   ```bash
   composer run dev
   ```

   Cette commande démarre le serveur Laravel, le worker de file d’attente et Vite. L’application est généralement disponible à l’adresse [http://localhost:8000](http://localhost:8000).

## Tests et vérifications

```bash
# Tests PHP
composer test

# Compilation des ressources frontend
npm run build

# Vérification TypeScript
npm run types
```

Le projet inclut également des workflows GitHub Actions pour les tests PHP, la compilation frontend et les contrôles de style.

## Structure du projet

- `app/Http/Controllers/` : contrôleurs Laravel et parcours métier
- `app/Models/` : modèles Eloquent
- `app/Exports/` et `app/Imports/` : échanges de données Excel/CSV
- `resources/js/pages/` : pages React organisées par rôle
- `resources/js/components/` : composants de l’interface
- `routes/` : routes web, authentification et paramètres
- `database/migrations/` : migrations actuellement présentes
- `tests/` : tests unitaires et tests fonctionnels

## Licence

Aucune licence de projet n’est actuellement déclarée dans le dépôt. Ajoutez un fichier `LICENSE` si vous souhaitez préciser les conditions de réutilisation.
