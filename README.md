# MPSI Academic OS

Application web statique de suivi CPGE, sans API, sans compte et sans serveur de données.

## Fonctions
- Tableau de bord : heures, cours maîtrisés, travaux terminés, régularité, priorités et échéances.
- Programme du trimestre : dates, matières personnalisables et objectifs.
- Cours : chapitres à faire, en cours, à réviser ou maîtrisés.
- TD / DM / DS / khôlles / problèmes : statut, échéance, nombre de questions, réussies seul, avec aide, non résolues.
- Journal : temps réel en minutes, matière, type de séance, travail et difficultés.
- Calendrier et statistiques.
- Vue hebdomadaire : objectifs prévus par jour, temps planifié vs temps réel, objectifs cochés.
- Vues premier demi-trimestre, second demi-trimestre et trimestre entier, calculées à partir des dates de la période.
- Évaluation manuelle des TD/DM/DS/problèmes par couleur : vert, jaune ou rouge.
- Export et import JSON pour sauvegarder/restaurer les données.
- Mise en cache hors connexion après première ouverture.

## Installation sur téléphone
Une PWA doit être ouverte depuis une adresse HTTPS pour être installable et utiliser le mode hors connexion.

### Option simple : GitHub Pages (gratuit, sans API)
1. Décompressez le ZIP.
2. Créez un dépôt GitHub et ajoutez les fichiers du dossier.
3. Dans Settings > Pages, choisissez Deploy from a branch, branche `main`, dossier `/root`.
4. Ouvrez l'adresse HTTPS fournie sur votre téléphone.
5. Android/Chrome : menu ⋮ > Installer l'application ou Ajouter à l'écran d'accueil.
6. iPhone : ouvrez le lien dans Safari > Partager > Sur l'écran d'accueil.

L'application n'envoie aucune donnée vers GitHub : GitHub héberge seulement les fichiers statiques. Les données saisies sont enregistrées dans le stockage local du navigateur sur l'appareil.

## Sauvegarde importante
Dans l'application, utilisez le bouton ↥ pour exporter une sauvegarde JSON. Conservez ce fichier dans un endroit sûr. Le bouton ↧ permet de la restaurer.

## Personnalisation
Les matières par défaut sont modifiables. Les dates du trimestre sont configurables. Vous pouvez ajouter autant de cours, travaux, séances et événements que nécessaire.

## Limites
- Les données ne se synchronisent pas automatiquement entre téléphone et ordinateur.
- Effacer les données du navigateur peut supprimer les données locales ; exportez régulièrement une sauvegarde.
- Le mode hors ligne est disponible après le premier chargement réussi depuis HTTPS.

- Objectifs hebdomadaires distincts des tâches quotidiennes, avec lien facultatif vers un objectif du trimestre.
- Report manuel des tâches hebdomadaires non terminées vers la semaine suivante ; les tâches originales restent dans l'historique.
- Vue quotidienne : les tâches du jour sont visibles dans la vue hebdomadaire, et le journal enregistre le travail réellement réalisé.
