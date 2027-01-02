# G2S · Rentabilité par site

Ce dépôt distribue les mises à jour de l’application Windows x64. Il contient le descriptif de la dernière version stable et ses correctifs. Il ne doit recevoir aucune donnée métier.

## Sur le PC

Depuis les versions 0.4, 0.4.1 ou 0.4.2, ferme G2S puis ouvre le [correctif Windows 0.4.24](https://github.com/shannonmchugh1-lgtm/G2S-Rentabilite/raw/refs/heads/main/windows/G2S-Mise-a-jour-0.4.24.exe). Si le sélecteur apparaît, choisis le fichier G2S-Rentabilite.exe du dossier habituel. Tu peux conserver ton raccourci.

À partir de la version 0.4.3, ouvre **Mises à jour** en bas à gauche. Aucun compte GitHub ni mot de passe n’est nécessaire.

La recherche en arrière-plan reste facultative. Le logiciel propose **Installer maintenant** ou **Plus tard**. Si tu travailles avec une version de 0.4.8 à 0.4.23, enregistre les corrections en cours et le brouillon avant l’installation. Ouvre le logiciel sans reprendre ce brouillon pour lancer la mise à jour. Le correctif ne modifie ni les données utilisateur ni les exports.

## Rentabilité et anomalies · version 0.4.24

- **Imports du mois** compare le fichier remplacé avec le nouveau. Les corrections compatibles sont conservées. Les répartitions recalculées et les points de checklist affectés sont présentés pour décision. Le dernier brouillon avant remplacement peut être rétabli.
- **Corrections** rassemble les points à traiter par type et propose les vérifications liées à la ligne. Le clic droit permet d’ajouter une consigne ponctuelle ou récurrente. Le bouton **Valider et passer au suivant** respecte le filtre actif.
- Les décisions comparables peuvent alimenter une règle dès la deuxième occurrence. Il faut approuver la règle puis confirmer son application chaque mois. Les commissions récurrentes paramétrées sont déduites automatiquement, une seule fois par marché, après les avoirs.
- **Ctrl + F** recherche dans le mois ouvert et, sur demande, dans les archives. Le menu se replie avec la flèche. Les compteurs des corrections distinguent les blocages (B) des alertes (A).
- Le tableau de bord propose des graphiques interactifs et une courbe de marge sur douze mois par site. Les pertes et les baisses importantes sont mises en évidence.
- **PDF + Excel** réutilise le dernier dossier de la revue. Un échec partiel permet de relancer uniquement le document manquant. Dans **Historique**, la revue annuelle PDF devient disponible après validation de la période, de juin à décembre pour 2026.
- **Anomalies** ajoute les motifs par secteur, le nombre d’agents concernés pour 100 contrôlés et les PDF par secteur. Un agent est compté une fois au global, même s’il travaille dans plusieurs secteurs. Les rapports par secteur peuvent contenir des noms. Le résumé annuel de rentabilité est anonyme.

La recherche de pièces et les suggestions utilisent les informations conservées localement à la validation à partir de la version 0.4.24. Les anciennes archives restent en lecture seule. Les données manquantes ne sont pas estimées.

## Checklist des corrections de rentabilité

Dans **Corrections**, clique sur **Checklist** en haut à droite. Le nombre sur le bouton indique les vérifications restantes pour le mois de rentabilité ouvert. La fenêtre s’ouvre sur ce mois. Tu peux y sélectionner un autre mois sans changer tes imports. Clique sur **Fermer** ou appuie sur **Échap** pour retrouver la sélection et les filtres de la grille de corrections. La checklist est retirée du menu Suivi et reste indépendante des anomalies. Les consignes et les coches de la version 0.4.22 sont conservées.

Avec **+ Ajouter**, sélectionne un agent ou un client et saisis la vérification à effectuer. Les noms peuvent aussi être saisis avant les imports. Les points sont regroupés par nom et tu peux les filtrer ou effectuer une recherche.

- **Prise en compte** masque la ligne pour le mois sélectionné. Elle revient le mois suivant.
- Dans **Prises en compte**, choisis **Remettre à vérifier** pour annuler un clic.
- **Paramétrer** permet de modifier ou de retirer les consignes à partir du mois choisi. Les mois précédents et les mois validés sont préservés.
- La revue mensuelle rappelle les vérifications en attente. Elles ne bloquent ni les exports ni la validation du mois. La checklist d’un mois validé reste consultable en lecture seule.

Les consignes et les coches sont enregistrées immédiatement dans le fichier privé checklist.json du dossier de travail. Si tu utilises OneDrive, ferme G2S sur un PC et attends la synchronisation avant de reprendre sur l’autre. Les noms et les consignes restent dans ce dossier et ne sont pas publiés sur GitHub.

## Calendriers et historique

Dans **Suivi → Calendriers**, sélectionne une année et clique sur la ligne d’un mois pour commencer, reprendre le travail ou consulter les résultats. Les deux calendriers sont indépendants.

- **Rentabilité** commence en juin 2026. La prépaie, la facturation et les coûts employeur ont chacun une colonne. Les corrections sont terminées quand la marge est calculable. Les alertes non bloquantes restent consultables. Les exports PDF et Excel sont suivis séparément. Une correction qui invalide les résultats remet les exports à Non. Un export réussi dans l’un des deux formats suffit pour valider.
- **Anomalies** commence en novembre 2026. Le suivi indique l’import de la prépaie, le traitement des anomalies et l’export PDF. Le traitement passe à Oui dès qu’il ne reste aucun agent à traiter, y compris pour un mois sans anomalie.

**Historique → Consulter** ouvre les résultats validés en lecture seule. Ouvre un site pour voir le détail des agents lorsque celui-ci a été conservé. Vérifie les exports avant de valider. Un mois validé ne peut plus être modifié, supprimé ou remplacé depuis le logiciel. Même si OneDrive resynchronise une ancienne copie, elle ne sera plus proposée comme brouillon pour ce mois dans le même dossier de travail.

**N/D** indique une étape que les données ne permettent pas de vérifier. Les anciennes versions ne distinguaient pas les formats PDF et Excel. L’application suit les exports réussis sans rechercher les documents sur le disque.

Pour confirmer un ancien export, clique sur la case **PDF** ou **Excel** en pointillés dans le calendrier de rentabilité. Elle passe de **N/D** à **Oui**. Clique à nouveau pour revenir à **N/D**. Les deux confirmations sont enregistrées séparément dans le dossier de travail. Elles ne créent aucun export, ne changent aucun résultat validé et ne débloquent pas la validation d’un mois. Les statuts automatiques restent inchangés.

## Frais d’apporteur d’affaires

Dans **Corrections → Apporteur d’affaires**, recherche le site bénéficiaire, puis clique sur **Saisir les frais**. Le bouton **Apporteur d’affaires** existe aussi dans la fiche du site.

Indique le montant positif en euros HT pour le mois ouvert. Le logiciel déduit ces frais après répartition des factures. Le CA net HT ainsi obtenu sert au calcul de la marge brute et du taux. Tu peux modifier ou retirer la ligne jusqu’à la validation. Une nouvelle saisie sur le même site remplace le montant précédent. Les frais restent dans le brouillon de ce mois et ne sont pas reconduits automatiquement.

Les factures d’origine et les coûts employeur restent intacts. Le PDF et l’Excel indiquent le CA avant frais, la déduction et le CA net HT. Après une modification, exporte de nouveau avant de valider.

## Reprendre un mois

Termine et exporte le travail ouvert dans les versions antérieures à 0.4.8 avant de les fermer. Elles ne créent pas de brouillon.

Si le dossier complet de G2S est sur le Bureau synchronisé, sélectionne **Toujours conserver sur cet appareil** pour ce dossier sur les deux PC. Attends que tous les fichiers soient disponibles. Installe la mise à jour sur un seul ordinateur puis attends la fin de la synchronisation avant d’ouvrir G2S sur l’autre. Si tu as deux copies indépendantes du programme, mets-les à jour séparément.

Dans **Sauvegardes → Choisir un dossier…**, sélectionne un emplacement privé sur le premier PC. Le logiciel crée un dossier **G2S-Travail** avec les brouillons, les résultats validés et les réglages. Si tu choisis OneDrive, attends la fin de la synchronisation, puis sélectionne ce même dossier sur le deuxième PC. Les données de départ restent sur le premier PC.

Les imports et corrections confirmés sont enregistrés automatiquement. Termine les saisies en cours, clique sur **Enregistrer et quitter**, attends la synchronisation puis clique sur **Reprendre** sur l’autre PC. Le logiciel retrouve la page, les filtres et la sélection. Utilise un seul PC à la fois.

Les brouillons et les analyses archivées contiennent des données individuelles de paie que G2S ne chiffre pas. Réserve ce dossier aux personnes autorisées. La validation du mois après export retire le brouillon actif et conserve les marges dans l’historique. Aucun fichier de travail n’est transmis au dépôt de mise à jour.

## Analyse des marges

Après les corrections, ouvre **Analyse des marges → Lancer l’analyse**. Les plus fortes variations en euros s’affichent en premier. Choisis une ligne pour voir l’effet des ventes, du volume d’heures et du coût horaire, les hypothèses à vérifier et les contrôles proposés. Le bouton **Reprendre Excel** accepte plusieurs revues G2S complètes. Les mois déjà en cours ou validés sont ignorés pour protéger leur contenu.

L’assistant local compare les mois de la dernière année avec une activité proche. Il fonctionne sur le PC, sans clé, sans téléchargement de modèle et sans envoi des données. Faute de mois comparables, il s’en tient aux calculs disponibles. Les simulations n’affectent jamais les résultats comptables.

Dans **Revue mensuelle**, coche ou décoche **Inclure l’analyse des marges dans le PDF** avant de cliquer sur **Exporter le PDF**. Sans historique comparable, la case est décochée par défaut. Si tu as déjà lancé l’analyse et que le logiciel trouve une comparaison sur les douze derniers mois, il propose de l’inclure. Ton choix est mémorisé dans le brouillon du mois.

La case cochée lance ou actualise l’analyse au moment de l’export. La décocher retire uniquement les pages d’analyse de ce PDF. Les résultats, les classements, les comparaisons habituelles et l’Excel restent disponibles. Tu peux conserver l’analyse à l’écran et produire les deux versions du PDF sous des noms distincts.

La validation après export conserve les indicateurs par site et les ventilations individuelles dans le dossier de travail. Les contrats datés et les actions enregistrées y restent disponibles. Les matricules et les notes de suivi restent exclus du PDF de rentabilité. L’Excel détaillé reste confidentiel. Si le dossier de travail est synchronisé, OneDrive synchronise aussi ces données.

## Détail facultatif des sites

Dans **Revue mensuelle**, la case **Inclure le détail des sites et des agents dans le PDF** est décochée par défaut pour chaque nouveau mois. Le brouillon conserve ton choix pour le mois en cours. Tu peux inclure l’analyse des marges indépendamment.

- **Case décochée** — seules les pages « Détail des sites » sont retirées. Les classements de marge brute en euros et en pourcentage, les résultats par client et ceux par secteur (si configurés) sont conservés.
- **Case cochée** — chaque site présente les noms et prénoms des agents, les heures et le coût affecté à chacun sur ce site. Les totaux tiennent compte de la répartition des heures et des coûts entre les sites. Le PDF porte la mention **CONFIDENTIEL** et le logiciel propose un nom de fichier se terminant par `-Confidentiel.pdf`. Réserve cette version aux destinataires autorisés à consulter les données individuelles.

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

Le classeur Excel détaillé est nominatif et confidentiel. Le filtre **Rubrique** permet de retrouver le détail des agents par site et les lignes hors marge. La revue PDF mensuelle contient les noms des agents uniquement si tu demandes le détail des sites.

## Anomalies

Dans **Anomalies → Ouvrir ou reprendre le contrôle**, importe la prépaie collective COMÈTE avec les horaires détaillés. Tu peux examiner les anomalies indépendamment de la rentabilité. **Affecter les sites** ouvre les secteurs du mois, même si tu n’as importé ni la facturation ni le coût employeur.

### Traiter les anomalies par agent

Le filtre **À revoir** regroupe sous chaque nom les constats à traiter. Clique sur le nom pour les déplier. Double-clique sur un constat pour l’examiner. **Tous les agents** permet aussi de voir les personnes contrôlées sans anomalie.

Deux boutons figurent juste après le secteur. Ils concernent uniquement l’agent de la ligne, même si tu as sélectionné d’autres noms.

- **Anomalie confirmée** sur la ligne de l’agent confirme tous ses constats à traiter ou en attente. Sur une ligne de détail, seul le constat choisi est confirmé. La décision est enregistrée immédiatement. Un récapitulatif s’ouvre si des secteurs manquent ou si des filtres masquent des lignes à confirmer.
- **Écarter cet agent** retire la personne de tous les contrôles du mois ouvert et des mois suivants après confirmation. Ce choix remplace les changements à venir pour cet agent. Pour le réintégrer, ouvre la revue du mois de reprise, clique sur **Agents écartés**, décoche son nom et confirme.

### Traiter plusieurs agents à la fois

Sélectionne les noms avec Ctrl ou Maj puis utilise les commandes au-dessus du tableau. Pour une confirmation, vérifie le récapitulatif et attribue les secteurs manquants si nécessaire. Les secteurs et commentaires existants sont conservés. Les exceptions et les constats déjà écartés restent inchangés. Pour écarter durablement plusieurs personnes, utilise **Écarter ces agents pour les mois suivants** et confirme les cases cochées.

**Écarter pour ce mois** s’applique uniquement à la revue ouverte. Vérifie le récapitulatif, y compris les motifs masqués par les filtres. Une case permet d’inclure aussi les constats déjà confirmés. Sans cette case, les confirmations restent au bilan. Aucun secteur n’est nécessaire pour écarter les constats. Les agents sont de nouveau contrôlés le mois suivant.

Tu peux rouvrir un constat avant la clôture. Choisis le filtre **Écartée** ou **Confirmée**, double-clique sur la ligne de détail et choisis **À traiter**. Pour traiter plusieurs constats du même motif, sélectionne-les puis clique sur **Traiter la sélection**. Les mois précédents, les rapports déjà produits et la rentabilité restent intacts.

### Seuils et rapports

Vérifie les **Seuils** de suivi interne et les **Exceptions** par agent. Les alertes portent notamment sur les cumuls de travail, les enchaînements, les repos, les trajets, les nuits, les formations et les écarts de lecture. Les agents réels sont contrôlés, y compris ceux écartés de la rentabilité. Les profils tests et génériques sont retirés. Vérifie les lectures incomplètes, les premiers jours sans mois précédent et les affectations à plusieurs secteurs.

Après traitement de tous les cas, **Finaliser • PDF et Excel** génère un PDF par sections et un Excel filtrable. Seules les anomalies confirmées figurent dans les rapports. Ces deux documents sont nominatifs et confidentiels. La référence d’un agent reste identique pour tous ses constats dans un même rapport.

Le dossier de travail privé contient aussi les réglages, les correspondances enregistrées et les brouillons d’anomalies. Le dossier conserve les choix d’exclusion durable par matricule et identité COMÈTE, ainsi que leur date d’effet. À la clôture de la revue, le brouillon correspondant est retiré. Les créneaux utiles du dernier mois finalisé, indexés sans nom en clair, permettent le contrôle des enchaînements entre deux mois. Le guide LIRE-MOI.txt du logiciel détaille les réglages et fichiers de travail.

### Bilans par secteur

Le PDF des anomalies commence par les indicateurs du mois et un graphique annuel. **Un agent ayant un ou plusieurs constats confirmés compte pour une seule anomalie dans le total mensuel et une seule dans chaque secteur destinataire.** Un agent peut donc apparaître dans deux secteurs sans doubler le total. Le PDF regroupe ses motifs et l’Excel conserve le détail filtrable par agent et par constat. La part du CA concerné rapporte le CA net HT des sites touchés par au moins une anomalie confirmée au CA net HT du secteur. Chaque site compte une seule fois dans son secteur de facturation. La fréquence indique le nombre d’agents concernés pour 10 000 € de CA net HT.

À la clôture, le logiciel utilise la facturation contrôlée du même mois si elle est ouverte. Tu peux aussi choisir un Excel G2S de rentabilité complet pour ce mois. En cas de CA manquant ou non positif, le nombre d’agents concernés reste disponible. Un tiret indique une valeur indisponible.

Les écarts comparent chaque mois au mois civil précédent, y compris janvier à décembre. La variation de la part de CA s’exprime en points. Les moyennes annuelles sont les moyennes des valeurs mensuelles disponibles de janvier au mois choisi, zéros inclus. Le PDF donne le nombre de mois utilisés pour chaque indicateur.

Après les deux exports, le logiciel garde un bilan par mois dans le dossier de travail. Ces bilans regroupent les indicateurs par secteur et au global, sans identités d’agents ni montants de CA. Les anciens bilans comptaient les constats. Si le nombre d’agents ne peut pas en être déduit, le logiciel écarte ce chiffre et la fréquence des moyennes et des écarts. La part du CA reste comparable.

Pour recalculer un bilan, ouvre **Anomalies → Bilans par secteur → Reprendre un Excel d’anomalies…**. Choisis le classeur G2S-Anomalies ou G2S-Plannings puis, pour les ratios, la revue de rentabilité correspondante. Les anciens Excel ne distinguent pas les homonymes. Si plusieurs agents portent le même nom, distingue-les dans la colonne Agent d’une copie avant la reprise. Vérifie les secteurs et les codes site pour la période concernée. Les anciens rapports peuvent manquer de détails sur les autres secteurs. Tu peux exporter la synthèse PDF actualisée sans le détail des agents ou retirer un bilan des comparaisons. Les rapports déjà produits et les marges restent intacts.

## Publication

Chaque correctif porte un nouveau numéro de version et conserve son propre fichier dans le dossier windows. Le fichier stable.json à la racine indique la version, les nouveautés, la taille et l’empreinte SHA-256. Les deux fichiers sont publiés dans le même commit sur la branche par défaut, une fois les contrôles terminés.

Seules les personnes autorisées à distribuer des programmes sur les postes de travail doivent pouvoir modifier ce dépôt. Les exécutables ne sont pas signés avec Authenticode. Le logiciel compare le fichier reçu à l’empreinte déclarée dans ce dépôt.
