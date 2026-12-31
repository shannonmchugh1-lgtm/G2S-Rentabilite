# G2S · Rentabilité par site

Ce dépôt distribue les mises à jour de l’application Windows x64. Il contient le descriptif de la dernière version stable et ses correctifs. Il ne doit recevoir aucune donnée métier.

## Sur le PC

Depuis les versions 0.4, 0.4.1 ou 0.4.2, ferme G2S puis ouvre le [correctif Windows 0.4.3](https://github.com/shannonmchugh1-lgtm/G2S-Rentabilite/raw/refs/heads/main/windows/G2S-Mise-a-jour-0.4.3.exe). Si le sélecteur apparaît, choisis le fichier G2S-Rentabilite.exe du dossier habituel. Tu peux conserver ton raccourci.

À partir de la version 0.4.3, ouvre **Mises à jour** en bas à gauche. Aucun compte GitHub ni mot de passe n’est nécessaire.

La recherche en arrière-plan reste facultative. Le logiciel propose **Installer maintenant** ou **Plus tard**. Termine le dossier en cours et enregistre tes réglages avant l’installation. Le correctif ne modifie ni les données utilisateur ni les exports.

## Publication

Chaque correctif porte un nouveau numéro de version et conserve son propre fichier dans le dossier windows. Le fichier stable.json à la racine indique la version, les nouveautés, la taille et l’empreinte SHA-256. Les deux fichiers sont publiés dans le même commit sur la branche par défaut, une fois les contrôles terminés.

Seules les personnes autorisées à distribuer des programmes sur les postes de travail doivent pouvoir modifier ce dépôt. Les exécutables ne sont pas signés avec Authenticode. Le logiciel compare le fichier reçu à l’empreinte déclarée dans ce dépôt.
