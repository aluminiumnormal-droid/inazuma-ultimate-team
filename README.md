# Inazuma Ultimate Team — prototype jouable

Jeu fan-made en HTML, CSS et JavaScript vanilla. Aucun abonnement, serveur ou compilation nécessaire.

## Tester
- Ouvrir `index.html` dans un navigateur moderne, ou
- Importer le dossier dans Replit (projet HTML/CSS/JS) puis lancer son serveur statique.

## Fonctionnalités présentes
- Navigation mobile tactile et responsive.
- Collection de cartes avec filtres et statistiques.
- Trois packs avec coûts et tirages pondérés.
- Gestion d'une équipe et sélection de formation.
- Simulation de match 11 contre 11 avec événements et récompenses.
- Objectifs, crédits, historique des transactions interne.
- Sauvegarde automatique via LocalStorage, export et import JSON.

## Notes
- Le catalogue initial est volontairement limité et extensible dans `app.js` (`DB`). Les notes/statistiques sont des valeurs de gameplay non officielles.
- Les illustrations sont des pictogrammes/emplacements originaux, pas des visuels officiels.
- Pour Safari iPhone, ouvrir l'URL HTTPS de l'hébergement. La progression LocalStorage est liée au navigateur/appareil : exporter régulièrement une sauvegarde JSON.
- La police distante est facultative ; le jeu utilise des polices de secours si elle n'est pas disponible.
