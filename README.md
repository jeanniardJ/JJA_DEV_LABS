# JJA DEV LABS

Site professionnel développé avec Symfony : présentation, prise de rendez-vous en ligne et suivi des prospects dans un espace d'administration.

Projet personnel de [Jonathan Jeanniard](https://jonathanjeanniard.me), développeur Full Stack en formation Concepteur Développeur d'Applications.

![Page de prise de rendez-vous, avec le calendrier des créneaux libres](docs/rendez-vous.webp)

## Fonctionnalités

**Côté visiteur**

- Réservation d'un créneau dans un calendrier relié aux disponibilités
- Formulaire de contact protégé par Cloudflare Turnstile
- Parcours de scan de site web, avec vérification de propriété et rapport PDF
- Page hors ligne (PWA)

**Côté administration**

- Connexion Google et double authentification
- Suivi des prospects par statut
- Gestion des rendez-vous et des disponibilités
- Statistiques, journal de sécurité et notifications push
- Aide à la rédaction des réponses avec Gemini

> **Le scanner est une démonstration.** Ses résultats sont simulés : aucune analyse réelle n'est lancée sur le site saisi. Le branchement de l'outil Nuclei reste à faire.

## Technologies

| Domaine | Outils |
| --- | --- |
| Back-end | PHP 8.2+, Symfony 7.4, Doctrine ORM, Messenger |
| Base de données | MariaDB 10.11 |
| Front-end | Twig, Stimulus, Turbo, Tailwind CSS 4, AssetMapper |
| Qualité | PHPUnit, PHPStan (niveau 6), PHP CS Fixer |
| Intégration et déploiement | GitHub Actions |

## Installation

Le dépôt contient un Dev Container avec PHP 8.3, MariaDB et Mailpit. Il faut Docker et VS Code avec l'extension Dev Containers.

1. Clonez le dépôt, ouvrez-le dans VS Code, puis choisissez **Reopen in Container**. Les dépendances PHP s'installent automatiquement.

2. Dans le terminal du conteneur, préparez la base et les fichiers front-end :

   ```bash
   php bin/console doctrine:database:create --if-not-exists
   php bin/console doctrine:schema:create
   php bin/console doctrine:migrations:sync-metadata-storage
   php bin/console doctrine:migrations:version --add --all --no-interaction
   php bin/console app:init-config
   php bin/console importmap:install
   php bin/console tailwind:build
   ```

3. Ouvrez <http://localhost:8000>. Les e-mails envoyés en local s'affichent dans Mailpit, sur <http://localhost:8025>.

Pour une base neuve, le schéma est créé directement : la dernière migration crée des tables qui existent déjà et échoue si on les rejoue toutes.

## Configuration

Les valeurs locales vont dans `.env.local`, qui n'est pas versionné. Pour la production, partez de `.env.prod.local.example`.

| Variable | Usage |
| --- | --- |
| `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_VERSION` | Base de données (déjà définies dans le Dev Container) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Connexion à l'administration |
| `TURNSTILE_KEY`, `TURNSTILE_SECRET` | Protection des formulaires |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` | Notifications push |
| `GEMINI_API_KEY` | Aide à la rédaction |
| `MAILER_DSN` | Envoi des e-mails |

## Tests et qualité

```bash
cp .env.test.example .env.test   # à adapter si besoin
php bin/phpunit
vendor/bin/phpstan analyse
```

Les tests fonctionnels demandent une base de test dont le schéma est créé. Une partie de la suite est à remettre à jour après les dernières évolutions du code.

GitHub Actions contrôle la syntaxe PHP, les gabarits Twig, le conteneur Symfony et les fichiers YAML à chaque push sur `develop` ou `master`, et sur les pull requests vers `master`.

## Déploiement

Chaque push sur `master` lance la validation, la compilation des fichiers front-end, puis le déploiement en production (`.github/workflows/deploy.yml`).
