# Moodle Docker

Dépôt de travail pour conserver et reconstruire des images Docker Moodle 5.2.

## Objectifs

- Conserver une version fonctionnelle basée sur l'ancien packaging Bitnami Moodle 5.2.
- Préparer une image Moodle autonome, sans dépendance directe aux composants Bitnami/Broadcom.
- Documenter les procédures de build, sauvegarde, restauration et mise à jour.

## Branches

- `main` : documentation globale du projet.
- `bitnami-legacy-5.2` : conservation du build Bitnami Moodle 5.2 actuel.
- `moodle-vanilla-5.2` : future image autonome basée sur Debian, Apache/PHP et Moodle officiel.

## Important

Ce dépôt ne doit pas contenir :

- dumps SQL de production ;
- volumes `moodledata` ;
- fichiers clients ;
- secrets ;
- mots de passe ;
- exports Docker volumineux.

## Licences

Moodle LMS est distribué sous licence GPL.

Certains éléments de build peuvent être inspirés ou dérivés du dépôt public Bitnami containers, sous licence Apache 2.0. Les mentions de licence et copyright d’origine doivent être conservées.

Ce projet n’est pas affilié à Moodle HQ, Bitnami, VMware ou Broadcom.
