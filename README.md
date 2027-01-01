# Plan de nage

App web de natation pour téléphone : elle génère un programme progressif selon le niveau, la distance cible, le délai, le nombre de séances par semaine et le matériel.

## Fonctions

- Programme recalculé selon le meilleur crawl sans arrêt et le ressenti
- 14 fiches d'exercices animées, dont 13 avec une vidéo YouTube
- Mode pas à pas au bord du bassin, avec minuteur de repos
- Journal des séances et progression
- Export des séances en `.fit` et import d'activités Garmin `.fit` ou `.tcx`

## Lancer l'app

Tout tient dans `index.html`, sans installation ni compilation : ouvre le fichier dans un navigateur.

Pour l'iPhone, héberge le dossier en HTTPS (GitHub Pages par exemple), ouvre l'adresse dans Safari, puis Partager > Sur l'écran d'accueil. L'app s'ouvre alors en plein écran et marche sans réseau, sauf les vidéos.

## Données

Hors de Claude, le suivi est gardé dans le navigateur (`localStorage`), sur un seul appareil. Effacer les données du navigateur efface le suivi. Dans Claude, il est enregistré sur le compte.

## Limites connues

- L'export `.fit` est conforme au SDK Garmin, mais n'a pas été testé sur une montre.
- Pas de synchronisation automatique avec Garmin Connect : elle demande un accès développeur accordé par Garmin.

## Sécurité

Cette app ne remplace ni un maître-nageur sauveteur (MNS), ni un avis médical. Nage uniquement en bassin surveillé. Le texte de responsabilité affiché dans l'app est à faire relire par un juriste avant toute diffusion publique.
