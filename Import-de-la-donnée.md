# Import de la donnée

## Step-by-step

1. Notion : s'assurer de l'intégrité de la donnée
- vérifier qu'il n'y a pas de questions sans id
- vérifier qu'il n'y a pas de questions vide

2. Notion : Exporter les questions
- Page Questions > menu "..." (en haut à droite) > Export, sauvegarder en local
- Extraire le zip pour obtenir le csv

3. KYP Backend : Importer le fichier csv de questions
- Admin > Questions > bouton "Importer" (en haut à droite)
- Si il y a des erreurs "Tag.DoesNotExist", créer les tags absents (Admin > Tags > bouton "Ajouter"), puis relancer l'import
- S'assurer aussi que toutes les modifs sont pertinentes
- Si l'import n'affiche pas d'erreur, cliquer sur le bouton "Confirmer l'importation"

4. Git : créer une nouvelle branche `data-update-YYYY-MM-DD`

5. KYP Backend : Exporter la donnée au format YAML
- Admin > Questions > Action : Export All (YAML) > Envoyer
- Si des tags ont été rajoutés, faire de même pour les Tags
- Sauvegarder dans le dossier `/data` du repo

6. Git : commit & PR
- Commiter les modifications de la donnée "Data: update questions (YYYY-MM-DD)"
- Créer une Pull Request
- S'assurer que les tests passent bien
- Merger la PR