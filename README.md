# G2S · Rentabilité par site

Ce dépôt distribue les mises à jour de l’application Windows x64. Il contient le descriptif de la dernière version stable et ses correctifs. Il ne doit recevoir aucune donnée métier.

## Sur le PC

Depuis les versions 0.4, 0.4.1 ou 0.4.2, ferme G2S puis ouvre le [correctif Windows 0.4.6](https://github.com/shannonmchugh1-lgtm/G2S-Rentabilite/raw/refs/heads/main/windows/G2S-Mise-a-jour-0.4.6.exe). Si le sélecteur apparaît, choisis le fichier G2S-Rentabilite.exe du dossier habituel. Tu peux conserver ton raccourci.

À partir de la version 0.4.3, ouvre **Mises à jour** en bas à gauche. Aucun compte GitHub ni mot de passe n’est nécessaire.

La recherche en arrière-plan reste facultative. Le logiciel propose **Installer maintenant** ou **Plus tard**. Termine le dossier en cours et enregistre tes réglages avant l’installation. Le correctif ne modifie ni les données utilisateur ni les exports.

## Import Sage · version 0.4.6

Une cellule vide dans la colonne du coût employeur ne bloque plus l’import. L’aperçu indique les lignes à vérifier et le total des montants disponibles. Les zéros saisis dans le fichier restent distincts des coûts inconnus. Si la période de paie manque, un mois écrit en toutes lettres avec son année dans le nom du fichier peut être proposé. Confirme la période avant d’importer.

Dans **Corrections → Coûts manquants**, double-clique sur une ligne pour saisir le coût vérifié. **Voir l’agent** permet aussi de vérifier ses heures et son affectation. Aucun montant n’est estimé. Traite les lignes en attente avant l’export définitif. Ces décisions n’écrivent rien dans le tableur d’origine.

## Agents et coût employeur

Dépose la prépaie COMÈTE, la facturation puis le fichier Sage Excel ou CSV du même mois. Le logiciel reprend le coût employeur final du tableur, sans déduction de rubriques de paie. Les noms et prénoms proviennent de la prépaie ou des colonnes facultatives du tableur.

Dans **Corrections → Agents**, recherche un nom, un prénom ou un matricule. Décoche **À vérifier uniquement** pour retrouver un agent déjà traité. En cas de coût sans heures ou d’heures sans coût, ouvre la fiche pour affecter les lignes à un agent, les classer dans **Autres coûts** ou les supprimer de l’analyse. Les deux dernières décisions sont réversibles pour le dossier en cours. Les fichiers d’origine restent intacts.

**Autres coûts** conserve séparément les coûts ou les heures sans affectation. Aucun salaire n’est estimé pour les heures seules. Ces lignes sont exclues de la marge des sites. Remplacer la prépaie ou le fichier Sage réinitialise les rapprochements et ces choix.

Le classeur Excel détaillé est nominatif et confidentiel. Le filtre **Rubrique** permet de retrouver le détail des agents par site et les lignes hors marge. Le PDF mensuel présente les résultats sans identité d’agent. L’historique des résultats conserve uniquement la période, le code site, la marge et le taux.

## Publication

Chaque correctif porte un nouveau numéro de version et conserve son propre fichier dans le dossier windows. Le fichier stable.json à la racine indique la version, les nouveautés, la taille et l’empreinte SHA-256. Les deux fichiers sont publiés dans le même commit sur la branche par défaut, une fois les contrôles terminés.

Seules les personnes autorisées à distribuer des programmes sur les postes de travail doivent pouvoir modifier ce dépôt. Les exécutables ne sont pas signés avec Authenticode. Le logiciel compare le fichier reçu à l’empreinte déclarée dans ce dépôt.
