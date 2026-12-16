# AYAM — Les jours blancs

Application web mobile-first, installable (PWA), conçue pour être déployée sur Vercel.

## Déploiement
1. Importer ce dossier dans un dépôt GitHub nommé `ayam`.
2. Dans Vercel, choisir **Add New → Project**, importer le dépôt.
3. Framework preset : **Other** ; Build command : vide ; Output directory : `.`.
4. Cliquer sur **Deploy**.

## Fonctionnement et limites
- Les dates prévisionnelles sont calculées à partir de la conversion grégorien/hégirien de l'API AlAdhan, interrogée à l'ouverture et à la demande.
- Le calendrier peut varier selon la méthode de début du mois lunaire. L'interface indique explicitement que les dates ne sont pas des confirmations religieuses.
- L'application ne récupère pas automatiquement les communiqués de la Grande Mosquée de Paris, du CFCM ou des commissions d'observation. Aucun statut « confirmé » n'est donc inventé.
- Les rappels utilisent les notifications locales du navigateur lorsque la page reste active. Pour des notifications fiables même lorsque l'application est fermée, il faudra un service push côté serveur et une configuration supplémentaire.
- Le service AlAdhan et Google Fonts nécessitent une connexion internet. La coque de l'application reste mise en cache après la première visite.

## Installation sur iPhone
Ouvrir le site dans Safari → bouton Partager → Sur l'écran d'accueil.
