BULLDOZER BASKETBALL — APPLICATION MOBILE

Ouverture : lancer index.html dans un navigateur ou héberger le dossier complet sur un serveur web.

Accès administrateur : ouvrir directement l'adresse /admin. Aucun bouton Administrateur n'est affiché dans l'interface publique. L'hébergement doit être configuré pour renvoyer les routes inconnues vers index.html (fallback SPA) afin que /admin fonctionne aussi après actualisation.

Fonctions administrateur : ajout et modification des joueurs/staff, matchs, actualités, classement et coordonnées ; suppression individuelle des profils, rencontres, actualités et médias ; suppression par rubrique et réinitialisation de l'ensemble des données locales.

Les photos de profil sont présentées dans un cadre carré. Le logo officiel n'apparaît qu'en haut à gauche.

Les données restent enregistrées localement dans le navigateur (localStorage / IndexedDB). Pour un vrai accès sécurisé, une synchronisation multi-appareils et une protection serveur, il faut connecter une authentification et une base de données côté serveur. Le contrôle d'accès de cette maquette front-end ne suffit pas pour une mise en production sensible.

Le nom officiel est écrit « Bulldozer Basketball ». L’administrateur peut remplacer le logo depuis le module « Modifier le logo du club » ; le nouveau logo est enregistré localement dans le navigateur.
