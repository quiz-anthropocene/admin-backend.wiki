# Import de la donnée

Il existe actuellement deux parcours : 
- Questions dans Notion --> csv --> Import dans le Backend/Admin (validation) --> yaml --> Github et déploiement
- Quiz dans le Backend/Admin --> yaml --> Github et déploiement

**Table des matières**
- [Import des questions](#import-des-questions)
- [Import des quizs](#import-des-quizs)
- [Tips](#tips)

## Import des questions

### Step-by-step

1. Notion : s'assurer de l'intégrité de la donnée
- vérifier qu'il n'y a pas de questions sans id
- vérifier qu'il n'y a pas de questions vide

2. Notion : Exporter les questions
- Page Questions > menu "..." (en haut à droite) > Export, sauvegarder en local
- Extraire le zip pour obtenir le csv

3. know-your-planet Backend : Importer le fichier csv de questions
- Admin > Questions > bouton "Importer" (en haut à droite)
- Si il y a des erreurs "Tag.DoesNotExist", créer les tags absents (Admin > Tags > bouton "Ajouter"), puis relancer l'import
- S'assurer aussi que toutes les modifs sont pertinentes
- Si l'import n'affiche pas d'erreur, cliquer sur le bouton "Confirmer l'importation"

4. Git : créer une nouvelle branche `data-update-YYYY-MM-DD`

5. know-your-planet Backend : Exporter la donnée au format YAML
- Admin > Questions > Action : Export All (YAML) > Envoyer. Sauvegarder dans le dossier `/data` du repo, en remplacant le fichier `questions.yaml` existant
- Si des tags ont été rajoutés, faire de même pour les Tags (en remplacant le fichier `tags.yaml` existant)

6. Git : commit & PR
- Commiter les modifications de la donnée "Data: update questions" (ou "Data: update questions & tags", etc)
- Créer une Pull Request "Data: update questions (YYYY-MM-DD)"
- S'assurer que les tests passent bien
- Merger la PR

Les nouvelles questions apparaitront maintenant dans l'application 🎉 

### Améliorations possibles

1. Eviter l'export depuis Notion + dezip + import du csv dans l'admin
- Script depuis l'admin qui va chercher toutes les questions depuis Notion ?

2. Eviter de devoir créer manuellement une branche/PR git avec la mise à jour de la donnée
- Script qui exporte toutes les questions & tags depuis l'admin et créé la PR automatiquement ?
- 

## Import des quizs

1. know-your-planet Backend : Créer ou modifier les quizs
- Admin > Quizs
- Un quiz n'est pas publié si la case "publish" n'est pas cochée
- Un quiz avec la case "publish" cochée doit contenir uniquement des questions au status "Validée" (une erreur s'affichera sinon)

2. know-your-planet Backend : Exporter la donnée au format YAML
- Admin > Quizs > Action : Export All (YAML) > Envoyer. Sauvegarder dans le dossier `/data` du repo, en remplacant le fichier `quizzes.yaml` existant
- Si des tags ont été rajoutés, faire de même pour les Tags (en remplacant le fichier `tags.yaml` existant)

3. Git : commit & PR
- Commiter les modifications de la donnée "Data: update quizzes" (ou "Data: update quizzes & tags", etc)
- Créer une Pull Request "Data: update quizzes (YYYY-MM-DD)"
- S'assurer que les tests passent bien
- Merger la PR

Les nouveaux quizs apparaitront maintenant dans l'application 🎉 

## Tips

### Comment exporter au format YAML

1. Aller sur le modèle que vous souhaitez exporter (Question, Tag, Quiz, Glossaire, ...)
2. Cocher au moins un des elements
3. Dans le menu du haut, Action > "Export All (YAML)" > choisir le dossier /data du repo, et overwrite le fichier correspondant existant
4. L'export se fera au format YAML, avec les elements ordonnés par id