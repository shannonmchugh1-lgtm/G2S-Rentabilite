# G2S · Rentabilité par site

Ce dépôt distribue les mises à jour de l’application Windows x64. Il contient le descriptif de la dernière version stable et ses correctifs. Il ne doit recevoir aucune donnée métier.

## Sur le PC

Depuis les versions 0.4, 0.4.1 ou 0.4.2, ferme G2S puis ouvre le [correctif Windows 0.4.15](https://github.com/shannonmchugh1-lgtm/G2S-Rentabilite/raw/refs/heads/main/windows/G2S-Mise-a-jour-0.4.15.exe). Si le sélecteur apparaît, choisis le fichier G2S-Rentabilite.exe du dossier habituel. Tu peux conserver ton raccourci.

À partir de la version 0.4.3, ouvre **Mises à jour** en bas à gauche. Aucun compte GitHub ni mot de passe n’est nécessaire.

La recherche en arrière-plan reste facultative. Le logiciel propose **Installer maintenant** ou **Plus tard**. Si tu travailles avec une version de 0.4.8 à 0.4.14, enregistre les corrections en cours et le brouillon avant l’installation. Ouvre le logiciel sans reprendre ce brouillon pour lancer la mise à jour. Le correctif ne modifie ni les données utilisateur ni les exports.

## Reprendre un mois · version 0.4.15

Termine et exporte le travail ouvert dans les versions antérieures à 0.4.8 avant de les fermer. Elles ne créent pas de brouillon.

Si le dossier complet de G2S est sur le Bureau synchronisé, sélectionne **Toujours conserver sur cet appareil** pour ce dossier sur les deux PC. Attends que tous les fichiers soient disponibles. Installe la mise à jour sur un seul ordinateur puis attends la fin de la synchronisation avant d’ouvrir G2S sur l’autre. Si tu as deux copies indépendantes du programme, mets-les à jour séparément.

Dans **Sauvegardes → Choisir un dossier…**, sélectionne un emplacement privé sur le premier PC. Le logiciel crée un dossier **G2S-Travail** avec les brouillons, les résultats validés et les réglages. Si tu choisis OneDrive, attends la fin de la synchronisation, puis sélectionne ce même dossier sur le deuxième PC. Les données de départ restent sur le premier PC.

Les imports et corrections confirmés sont enregistrés automatiquement. Termine les saisies en cours, clique sur **Enregistrer et quitter**, attends la synchronisation puis clique sur **Reprendre** sur l’autre PC. Le logiciel retrouve la page, les filtres et la sélection. Utilise un seul PC à la fois.

Les brouillons contiennent des données de paie que G2S ne chiffre pas. Réserve ce dossier aux personnes autorisées. La validation du mois après export retire le brouillon actif et conserve les marges dans l’historique. Aucun fichier de travail n’est transmis au dépôt de mise à jour.

## Noms des sites dans le PDF de rentabilité

Les deux classements, les Top 5, les cinq derniers, les tableaux par client et par secteur, la rubrique « Autres » et les comparaisons affichent les noms des sites ou des marchés. Les codes restent disponibles dans le logiciel et dans Excel.

Si un nom manque pour le mois ouvert, choisis **Revue mensuelle → Noms à compléter**, saisis le libellé et clique sur **Appliquer les noms**. Pour le conserver, utilise **Clients et marchés → Enregistrer pour les prochains mois**. Pour un site absent, le rapport recherche le libellé enregistré à la date de comparaison. Sans libellé disponible, il affiche « Site à nommer » et précise le client si possible. Tu peux toujours exporter le PDF.

## Clients et secteurs

Vérifie le mois de la revue. Dans **Clients et marchés → Créer ou affecter un client**, choisis le nom à afficher et coche ses sites. Les propositions attendent ta confirmation. Dans **Secteurs**, un seul libellé identifie chaque secteur. Les affectations des mois précédents restent intactes. Les comparaisons suivent le code du site.

Dans **Répartition et exclusions**, tu peux transférer les heures, les coûts et le chiffre d’affaires HT vers plusieurs sites. Le total des parts doit atteindre 100 %. Tu peux adapter les parts d’un agent et limiter un changement à un mois. Pour deux payeurs, tu peux choisir des destinations distinctes ou un client commun. Vérifie les pièces reçues après la création d’une règle et les destinations sans CA positif.

Si tu coches **Site non inclus**, les heures sont réparties au prorata sur les autres sites de chaque agent. Traite les agents sans autre site et les pièces encore à affecter dans **Corrections**.

## Corrections et agents

Clique sur une alerte pour voir les actions possibles. **Actions par motif** enregistre tes préférences. Confirme les décisions avant de quitter. Dans **Agents et coûts**, ajoute un agent sans heures et répartis son coût par pourcentage. Si tu reprends sa fiche, le montant du nouveau mois est à saisir. Le contrôle interne permet de retrouver les coûts écartés. Leurs motifs individuels sont absents des exports.

Filtre les lignes par motif, par exemple **Montant atypique**. Utilise **Tout sélectionner** ou les touches Ctrl et Maj, puis **Valider la sélection**. Vérifie le résumé avant confirmation. Toute décision qui demande encore une affectation ou un montant reste individuelle.

## Rapprochements et exclusions

Dans **Imports du mois**, clique sur **Activer les exclusions** et choisis le fichier privé G2S-Exclusions.json avant de charger la prépaie ou les coûts Sage. Le bandeau **Liste privée active** confirme que la règle sera appliquée dans ce dossier de travail les mois suivants. Cette liste reste confidentielle et est distribuée séparément du logiciel.

Les comptes de test et les fiches génériques numérotées sont écartés automatiquement. Une fois la prépaie et le fichier Sage chargés, le logiciel écarte aussi les agents dont le coût est explicitement nul et qui n’ont aucune heure sur site. Les coûts vides et les autres cas à contrôler restent dans **Corrections**. Les totaux affichés après import tiennent compte de ces exclusions.

Lorsque les matricules numériques diffèrent uniquement par des zéros en tête, le rapprochement est automatique si le nom et le prénom concordent sans ambiguïté. Pour des numéros différents, vérifie les suggestions dans **Corrections → Agents**. Tu peux confirmer une correspondance dans **Alertes des imports**. Le logiciel réutilise alors l’identité Sage si les deux matricules et les deux identités correspondent toujours. Les contrôles sont relancés à chaque remplacement de fichier. L’historique des mois validés reste inchangé.

## Import Sage

Une cellule vide dans la colonne du coût employeur ne bloque plus l’import. L’aperçu indique les lignes à vérifier et le total des montants disponibles. Les zéros saisis dans le fichier restent distincts des coûts inconnus. Si la période de paie manque, un mois écrit en toutes lettres avec son année dans le nom du fichier peut être proposé. Confirme la période avant d’importer.

Dans **Corrections → Coûts manquants**, double-clique sur une ligne pour saisir le coût vérifié. **Voir l’agent** permet aussi de vérifier ses heures et son affectation. Aucun montant n’est estimé. Traite les lignes en attente avant l’export définitif. Ces décisions n’écrivent rien dans le tableur d’origine.

## Agents et coût employeur

Dépose la prépaie COMÈTE, la facturation puis le fichier Sage Excel ou CSV du même mois. Le logiciel reprend le coût employeur final du tableur, sans déduction de rubriques de paie. Les noms et prénoms proviennent de la prépaie ou des colonnes facultatives du tableur.

Dans **Corrections → Agents**, recherche un nom, un prénom ou un matricule. Décoche **À vérifier uniquement** pour retrouver un agent déjà traité. En cas de coût sans heures ou d’heures sans coût, ouvre la fiche pour affecter les lignes à un agent, les classer dans **Autres coûts** ou les supprimer de l’analyse. Les deux dernières décisions sont réversibles pour le dossier en cours. Les fichiers d’origine restent intacts.

**Autres coûts** conserve séparément les coûts ou les heures sans affectation. Aucun salaire n’est estimé pour les heures seules. Ces lignes sont exclues de la marge des sites. Remplacer la prépaie ou le fichier Sage relance les contrôles du mois. Les correspondances explicitement mémorisées sont conservées.

Le classeur Excel détaillé est nominatif et confidentiel. Le filtre **Rubrique** permet de retrouver le détail des agents par site et les lignes hors marge. Le PDF mensuel présente les résultats sans identité d’agent. L’historique des résultats conserve uniquement la période, le code site, la marge et le taux.

## Plannings

Ouvre **Plannings → Ouvrir ou reprendre le contrôle** puis importe la prépaie collective COMÈTE avec les horaires détaillés. Tu peux lancer cette revue indépendamment de la rentabilité. **Affecter les sites** ouvre les secteurs du mois, même si aucun fichier de facturation ou de coût n’a été importé.

### Anomalies par agent

Le filtre **À revoir** regroupe les anomalies à traiter sous le nom de chaque agent. Clique sur le nom pour déplier ou replier les détails. Double-clique sur une anomalie pour l’examiner. **Tous les agents** permet aussi de retrouver les personnes contrôlées sans anomalie.

Pour retirer un ou plusieurs agents de l’ensemble des contrôles de planning, sélectionne leurs noms avec Ctrl ou Maj, clique sur **Marquer non concerné** et confirme les cases cochées. Pour les réintégrer, ouvre le mois de reprise, clique sur **Agents non concernés**, décoche les noms et confirme. Le choix reste valable à compter du mois ouvert et jusqu’au prochain changement prévu.

Les personnes écartées ne figurent plus dans les anomalies ni dans les rapports de planning. Les données de rentabilité, les mois antérieurs et les rapports déjà produits restent intacts. Le dossier de travail privé conserve les noms, matricules et dates de ces choix. Le logiciel vérifie le matricule et l’identité COMÈTE pour réutiliser une décision.

### Écarter les anomalies pour le mois ouvert

Dans **Plannings**, sélectionne un ou plusieurs noms avec Ctrl ou Maj et clique sur **Écarter pour ce mois**. Vérifie le mois de la revue et les anomalies à traiter ou en attente, tous motifs confondus, même si les filtres en masquaient certaines. Une case permet d’inclure aussi les anomalies déjà confirmées. Confirme une seule fois, même sans secteur attribué.

Retrouve les lignes avec le filtre **Écartée**. Avant la clôture, double-clique sur une ligne et choisis **À traiter** pour la rouvrir. Les anomalies écartées sont absentes des rapports de planning. Les agents sont de nouveau contrôlés le mois suivant. **Marquer non concerné** reste réservé aux exclusions durables.

### Tout valider pour un ou plusieurs agents

Sélectionne le nom d’un agent, ou plusieurs noms avec Ctrl ou Maj, puis clique sur **Tout valider**. Le nombre entre parenthèses comprend toutes les anomalies à traiter ou en attente de ces agents pour le mois ouvert. Le récapitulatif signale celles qui étaient masquées par les filtres. Les anomalies écartées, les exceptions et les agents non concernés restent exclus.

Vérifie les lignes du récapitulatif. Les secteurs et commentaires existants sont conservés. Si des secteurs manquent, coche les destinataires et affecte-les aux lignes de ton choix ou à toutes les lignes restantes. Confirme une seule fois pour enregistrer l’ensemble. **Annuler** ferme le récapitulatif sans changer les décisions.

Pour confirmer seulement certaines anomalies de motifs différents, sélectionne leurs lignes de détail avec Ctrl ou Maj et utilise **Valider la sélection**. Pour traiter plusieurs anomalies du même motif, filtre par motif et clique sur **Sélectionner les anomalies**, puis sur **Traiter la sélection**.

### Seuils et rapports

Vérifie les **Seuils** de suivi interne et les **Exceptions** par agent. Les alertes portent notamment sur les cumuls de travail, les enchaînements, les repos, les trajets, les nuits, les formations et les écarts de lecture. Les agents réels sont contrôlés, y compris ceux écartés de la rentabilité. Les profils tests et génériques sont retirés. Vérifie les lectures incomplètes, les premiers jours sans mois précédent et les affectations à plusieurs secteurs.

Après traitement de tous les cas, **Finaliser • PDF et Excel** génère un PDF par sections et un Excel filtrable. Seules les anomalies confirmées figurent dans les rapports. Ces deux documents sont nominatifs et confidentiels. Une même référence dans plusieurs secteurs désigne une seule anomalie.

Le dossier de travail privé contient aussi les réglages, les correspondances enregistrées et les brouillons de planning. À la clôture du planning, le brouillon correspondant est retiré. Les créneaux utiles du dernier mois finalisé, indexés sans nom en clair, permettent le contrôle des enchaînements entre deux mois. Le guide LIRE-MOI.txt du logiciel détaille les réglages et fichiers de travail.

### Bilans par secteur

Le PDF de planning commence par les indicateurs du mois et un graphique annuel. Une anomalie confirmée compte une fois dans chaque secteur destinataire. Le total général compte chaque référence une seule fois. La part du CA concerné rapporte le CA net HT des sites touchés par au moins une anomalie confirmée au CA net HT du secteur. Chaque site compte une seule fois dans son secteur de facturation. La fréquence indique le nombre de cas confirmés pour 10 000 € de CA net HT.

À la clôture, le logiciel utilise la facturation contrôlée du même mois si elle est ouverte. Tu peux aussi choisir un Excel G2S de rentabilité complet pour ce mois. En cas de CA manquant ou non positif, le nombre de cas reste disponible. Un tiret indique une valeur indisponible.

Les écarts comparent chaque mois au mois civil précédent, y compris janvier à décembre. La variation de la part de CA s’exprime en points. Les moyennes annuelles sont les moyennes des valeurs mensuelles disponibles de janvier au mois choisi, zéros inclus. Le PDF donne le nombre de mois utilisés pour chaque indicateur.

Après les deux exports, le logiciel garde un bilan par mois dans le dossier de travail. Ces bilans regroupent les indicateurs par secteur et au global, sans identités d’agents ni montants de CA. Pour compléter l’année, ouvre **Plannings → Bilans par secteur → Reprendre un Excel de planning**. Choisis l’ancien classeur G2S-Plannings puis, pour les ratios, la revue de rentabilité correspondante. Vérifie les secteurs et les codes site pour la période concernée. Les anciens rapports peuvent manquer de détails sur les autres secteurs. Tu peux exporter la synthèse PDF actualisée sans le détail des agents ou retirer un bilan des comparaisons. Les rapports déjà produits et les marges restent intacts.

## Publication

Chaque correctif porte un nouveau numéro de version et conserve son propre fichier dans le dossier windows. Le fichier stable.json à la racine indique la version, les nouveautés, la taille et l’empreinte SHA-256. Les deux fichiers sont publiés dans le même commit sur la branche par défaut, une fois les contrôles terminés.

Seules les personnes autorisées à distribuer des programmes sur les postes de travail doivent pouvoir modifier ce dépôt. Les exécutables ne sont pas signés avec Authenticode. Le logiciel compare le fichier reçu à l’empreinte déclarée dans ce dépôt.
