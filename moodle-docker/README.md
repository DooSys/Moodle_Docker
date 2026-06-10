# Moodle Vanilla Docker 5.2

Future image Docker Moodle 5.2 autonome.

## Objectif

Construire une image Docker Moodle sans dépendance directe au packaging Bitnami/Broadcom.

La cible sera basée sur :

- Debian Bookworm ;
- Apache ;
- PHP compatible Moodle 5.2 ;
- Moodle officiel ;
- MariaDB externe via Docker Compose ;
- volume persistant pour `moodledata`.

## Statut

En préparation.

Cette branche est volontairement séparée de `bitnami-legacy-5.2` pour éviter de mélanger la version de secours fonctionnelle et la future version autonome.

## Structure prévue

```text
moodle-docker/
├── Dockerfile
├── docker-compose.yml
├── config/
│   ├── apache-moodle.conf
│   └── php.ini
├── scripts/
│   ├── entrypoint.sh
│   ├── moodle-upgrade.sh
│   └── moodle-permissions.sh
└── docs/
    ├── build.md
    ├── upgrade.md
    └── restore.md
